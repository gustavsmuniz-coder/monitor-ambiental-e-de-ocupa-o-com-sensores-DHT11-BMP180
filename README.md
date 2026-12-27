# Monitoramento ambiental e de ocupação com Arduino

Três simulações em C++ exploram como medir condições ambientais, acompanhar o fluxo de pessoas e controlar a ventilação em espaços compartilhados.

[**Ver apresentação do projeto**](https://testaaaaaak.my.canva.site/projeto-arduino-pc)

## Simulações no Wokwi

| Modelo | O que observar | Componentes e recursos |
| --- | --- | --- |
| [01 · Estação meteorológica](https://wokwi.com/projects/436101626989635585) | Leitura de temperatura e umidade | DHT22 e LCD 16×2 com I2C |
| [02 · Ocupação e climatização](https://wokwi.com/projects/436190986020130817) | Contagem de pessoas, limite de ocupação e alertas | Sensores ultrassônicos, OLED, DHT22, LED e buzzer |
| [03 · Fluxo de pessoas](https://wokwi.com/projects/435941755762555905) | Entradas, saídas e ajuste da ventilação | LCD, DHT22, botões e controle PWM |

## Como explorar

1. Abra o modelo desejado e consulte o circuito em `diagram.json`.
2. Abra `sketch.ino` para conferir as conexões e a lógica do programa.
3. Inicie a simulação. No primeiro modelo, altere a temperatura e a umidade do DHT22 e compare os valores com o LCD.
4. Nos modelos de ocupação, ajuste o limite de pessoas e observe os avisos ao variar a contagem.

## Versões e documentação

O código e os circuitos estão hospedados no Wokwi. Este repositório reúne os links e as orientações de teste. Os três programas usam **DHT22**. O nome do repositório menciona DHT11 e BMP180, mas esses componentes não estão confirmados nas simulações vinculadas.
