# CFA2026-Detector-de-fadiga-muscular
Detector de Fadiga Muscular com ESP32
Este projeto é um dispositivo portátil open-source capaz de detectar fadiga muscular em tempo real. Através de eletrodos de superfície, o sistema captura os sinais elétricos do músculo (EMG), processa esses dados para identificar padrões de cansaço e exibe um gráfico de acompanhamento e um índice de fadiga em uma tela TFT.

NUNCA use este dispositivo com os eletrodos colados à pele enquanto o ESP32 estiver conectado ao computador via cabo USB ou ligado à tomada. Uma falha de isolamento pode conduzir a corrente da rede elétrica para o seu corpo. Durante qualquer teste em humanos, alimente o sistema exclusivamente por bateria ou powerbank.

Como Funciona
O músculo gera eletricidade quando trabalha. Quando ele começa a fadigar, esse sinal elétrico muda de forma mensurável:

RMS (Amplitude): Tende a aumentar quando o músculo cansa.

MDF (Frequência Mediana): Tende a diminuir, ficando com frequências mais baixas.

O nosso firmware no ESP32 lê o sinal bruto a 1000 Hz, aplica filtros digitais (passa-banda 20-500 Hz e notch 60 Hz para ruído da rede), calcula o RMS e usa a Transformada Rápida de Fourier (FFT) para achar a MDF. Uma fórmula simples cruza esses dois dados com um baseline (estado de repouso) para gerar uma porcentagem de fadiga de 0% a 100%.

Hardware Necessário
1x ESP32 DevKit v1 (Microcontrolador)

1x Módulo AD8232 (Sensor de EMG)

Eletrodos descartáveis

1x Display TFT 1.8" ST7735 (Resolução 160x128)

Protoboard e Jumpers macho-macho

Powerbank ou bateria 18650 com módulo TP4056 (para alimentação isolada)

Software e Bibliotecas
O projeto foi desenvolvido utilizando a Arduino IDE. As seguintes bibliotecas precisam ser instaladas para a compilação:

TFT_eSPI (Bodmer): Para controle e gráficos no display.

arduinoFFT (Enrique Condes): Para processamento do sinal no domínio da frequência.

ESP-DSP (Espressif): Para aplicação dos filtros IIR digitais no sinal do sensor.

Estrutura do Projeto
O código foi pensado de forma modular para facilitar o desenvolvimento em equipe e a manutenção:

main.cpp: Loop principal, controle de tempo (256ms) e integração geral.

sensor.h: Configuração do timer de hardware, leitura do ADC e detecção de eletrodos.

processamento.h: Filtros de sinal, cálculo de RMS, FFT e pontuação de fadiga.

display.h: Interface visual, renderização do gráfico de linha e barra de progresso.
