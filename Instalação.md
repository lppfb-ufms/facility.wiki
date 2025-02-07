# Clone o repositório

```bash
git clone https://github.com/lppfb-ufms/facility
cd facility
```

# Defina as variáveis de ambiente

```bash
cp .env.example .env
```

Edite o arquivo `.env` com a sua configuração:

```plaintext
EMAIL_USER=email@example.com
EMAIL_PASS=password
SESSION_COOKIE_SECRET=secret
DATABASE_URL=postgres://postgres:postgres@localhost:5432/facility
PGUSER=postgres
PGPASSWORD=postgres
PGDATABASE=facility
```

**EMAIL_USER** e **EMAIL_PASS** são as credenciais de envio de e-mail através do Gmail, é necessário ativar a autenticação de duas etapas e gerar uma senha de app para o seu e-mail. Detalhes para fazer isso estão neste [artigo de suporte do Google](https://support.google.com/accounts/answer/185833?hl=pt-BR)

**SESSION_COOKIE_SECRET** é a chave secreta para assinar os cookies de sessão. Caso não informada, será gerada automaticamente, porém todos os cookies se tornarão inválidos ao reiniciar o servidor. Para gerar uma chave persistente utilize o seguinte comando no terminal:

```bash
head -c20 /dev/urandom | base64
```

**DATABASE_URL**, **PGUSER**, **PGPASSWORD** e **PGDATABASE** são as credenciais de acesso ao banco de dados PostgreSQL. A URL de conexão é composta por `postgres://<user>:<password>@<host>:<port>/<database>`.

# Inicie a aplicação

No terminal, execute o comando:
```bash
docker compose up -d
```

A aplicação estará disponível na porta HTTP padrão (80) do servidor.

# Manutenção

Quando houver atualizações no repositório, faça o pull e reinicie a aplicação:

```bash
git pull
docker compose up -d --build
```