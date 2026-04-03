# Requisitos

## Software

### Para o servidor (aplicação Web)

| Tecnologia     | Versão   | Observação                         |
|----------------|----------|------------------------------------|
| Docker         | 20+      | Recomendado para rodar o projeto   |
| Docker Compose | v3       | Incluso no Docker Desktop          |
| PHP            | 7.4      | Gerenciado pelo container          |
| MySQL          | latest   | Gerenciado pelo container          |

> Não é necessário instalar PHP ou MySQL manualmente — o Docker cuida disso. Basta ter o Docker instalado.

**Alternativa sem Docker (instalação manual):**
- PHP 7.4 com extensões `pdo` e `pdo_mysql`
- Apache 2.x
- MySQL 5.7+ ou MariaDB 10+

### Para o firmware (ESP8266)

| Requisito | Versão / Detalhe |
|-----------|-----------------|
| Arduino IDE | 1.8+ ou 2.x |
| Suporte ESP8266 | Instalar via Gerenciador de Placas com a URL: `http://arduino.esp8266.com/stable/package_esp8266com_index.json` |
| Biblioteca MFRC522 | Instalar via Gerenciador de Bibliotecas |
| Biblioteca LiquidCrystal_I2C | Instalar via Gerenciador de Bibliotecas |
| ESP8266HTTPClient | Incluída no pacote ESP8266 |

## Hardware

| Componente              | Descrição                                        |
|-------------------------|--------------------------------------------------|
| ESP8266 (NodeMCU v1/v2) | Microcontrolador Wi-Fi                           |
| MFRC522                 | Módulo leitor RFID 13,56 MHz (SPI)               |
| Display LCD 16x2 I2C    | Display com interface I2C (endereço padrão 0x27) |
| Tags / Cartões RFID     | Tags passivas 13,56 MHz (Mifare Classic, etc.)   |
| Fonte 3,3V / 5V         | Alimentação do circuito                          |

## Conexões do Circuito (ESP8266 NodeMCU)

### MFRC522 (SPI)

| Pino ESP8266 | Pino MFRC522 | Função       |
|--------------|--------------|--------------|
| D4           | SDA (SS)     | Slave Select |
| D3           | RST          | Reset        |
| D7 (MOSI)    | MOSI         | SPI Data     |
| D6 (MISO)    | MISO         | SPI Data     |
| D5 (SCK)     | SCK          | SPI Clock    |
| 3V3          | 3.3V         | Alimentação  |
| GND          | GND          | Terra        |

### Display LCD 16x2 (I2C)

| Pino ESP8266 | Pino LCD | Função      |
|--------------|----------|-------------|
| D2 (SDA)     | SDA      | I2C Data    |
| D1 (SCL)     | SCL      | I2C Clock   |
| 5V           | VCC      | Alimentação |
| GND          | GND      | Terra       |

> Endereço I2C padrão do display: `0x27`. Caso o display não inicialize, verifique o endereço com um scanner I2C.
