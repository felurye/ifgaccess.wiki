# Como Usar

## Interface Web

### Consultar tag

Ao aproximar uma tag **não cadastrada** do leitor, a tela de consulta exibe um alerta informando que a tag precisa ser cadastrada.

![Consultar tag não cadastrada](https://github.com/felurye/ifgaccess/blob/main/.github/images/consulta-tag-n-cadastrada.png)

Ao aproximar uma tag **cadastrada**, os dados do usuário vinculado são exibidos em tempo real.

![Consultar tag cadastrada](https://github.com/felurye/ifgaccess/blob/main/.github/images/consultar-tag-dados.png)

### Cadastrar usuário

Na página de cadastro, aproxime a tag do leitor para preencher automaticamente o campo "Tag". Em seguida, preencha os dados do usuário (nome, matrícula, telefone e e-mail) e confirme o cadastro.

![Cadastrar usuário/tag](https://github.com/felurye/ifgaccess/blob/main/.github/images/cadastro-usuario.png)

### Listar e gerenciar usuários

A página de usuários exibe todos os cadastros. É possível editar ou excluir cada usuário pela listagem.

![Lista de usuários](https://github.com/felurye/ifgaccess/blob/main/.github/images/usuarios.png)

### Editar usuário

Ao selecionar um usuário para edição, é possível atualizar nome, matrícula, telefone e e-mail.

![Editar usuário](https://github.com/felurye/ifgaccess/blob/main/.github/images/editar-usuario.png)

### Histórico de acessos

A página de acessos exibe todos os eventos registrados, com sala, nome, matrícula, data/hora de checkin e checkout.

![Lista de acessos](https://github.com/felurye/ifgaccess/blob/main/.github/images/acessos.png)

---

## Simular requisições via Postman

Caso não tenha o protótipo físico disponível, é possível simular as leituras de tag usando o Postman.

Faça um POST para:
```
http://localhost/func/createAccess.php
```

Com o body em `x-www-form-urlencoded`:

| Campo       | Valor de exemplo |
|-------------|-----------------|
| `tagResult` | `A1B2C3D4`      |
| `room`      | `S405`          |

![Postman](https://github.com/felurye/ifgaccess/blob/main/.github/images/postman-tag.png)

### Respostas possíveis

| Resposta                            | Significado                            |
|-------------------------------------|----------------------------------------|
| `Checkin`                           | Tag cadastrada, entrada registrada     |
| `Checkout`                          | Saída registrada para checkin pendente |
| `Wait for another user to checkout` | Sala ocupada por outro usuário         |
| `NOK`                               | Tag não encontrada no banco            |
