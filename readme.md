**Authors: Caio Almendra Ferreira and Yasmin Cani Viviani**
# DE1_SoC_CAMERA — Integração da Câmera TRDB-D5M na Placa DE1-SoC

Projeto em Verilog HDL para aquisição, processamento em tempo real e exibição VGA de vídeo capturado pela câmera digital de 5 MP [Terasic TRDB-D5M](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=68&No=281&PartNo=3) na placa [Terasic DE1-SoC](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=205&No=836&PartNo=2) (FPGA Cyclone V `5CSEMA5F31C6`).

**Plataforma:** Terasic DE1-SoC (`5CSEMA5F31C6`) | **Sensor:** Terasic TRDB-D5M (5 MP) | **Ferramenta:** Quartus II 13.1 (64-bit) | **Linguagem:** Verilog HDL | **Saída:** VGA 640×480 @ 60 Hz

## 1. Visão Geral

Este repositório documenta e implementa o projeto `DE1_SoC_CAMERA`, desenvolvido inteiramente no lado FPGA da placa [Terasic DE1-SoC](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=205&No=836&PartNo=2).

O sistema realiza automaticamente a inicialização do sensor CMOS da [TRDB-D5M](https://manuals.plus/terasic/trdb-d5m-digital-camera-development-kit-manual) via protocolo I2C ao ligar a placa (`auto_start`), captura o fluxo paralelo de 12 bits em padrão Bayer pelo conector `GPIO_1`, converte os pixels para RGB em hardware, armazena os quadros na memória SDRAM externa de 64 MB operando como *frame buffer* de duas portas e exibe o vídeo continuamente em um monitor VGA em `640×480`.

## 2. Requisitos de Hardware e Software

* **Placa FPGA:** [Terasic DE1-SoC](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=205&No=836&PartNo=2) (Cyclone V SoC `5CSEMA5F31C6`, 64 MB SDRAM dedicada à FPGA, DAC VGA de 24 bits, USB-Blaster II integrado, fonte 12 V DC).
* **Módulo de Câmera:** [Terasic TRDB-D5M](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=68&No=281&PartNo=3) (sensor 5 MP de 2.592 × 1.944 pixels ativos, padrão RGB Bayer, ADC de 12 bits, interface de expansão de 40 pinos em 3,3 V).
* **Software:** Altera/Intel Quartus II 64-Bit versão `13.1.0 Build 162` (SJ Web Edition) ou versão compatível com suporte à família Cyclone V.
* **Periféricos:** Cabo USB-A para USB-B (USB-Blaster II), cabo VGA e monitor compatível com resolução `640×480` 60 Hz.

## 3. Estrutura do Repositório

```text
DE1_SoC_CAMERA/
├── DE1_SoC_CAMERA.v               # Módulo top-level do projeto
├── DE1_SoC_CAMERA.qpf             # Arquivo de projeto Quartus II
├── DE1_SoC_CAMERA.qsf             # Atribuições de pinos e configurações do projeto
├── DE1_SoC_CAMERA.sdc             # Restrições de temporização (clocks)
├── DE1_SoC_CAMERA.sof             # Bitstream compilado pronto para gravação
├── demo_batch/
│   ├── DE1_SoC_CAMERA.bat         # Script Windows para gravação rápida via JTAG
│   └── DE1_SoC_CAMERA.sof         # Cópia do bitstream para execução em lote
├── v/
│   ├── Reset_Delay.v              # Gerador de 5 resets escalonados e auto_start
│   ├── CCD_Capture.v              # Captura de dados (12 bits), FVAL, LVAL e contadores
│   ├── RAW2RGB.v                  # Conversor Bayer (RAW) para RGB 12 bits
│   ├── Line_Buffer1.v             # Buffer de linha (altshift_taps) usado pelo RAW2RGB
│   ├── I2C_CCD_Config.v           # LUT com 25 registradores I2C e controle de exposição/zoom
│   ├── I2C_Controller.v           # Controlador de baixo nível do barramento I2C
│   ├── VGA_Controller.v           # Gerador de sincronismo e saída VGA 640x480
│   ├── SEG7_LUT_6.v / SEG7_LUT.v  # Decodificadores dos 6 displays de 7 segmentos
│   └── sdram_pll/                 # IP da Fractional PLL (100 MHz SDRAM, 25 MHz D5M/VGA)
└── Sdram_Control/
    ├── Sdram_Control.v            # Controlador SDRAM multiporta (2 WR FIFOs + 2 RD FIFOs)
    ├── Sdram_Params.h             # Parâmetros de temporização da SDRAM a 100 MHz
    ├── command.v                  # Gerador de comandos SDRAM (ACT, READ, WRITE, REF)
    ├── control_interface.v        # Interface de controle e refresh da SDRAM
    ├── sdr_data_path.v            # Caminho de dados de 16 bits da SDRAM
    ├── Sdram_WR_FIFO.v            # FIFOs assíncronas de escrita (domínio PIXCLK -> 100 MHz)
    └── Sdram_RD_FIFO.v            # FIFOs assíncronas de leitura (100 MHz -> VGA_CLK)
```

## 4. Arquitetura do Sistema (Pipeline RTL)

Descrição dos módulos instanciados no *top-level* (`DE1_SoC_CAMERA.v`):

* **`Reset_Delay` (`u2`):** A partir de `CLOCK_50` e `KEY[0]`, libera sequencialmente cinco sinais de reset ativos em nível baixo (`DLY_RST_0` a `DLY_RST_4`). Gera o pulso `auto_start = (KEY[0] && DLY_RST_3 && !DLY_RST_4)` para iniciar a captura automaticamente após energização ou reset.
* **`sdram_pll` (`u6`):** Instancia uma Fractional PLL alimentada por `CLOCK_50` para gerar todos os clocks principais do sistema (SDRAM, câmera e VGA).
* **`I2C_CCD_Config` (`u8`) e `I2C_Controller`:** Operando a partir de `CLOCK2_50` dividido para `20 kHz`, envia uma tabela (LUT) de 25 registradores ao endereço escravo `0xBA` da câmera sempre que ocorre reset ou ajuste de exposição/zoom.
* **`CCD_Capture` (`u3`):** Registra `D5M_D`, `D5M_LVAL` e `D5M_FVAL` na borda de subida de `D5M_PIXLCLK` e processa a captura em `~D5M_PIXLCLK` com largura de coluna `COLUMN_WIDTH = 1280`. Gera `X_Cont`, `Y_Cont` (exibido em `LEDR[9:0]`), `Frame_Cont` (exibido em `HEX5..HEX0`) e `mCCD_DVAL`.
* **`RAW2RGB` (`u4`) e `Line_Buffer1`:** Realiza demosaicagem Bayer 2×2 usando um *shift-register* de duas linhas (`altshift_taps`). Calcula os canais de 12 bits `sCCD_R`, `sCCD_G` (média dos dois pixels verdes) e `sCCD_B`, validando a saída apenas quando `X_Cont[0]` e `Y_Cont[0]` são zero — convertendo o fluxo bruto de `1280×960` em `640×480` RGB.
* **`Sdram_Control` (`u7`):** Controlador SDRAM a `100 MHz` (`CAS Latency = 3`, *burst* de `8'h50`, *full-page mode*) com 2 FIFOs de escrita (clock `~D5M_PIXLCLK`) e 2 FIFOs de leitura (clock `~VGA_CTRL_CLK`). Cada pixel RGB de 30 bits (10 bits por canal) é dividido entre dois bancos de endereço de `640×480` posições:
  * **Canal 1 (`0x000000` a `640*480`):** `{1'b0, sCCD_G[11:7], sCCD_B[11:2]}` (5 MSBs de Verde + 10 bits de Azul).
  * **Canal 2 (`0x100000` a `0x100000 + 640*480`):** `{1'b0, sCCD_G[6:2], sCCD_R[11:2]}` (5 LSBs de Verde + 10 bits de Vermelho).
* **`VGA_Controller` (`u1`):** Gera temporização padrão `640×480` (`H_SYNC_TOTAL = 800`, `V_SYNC_TOTAL = 525`) a `25 MHz`, remonta os canais de 10 bits vindos da SDRAM e envia os 8 bits mais significativos (`oVGA_R[9:2]`, `oVGA_G[9:2]`, `oVGA_B[9:2]`) ao DAC VGA de 24 bits da DE1-SoC.
* **`SEG7_LUT_6` (`u5`):** Exibe os 24 bits inferiores do contador de quadros (`Frame_Cont[23:0]`) em hexadecimal nos displays `HEX5..HEX0`.


## 5. Conexão Física e Mapeamento de Pinos (`GPIO_1`)


| Sinal em `DE1_SoC_CAMERA.v` | Pino FPGA (`DE1_SoC_CAMERA.qsf`) | Pino Conector D5M (40 pinos) | Direção (FPGA) | Descrição |
| :--- | :--- | :---: | :--- | :--- |
| `D5M_PIXLCLK` | `PIN_AB17` | 1 | Entrada | Clock de pixel gerado pela câmera |
| `D5M_D[11]` | `PIN_AA21` | 2 | Entrada | Dado de pixel Bit 11 (MSB) |
| `D5M_D[10]` | `PIN_AC23` | 4 | Entrada | Dado de pixel Bit 10 |
| `D5M_D[9]` | `PIN_AD24` | 5 | Entrada | Dado de pixel Bit 9 |
| `D5M_D[8]` | `PIN_AE23` | 6 | Entrada | Dado de pixel Bit 8 |
| `D5M_D[7]` | `PIN_AE24` | 7 | Entrada | Dado de pixel Bit 7 |
| `D5M_D[6]` | `PIN_AF25` | 8 | Entrada | Dado de pixel Bit 6 |
| `D5M_D[5]` | `PIN_AF26` | 9 | Entrada | Dado de pixel Bit 5 |
| `D5M_D[4]` | `PIN_AG25` | 10 | Entrada | Dado de pixel Bit 4 |
| `D5M_D[3]` | `PIN_AG26` | 13 | Entrada | Dado de pixel Bit 3 |
| `D5M_D[2]` | `PIN_AH24` | 14 | Entrada | Dado de pixel Bit 2 |
| `D5M_D[1]` | `PIN_AH27` | 15 | Entrada | Dado de pixel Bit 1 |
| `D5M_D[0]` | `PIN_AJ27` | 16 | Entrada | Dado de pixel Bit 0 (LSB) |
| `D5M_XCLKIN` | `PIN_AK27` | 19 | Saída | Clock externo de 25 MHz fornecido pela FPGA |
| `D5M_RESET_N` | `PIN_AJ26` | 20 | Saída | Reset da câmera (ligado a `DLY_RST_1`) |
| `D5M_TRIGGER` | `PIN_AH25` | 22 | Saída | Disparo de *snapshot* (fixado em `1'b1`) |
| `D5M_STROBE` | `PIN_AJ25` | 23 | Entrada | Sinal de *strobe* da câmera |
| `D5M_LVAL` | `PIN_AJ24` | 24 | Entrada | *Line Valid* (linha ativa) |
| `D5M_FVAL` | `PIN_AK24` | 25 | Entrada | *Frame Valid* (quadro ativo) |
| `D5M_SDATA` | `PIN_AG23` | 26 | Bidirecional | Dados seriais I2C |
| `D5M_SCLK` | `PIN_AK23` | 27 | Saída | Clock serial I2C (20 kHz) |

Os pinos `12` e `30` do conector correspondem ao `GND` e o pino `29` à alimentação `VCC33` (3,3 V).

## 6. Como Compilar e Executar

### 6.1. Preparação do Hardware

1. Com a DE1-SoC desligada, conecte a TRDB-D5M ao conector `GPIO_1` respeitando o Pino 1.
2. Conecte um monitor VGA à saída VGA da DE1-SoC.
3. Conecte o cabo USB no conector USB-Blaster II e ligue a fonte de 12 V DC.



### 6.2. Compilação Completa no Quartus II

1. Abra o arquivo `DE1_SoC_CAMERA.qpf` no Quartus II (`13.1` ou compatível).
2. Confirme que a entidade de topo é `DE1_SoC_CAMERA` e o dispositivo alvo é `5CSEMA5F31C6`.
3. Execute **Processing > Start Compilation** para sintetizar o projeto e gerar `DE1_SoC_CAMERA.sof`.
4. Abra **Tools > Programmer**, selecione **Hardware Setup > DE-SoC**, clique em **Auto Detect** (`5CSEMA5F31C6`), associe `DE1_SoC_CAMERA.sof` à FPGA e clique em **Start**.
5. Assim que a gravação terminar, a lógica `auto_start` inicia o fluxo de vídeo automaticamente. Se necessário, pressione `KEY[0]` para reinicializar o sensor.

## 7. Controles na Placa e Indicadores

Todos os mapeamentos abaixo correspondem exatamente às conexões implementadas em `DE1_SoC_CAMERA.v` e `I2C_CCD_Config.v`:

| Periférico | Função | Comportamento no Código |
| :--- | :--- | :--- |
| `KEY[0]` | Reset geral | Reinicia `Reset_Delay`, `Sdram_Control`, `I2C_CCD_Config` e aciona `auto_start` ao final do atraso |
| `KEY[1]` | Ajuste de exposição | Altera o registrador `0x09` em passos de `200`; manter pressionado dispara ajuste contínuo (`combo_pulse`) |
| `SW[0]` | Direção da exposição | `0` (Off): aumenta exposição (imagem mais clara); `1` (On): diminui exposição (imagem mais escura) |
| `KEY[2]` | Captura estática (*Snapshot*) | Aciona `iEND` em `CCD_Capture`, congelando o quadro atual na SDRAM |
| `KEY[3]` | Modo contínuo (*Free Run*) | Aciona `iSTART` em `CCD_Capture`, retomando a exibição contínua em tempo real |
| `SW[9]` | Modo Zoom 2× | `0` (Off): visão normal (*binning* 2×2); `1` (On): zoom 2× sem *binning* (pressionar `KEY[0]` para aplicar via I2C) |
| `HEX[5:0]` | Contador de quadros | Exibe `Frame_Cont[23:0]` em hexadecimal (confirma recepção ativa de `FVAL`) |
| `LEDR[9:0]` | Indicador de linhas | Exibe os 10 bits menos significativos de `Y_Cont` (contador de linhas capturadas) |


