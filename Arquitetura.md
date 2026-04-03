# Arquitetura

## Protótipo do Circuito

![Arquitetura](https://github.com/felurye/ifgaccess/blob/650fbe5051e361003cf61c317f250301699038a5/.github/images/prototipo-fritzing.png)

## Visão Geral

O sistema é composto por dois subsistemas que se comunicam via HTTP:

```
+----------------------+        HTTP POST         +------------------------+
|  ESP8266 (NodeMCU)   |  --------------------->  |  Servidor Web (PHP)    |
|  + Leitor MFRC522    |  /func/createAccess.php   |  Apache + MySQL        |
|  + Display LCD 16x2  |  <---------------------  |  Docker Container      |
+----------------------+  Checkin / Checkout /     +------------------------+
                          Wait for another user
                          to checkout / NOK
```

**Subsistema embarcado (ESP8266):**
- Lê o UID da tag RFID via módulo MFRC522 (protocolo SPI)
- Envia o UID ao servidor por HTTP POST
- Exibe o resultado no display LCD 16x2 I2C

**Subsistema Web (PHP + MySQL):**
- Recebe a requisição do ESP8266 e aplica a lógica de negócio
- Persiste os eventos de checkin/checkout no banco de dados
- Disponibiliza interface Web para gestão de usuários e auditoria de acessos

## Fluxo de Acesso

```
ESP8266 lê tag RFID
        │
        ▼
POST /func/createAccess.php
  tagResult=<UID>
  room=<sala>
        │
        ▼
Tag está cadastrada?
  ├── NÃO → retorna "NOK"
  └── SIM
        │
        ▼
Há outro usuário com checkin aberto na sala?
  ├── SIM → retorna "Wait for another user to checkout"
  └── NÃO
        │
        ▼
Esta tag tem checkin pendente (sem checkout)?
  ├── SIM → registra checkout → retorna "Checkout"
  └── NÃO → registra checkin  → retorna "Checkin"
```

## Modelo de Dados

```sql
-- Usuários cadastrados no sistema
CREATE TABLE users (
    id         INTEGER PRIMARY KEY AUTO_INCREMENT,
    tag        VARCHAR(8)  NOT NULL,   -- UID da tag RFID (8 hex chars)
    enrollment VARCHAR(14) NOT NULL,   -- Matrícula do usuário
    name       VARCHAR(80) NOT NULL,
    email      VARCHAR(45),
    phone      VARCHAR(11)
);

-- Registro de acessos (checkin/checkout)
CREATE TABLE access (
    id       INTEGER PRIMARY KEY AUTO_INCREMENT,
    user_id  INTEGER NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id),
    room     VARCHAR(10) NOT NULL,     -- Identificador da sala
    checkin  TIMESTAMP,
    checkout TIMESTAMP                 -- NULL enquanto usuário estiver na sala
);
```

Um registro de `access` com `checkout = NULL` indica que o usuário está atualmente na sala. O sistema usa esse estado para controlar a lógica de checkin/checkout e impedir acessos simultâneos.

## Stack Tecnológica

### Software

| Tecnologia     | Versão   | Uso                                |
|----------------|----------|------------------------------------|
| PHP            | 7.4      | Backend / lógica de negócio        |
| Apache         | 2.x      | Servidor Web                       |
| MySQL          | latest   | Banco de dados relacional          |
| PDO (PHP)      | —        | Camada de acesso ao banco de dados |
| Bootstrap      | 5.2.3    | Interface Web responsiva           |
| jQuery         | min      | Polling da tag em tempo real       |
| Docker         | 20+      | Containerização do ambiente        |
| Docker Compose | v3       | Orquestração dos containers        |
| Arduino IDE    | 1.8+ / 2 | Programação do firmware ESP8266    |

### Hardware

| Componente              | Descrição                                        |
|-------------------------|--------------------------------------------------|
| ESP8266 (NodeMCU v1/v2) | Microcontrolador Wi-Fi                           |
| MFRC522                 | Módulo leitor RFID 13,56 MHz (SPI)               |
| Display LCD 16x2 I2C    | Display com interface I2C (endereço padrão 0x27) |
| Tags / Cartões RFID     | Tags passivas 13,56 MHz (Mifare Classic, etc.)   |

## Estrutura de Arquivos

```
ifgaccess/
├── codes/
│   ├── nodemcu-access-control-code.ino   # Firmware do ESP8266
│   └── db_create_tables.sql              # Script de criação das tabelas
├── docs/
│   ├── arquitetura.drawio                # Diagrama de arquitetura (draw.io)
│   ├── caso-de-uso.drawio                # Diagrama de casos de uso
│   ├── diagrama-de-atividade.drawio      # Diagrama de atividade
│   └── monografia.pdf                    # Monografia acadêmica do projeto
├── src/
│   ├── func/
│   │   ├── createAccess.php              # Endpoint do ESP8266 (checkin/checkout)
│   │   ├── createUser.php                # Ação de cadastro de usuário
│   │   ├── editUser.php                  # Ação de edição de usuário
│   │   ├── database.php                  # Classe Database (PDO)
│   │   └── getTag.php                    # Retorna dados do usuário por tag
│   ├── index.php                         # Página inicial
│   ├── users.php                         # Lista de usuários
│   ├── access.php                        # Histórico de acessos
│   ├── createUser.php                    # Formulário de cadastro
│   ├── readTag.php                       # Consulta de tag em tempo real
│   └── tagContainer.php                  # Arquivo temporário com a última tag lida
├── dockerfile                            # Imagem PHP 7.4 + Apache + PDO
└── docker-compose.yml                    # Orquestração PHP + MySQL
```
