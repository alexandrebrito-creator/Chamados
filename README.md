# Sistema de Chamados

Site para **abrir, ver, editar e excluir chamados de suporte técnico**, direto pelo navegador.

**Instituição:** SENAI Candeias
**Professor Orientador:** Adalberto Santana
**Atividade:** 04.1 - Front-End Interativo

![Demonstração do Sistema de Chamados](docs/demo.gif)

---

## O que o sistema faz

- **Criar** um chamado (título, solicitante, prioridade, status e descrição)
- **Listar** todos os chamados em uma tabela, com busca
- **Editar** um chamado ou mudar só o status
- **Excluir** um chamado

## Como ele funciona

```
Navegador (HTML + CSS + JavaScript)
        │
        ▼
Servidor (Node.js + Express)  ──►  Banco de dados (MySQL)
```

O navegador mostra a tela. O servidor recebe os pedidos e salva tudo no MySQL.

---

## Passo a passo para rodar (Windows)

### O que você precisa ter instalado

| Programa | Onde baixar |
|----------|-------------|
| **Node.js** (versão 18 ou mais nova) | https://nodejs.org |
| **MySQL 8** | https://dev.mysql.com/downloads/installer/ |

Na instalação do MySQL você escolhe uma **senha para o usuário `root`**. Anote essa senha, você vai precisar dela.

---

### Passo 1: Colocar a sua senha do MySQL no projeto

Abra o arquivo [backend/config/db.js](backend/config/db.js) e troque `1234` pela **sua** senha do MySQL:

```js
password: process.env.DB_PASSWORD || '1234',
```

Salve o arquivo.

---

### Passo 2: Criar o banco de dados

Escolha **um** dos jeitos abaixo.

**Jeito A: pelo MySQL Workbench (mais fácil)**

1. Abra o **MySQL Workbench** e entre na conexão `root`
2. Vá em **File > Open SQL Script** e abra o arquivo `database/script.sql`
3. Clique no **raio ⚡** para executar

**Jeito B: pelo terminal**

Abra o terminal na pasta do projeto e rode:

```powershell
cmd /c '"C:\Program Files\MySQL\MySQL Server 8.0\bin\mysql.exe" -u root -p < database\script.sql'
```

Digite a sua senha quando ela for pedida.

> Isso cria o banco `sistema_chamados`, a tabela `chamados` e 4 chamados de exemplo. **Você só precisa fazer isso uma vez.**

---

### Passo 3: Instalar as dependências

No terminal, entre na pasta `backend` e instale:

```powershell
cd backend
npm install
```

**Também só precisa fazer uma vez.**

---

### Passo 4: Ligar o servidor

Ainda dentro da pasta `backend`, rode:

```powershell
node server.js
```

Deve aparecer:

```text
API rodando em http://localhost:3000
```

**Deixe esse terminal aberto.** Se você fechar o terminal, o site para.

---

### Passo 5: Abrir o site

Abra o navegador e acesse: **http://localhost:3000**

Pronto! ✅

---

## Deu erro? Veja aqui

| Erro | O que fazer |
|------|-------------|
| `'mysql' não é reconhecido...` | Use o **Jeito A** (Workbench) ou o comando completo do **Jeito B** do Passo 2. |
| `Access denied for user 'root'` | A senha no `db.js` está errada. Volte ao **Passo 1**. |
| `Unknown database 'sistema_chamados'` | O banco não foi criado. Faça o **Passo 2**. |
| `EADDRINUSE ... 3000` | Já tem outro programa usando a porta 3000. Feche-o ou rode o servidor em outra porta (veja abaixo). |
| `Cannot find module 'express'` | Você esqueceu o **Passo 3** (`npm install`). |

**Para rodar em outra porta** (por exemplo, a 3001):

```powershell
$env:PORT = "3001"
node server.js
```

Depois acesse **http://localhost:3001**.

---

## Para quem quer saber mais

### Pastas do projeto

```
backend/      → servidor (Node.js + Express)
  config/db.js       → conexão com o MySQL
  controllers/       → o que cada operação faz
  routes/            → os endereços da API
  server.js          → arquivo que liga o servidor
database/     → script.sql que cria o banco
frontend/     → a tela do site (HTML, CSS e JavaScript)
postman/      → arquivo para testar a API no Postman
docs/         → GIF de demonstração
```

### Endereços da API

| Método   | Endereço             | O que faz                   |
|----------|----------------------|-----------------------------|
| `POST`   | `/api/chamados`      | Cria um chamado             |
| `GET`    | `/api/chamados`      | Lista todos os chamados     |
| `GET`    | `/api/chamados/:id`  | Mostra um chamado           |
| `PUT`    | `/api/chamados/:id`  | Atualiza um chamado         |
| `DELETE` | `/api/chamados/:id`  | Exclui um chamado           |

**Campos de um chamado:**

- `titulo`: **obrigatório**
- `solicitante`: **obrigatório**
- `descricao`: opcional
- `prioridade`: `baixa`, `media`, `alta` ou `urgente`
- `status`: `aberto`, `em_andamento`, `resolvido` ou `fechado`

### Testar no Postman (opcional)

Importe o arquivo `postman/collection.json` no Postman. Ele já está configurado para `http://localhost:3000`.

### Usar Docker em vez de instalar o MySQL (opcional)

Se você tem Docker, pode trocar o Passo 2 por este comando:

```powershell
docker compose up -d
```

Atenção: nesse caso a senha do banco é `root`, então coloque `root` no `db.js`.

---

## Licença

MIT. Projeto educacional do SENAI Candeias.
