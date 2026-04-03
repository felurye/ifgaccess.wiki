# Funcionalidades

## Gestão de Usuários

- **Cadastro** de usuários com vínculo a uma tag RFID, informando nome, matrícula, e-mail e telefone
- **Listagem** de todos os usuários cadastrados com opções de edição e exclusão
- **Edição** dos dados do usuário (exceto a tag vinculada)
- **Exclusão** de usuários do sistema
- **Preenchimento automático da tag** na tela de cadastro: ao aproximar a tag do leitor, o campo é preenchido via polling jQuery (intervalo de 500 ms)

## Controle de Acesso

- **Checkin automático**: ao aproximar uma tag cadastrada do leitor, o sistema registra a entrada do usuário na sala com timestamp
- **Checkout automático**: ao aproximar a mesma tag novamente, o sistema registra a saída do usuário
- **Prevenção de acesso simultâneo**: enquanto um usuário estiver com checkin aberto em uma sala, outro usuário não consegue entrar — o sistema retorna aviso até que o primeiro realize checkout
- **Feedback em tempo real** no display LCD 16x2 I2C conectado ao ESP8266, informando o resultado de cada leitura

## Consulta e Auditoria

- **Consulta de tag em tempo real**: a página de consulta exibe os dados do usuário vinculado à última tag lida, com atualização automática
- **Histórico de acessos**: registro completo de todas as entradas e saídas, com sala, nome do usuário, matrícula, data/hora de checkin e checkout
- **Tags não cadastradas**: o sistema identifica tags desconhecidas e informa que a tag precisa ser cadastrada

## Respostas do Sistema (ESP8266 ↔ Servidor)

| Resposta do servidor                | Significado                            | Display LCD          |
|-------------------------------------|----------------------------------------|----------------------|
| `Checkin`                           | Tag cadastrada, entrada registrada     | "Acesso liberado!"   |
| `Checkout`                          | Saída registrada para checkin pendente | "Checkout!!!"        |
| `Wait for another user to checkout` | Sala ocupada por outro usuário         | "Aguarde checkout!"  |
| `NOK`                               | Tag não encontrada no banco            | "Acesso negado!"     |
