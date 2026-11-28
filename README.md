# Enterprise ERP · Distribuidora Horizonte

ERP para acompanhar uma venda desde a negociação até o recebimento. Comercial, estoque e financeiro trabalham sobre o mesmo pedido, com permissões por empresa e histórico das operações.

![Funil comercial da empresa de treinamento](docs/imagens/funil.png)

## Uma venda de R$ 600

A distribuidora tem **10 kits** em estoque. O vendedor converte a oportunidade **Reposição Aurora** em um pedido de três kits a R$ 200. A conversão verifica o limite de crédito. Ao concluir o pedido, o estoque cai para **7** e o ERP gera **R$ 600 a receber**. O financeiro revisa o movimento de extrato e confirma a liquidação.

| Pedido comercial | Conciliação financeira |
| --- | --- |
| ![Detalhes do pedido e produtos](docs/imagens/pedido.png) | ![Revisão do recebível de R$ 600](docs/imagens/conciliacao.png) |

## Rodar localmente

**Quem já usa o Passo 7 deve seguir o [guia de atualização](docs/ATUALIZACAO.md).** Para uma primeira instalação, abra o PowerShell na pasta que contém o arquivo `docker-compose.yml`. É necessário ter o Docker Desktop em execução, com Compose e contêineres Linux.

1. Execute `Copy-Item .env.example .env`. No arquivo criado, troque os valores de exemplo de `POSTGRES_PASSWORD` e `JWT_SECRET` por segredos locais aleatórios. Use uma senha alfanumérica para o banco e pelo menos 32 caracteres para o segredo JWT.
2. Execute `docker compose up -d --build` e depois `docker compose ps`. A API precisa estar saudável.
3. Execute `docker compose exec api python -m erp.shared.infrastructure.database.seed --training`. Escolha as senhas solicitadas e guarde o **tenant_id** retornado. Cada execução cria uma empresa isolada com estoque e oportunidades editáveis para um novo ensaio.
4. Abra [o ERP local](http://localhost:8080). Em **Configuração da empresa**, cole o identificador do treinamento. Entre com `vendedor@enterprise.com` e a senha que escolheu. Para a segunda etapa, use `financeiro@enterprise.com` com o mesmo identificador. O terceiro perfil disponível é `admin@enterprise.com`.
5. Após o login, abra [o funil editável](http://localhost:8080/app/vendas?source=real&tab=crm). No Financeiro, abra [a conciliação do treinamento](http://localhost:8080/app/financeiro?source=real&tab=bank). Prepare a empresa no dia da gravação para que vencimento e extrato coincidam.

A opção **Operação real** permite gravar transações na empresa selecionada. Na empresa de treinamento, os registros são fictícios. Para explorar os demais módulos com o acervo de exemplos de leitura, o seed tradicional continua disponível com `--demo` e o identificador padrão `11111111-1111-4111-8111-111111111111`.

## Decisões de engenharia

| Decisão | Consequência para a operação |
| --- | --- |
| Monólito modular em FastAPI, SQLAlchemy e PostgreSQL | Concluir um pedido grava estoque, movimentações e recebível na mesma transação. Falta de saldo em um item reverte a operação inteira. |
| Empresa e permissões obtidas da sessão | O vendedor pode concluir a venda e consultar o estoque. A conciliação exige permissão financeira. Comandos e consultas respeitam a empresa autenticada. |
| Crédito compartilhado entre CRM e venda direta | O cliente cadastrado possui uma exposição que considera pedidos vinculados em aberto. Cancelar um rascunho libera esse compromisso. Pedidos históricos sem vínculo preservam a contraparte original. |
| Fila persistida e processamento por Celery | A solicitação de PDF é registrada no PostgreSQL. Beat agenda o trabalho, Redis transporta a tarefa e o worker gera o arquivo. O usuário recupera o PDF em **Meus relatórios**. |
| Interface React e TypeScript | React Router organiza a navegação, TanStack Query atualiza consultas e os módulos são carregados sob demanda. Tipos de identidade e do histórico de relatórios derivam do OpenAPI. |

Também há compras, aprovações, fluxo de caixa, projetos, patrimônio, RH e fiscal. Os cálculos fiscais e de folha são demonstrativos. O extrato de treinamento é gerado localmente. A conciliação requer confirmação manual.

## Verificar e explorar

- [O que mudou desde o Passo 7](docs/VERSAO_080.md).
- [Validação desta versão](docs/VALIDATION.md) e [workflow de CI](.github/workflows/ci.yml).
- [Teste de ponta a ponta com os perfis comercial e financeiro](frontend/e2e/venda.spec.ts).
- [Contrato OpenAPI](docs/openapi.json) e documentação interativa local em [localhost:8000/docs](http://localhost:8000/docs).
- [Arquitetura do projeto](docs/ARCHITECTURE.md) e [roteiro para a gravação](docs/GRAVACAO.md).
