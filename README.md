# Enterprise ERP

ERP de portfólio para uma distribuidora fictícia. O projeto acompanha uma venda desde a negociação com o cliente até a saída dos produtos do estoque e a confirmação do pagamento.


https://github.com/user-attachments/assets/2e60fe09-b649-40b5-ac63-7846f3336f3e


## Como rodar

Com o **Docker Desktop** em execução, clone o repositório e entre na pasta do projeto:

```bash
git clone https://github.com/lucas-mcd/Enterprise-ERP.git
cd Enterprise-ERP
```

### 1. Gere a configuração local

Na primeira instalação, execute o comando abaixo. Ele cria o `.env` com uma senha aleatória para o banco e uma chave de autenticação para a API. Se você já tem um `.env`, pule esta etapa.

```bash
docker run --rm -v "./:/projeto" -w /projeto python:3.12-slim python -c "import secrets; from pathlib import Path; p = Path('.env'); p.exists() or p.write_text('POSTGRES_PASSWORD=' + secrets.token_hex(24) + '\nJWT_SECRET=' + secrets.token_hex(32) + '\nPUBLIC_ORIGIN=http://localhost:8080\nREFRESH_COOKIE_SECURE=false\n', encoding='utf-8')"
```

### 2. Inicie o ERP

```bash
docker compose up -d --build --wait
```

Quando o comando terminar, o ERP estará disponível em [http://localhost:8080](http://localhost:8080).

### 3. Crie as contas e faça o primeiro login

```bash
docker compose exec api python -m erp.shared.infrastructure.database.seed --training
```

O comando cria uma empresa de treinamento com produtos, estoque e oportunidades de venda. Os e-mails já vêm definidos. **Você escolhe a senha de cada conta** quando o terminal pedir. Use de 14 a 128 caracteres e pressione Enter para confirmar. A senha fica invisível enquanto você digita.

| Perfil | E-mail | O que testar |
| --- | --- | --- |
| Vendedor | `vendedor@enterprise.com` | Converter oportunidades, concluir pedidos e consultar o estoque |
| Financeiro | `financeiro@enterprise.com` | Conferir recebíveis, conciliar o extrato e gerar relatórios |
| Administrador | `admin@enterprise.com` | Explorar todos os módulos |

Ao terminar, o terminal exibe o `tenant_id`, que identifica sua empresa. Copie esse valor, abra a [tela de login](http://localhost:8080) e clique em **Configuração da empresa**. Cole o `tenant_id` e entre com o e-mail e a senha do perfil escolhido.

Nos próximos acessos, basta executar `docker compose up -d --wait` e usar as mesmas credenciais. Para parar o ERP, execute `docker compose stop`.

## Uma venda para testar

A empresa de treinamento começa com **10 kits em estoque**. A oportunidade **Reposição Aurora** representa uma venda de **3 kits a R$ 200 cada**.

1. Entre como **vendedor**. Em **Vendas → Clientes & CRM**, selecione **Operação real** para editar os dados fictícios da empresa de treinamento.
2. Abra **Reposição Aurora** e clique em **Converter em pedido**. O ERP verifica o limite de crédito do cliente antes de criar o pedido.
3. Clique em **Abrir pedido** e conclua a venda. No histórico do produto, confira a saída de 3 unidades e o saldo de **7 kits**. A mesma operação gera **R$ 600 a receber**.
4. Saia e entre como **financeiro**, usando o mesmo `tenant_id`. Em **Financeiro → Conciliação bancária**, selecione **Operação real**, baixe o extrato de exemplo e importe o arquivo. Confira o lançamento de R$ 600 e confirme o recebimento.

Para testar o limite de crédito, tente converter a oportunidade **Pedido acima do limite**. O ERP informa o motivo do bloqueio e mantém a negociação no funil.

## O que tem no projeto

Além das vendas, o ERP reúne compras e fornecedores, estoque, contas a pagar e a receber, centros de custo, aprovações e relatórios em PDF, CSV e Excel. Cada perfil tem suas permissões, e as alterações ficam registradas na auditoria.

A interface usa **React e TypeScript**. A API usa **FastAPI, SQLAlchemy e PostgreSQL**. A baixa de estoque e a criação do recebível acontecem na mesma transação. Os PDFs são gerados em segundo plano com **Celery e Redis** e ficam disponíveis em **Meus relatórios**.

Os testes usam **Pytest, Vitest e Playwright**. O teste de ponta a ponta reproduz a venda no navegador com os perfis comercial e financeiro, desde a conversão da oportunidade até o download do PDF.
