# Sistema de Gestão de Estoque 🚀

Este é um projeto de uma **API REST** para gerenciamento e controle de estoque de produtos e componentes de hardware, desenvolvida em Java com o ecossistema Spring Boot e persistência de dados no PostgreSQL.

O foco principal do projeto foi a implementação de regras de negócio robustas no back-end para garantir a integridade dos dados, preparando a base para futuras integrações com ferramentas de análise de dados, como o Power BI.

---

## 🛠️ Tecnologias Utilizadas

* **Java** (Versão estável)
* **Spring Boot** (Ambiente robusto de desenvolvimento)
* **Spring Data JPA / Hibernate** (Abstração da camada de banco de dados)
* **PostgreSQL** (Banco de dados relacional de produção)
* **Postman** (Testes de integração das rotas da API)

---

## ⚙️ Funcionalidades Principais

1.  **Cadastro e Consulta de Produtos:** Controle completo dos itens disponíveis com seus respectivos preços e quantidades na prateleira.
2.  **Validação e Trava de Estoque Blindada:** O sistema analisa cada movimentação do tipo `SAIDA`. Caso a quantidade solicitada seja maior do que o saldo atual no banco de dados, a transação é abortada por uma exceção customizada, impedindo o estoque de ficar negativo.
3.  **Cálculo Automático de Saldo:** O sistema lê os registros atuais do PostgreSQL e atualiza automaticamente as quantidades do produto de acordo com a movimentação (`ENTRADA` soma ao saldo; `SAIDA` subtrai do saldo).
4.  **Auditoria Automatizada no Servidor:** Cada movimentação é carimbada com a data exata do momento da operação gerada no servidor via `LocalDate`, impedindo adulterações manuais e gerando um histórico confiável.

---

## 🔌 Rotas da API (Endpoints)

### Produtos
* `POST /produtos` - Cadastra um novo produto no banco de dados.
* `GET /produtos` - Lista todos os produtos cadastrados com seus saldos atualizados.

### Movimentações
* `POST /movimentacoes` - Registra uma nova operação e atualiza o saldo do produto.
    * *Payload esperado:*
    ```json
    {
      "tipo": "SAIDA",
      "quantidade": 10,
      "produto": {
        "id": 1
      }
    }
    ```
* `GET /movimentacoes` - Retorna o extrato completo e o histórico de auditoria de todas as entradas e saídas.

---

## 👨‍💻 Autor

* **Victor Mannoel** 
