# Clonar e Rodar

## 1. Clonar o repositório

```bash
git clone https://github.com/felurye/ifgaccess.git
cd ifgaccess
```

## 2. Iniciar o servidor com Docker

```bash
docker-compose up --build -d
```

Isso sobe dois containers:
- **ifgaccess-apache** — PHP 7.4 + Apache, acessível em `http://localhost`
- **ifgaccess-db** — MySQL, acessível na porta `3306`

## 3. Criar as tabelas no banco de dados

```bash
docker exec -i ifgaccess-db mysql -u ifgaccess -proot ifgaccess < codes/db_create_tables.sql
```

Acesse a interface Web em:

```
http://localhost
```

## 4. Configurar e gravar o firmware no ESP8266

Abra `codes/nodemcu-access-control-code.ino` na Arduino IDE e edite as seguintes linhas:

```cpp
// Linhas 17–18: credenciais da rede Wi-Fi
const char* ssid     = "NOME_DA_REDE";
const char* password = "SENHA_DA_REDE";

// Linha 67: identificador da sala monitorada por este dispositivo
postData = "tagResult=" + tagResult + "&room=S405"; // substitua S405 pelo ID da sala

// Linha 70: IP do servidor onde o IFGAccess está rodando
http.begin(wifiClient, "http://192.168.X.X/func/createAccess.php");
```

> **Dica:** Use `ipconfig` (Windows) ou `ip addr` (Linux/macOS) para descobrir o IP da máquina que está rodando o Docker na sua rede local.

Após as alterações, na Arduino IDE:
1. Selecione a placa `NodeMCU 1.0 (ESP-12E Module)`
2. Selecione a porta COM correspondente
3. Clique em **Upload**

---

Para mais informações sobre como usar o sistema, veja [Como usar](Como-usar).
