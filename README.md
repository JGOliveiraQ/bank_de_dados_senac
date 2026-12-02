<div align="center">

# Banco de Dados — Cafeteria Aroma Café

**Modelo relacional em MySQL com DDL, DML e consultas de exemplo.**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Workbench](https://img.shields.io/badge/MySQL_Workbench-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Senac](https://img.shields.io/badge/Senac-000000?style=for-the-badge)

</div>

## Sobre

Projeto acadêmico de modelagem de banco de dados relacional para a **Cafeteria Aroma Café**. O script SQL cria o banco, as tabelas, os relacionamentos e dados de exemplo, além de demonstrar consultas, atualizações e exclusões.

O objetivo é praticar **DDL**, **DML**, chaves primárias, chaves estrangeiras e consultas com `JOIN`.

## Modelo de dados

```mermaid
erDiagram
    CLIENTES ||--o{ PEDIDOS : faz
    PEDIDOS ||--o{ ITENS_PEDIDO : contem
    PRODUTOS ||--o{ ITENS_PEDIDO : compoe

    CLIENTES {
        int cliente_id PK
        varchar nome
        varchar email
        varchar telefone
    }

    PRODUTOS {
        int produto_id PK
        varchar nome
        decimal preco
        int estoque
    }

    PEDIDOS {
        int pedido_id PK
        int cliente_id FK
        date data_pedido
        decimal valor_total
    }

    ITENS_PEDIDO {
        int item_id PK
        int pedido_id FK
        int produto_id FK
        int quantidade
    }
```

### Tabelas

| Tabela | Descrição |
|---|---|
| `Clientes` | Nome, e-mail e telefone dos clientes |
| `Produtos` | Nome, preço e estoque dos produtos |
| `Pedidos` | Pedido, cliente, data e valor total |
| `Itens_Pedido` | Itens de cada pedido, com produto e quantidade |

## Script

O arquivo `banco de dados.sql` contém:

1. Criação do banco `cafeteria_aroma`.
2. Criação das tabelas com chaves primárias e estrangeiras.
3. Inserção de clientes, produtos, pedidos e itens.
4. Consultas de clientes, produtos e pedidos.
5. Atualização de estoque.
6. Exclusão de cliente.
7. Consultas com `JOIN` para pedidos e itens.

## Como executar

### MySQL Workbench

1. Abra o MySQL Workbench e conecte-se ao servidor.
2. Vá em **File → Open SQL Script** e selecione `banco de dados.sql`.
3. Execute o script completo.
4. Atualize o painel **Schemas** para ver o banco `cafeteria_aroma`.

### Linha de comando

```bash
mysql -u root -p < "banco de dados.sql"
```

Ou, dentro do MySQL:

```sql
SOURCE caminho/para/banco de dados.sql;
```

## Consultas de exemplo

```sql
-- Pedidos com o nome do cliente
SELECT
    p.pedido_id,
    c.nome AS cliente,
    p.data_pedido,
    p.valor_total
FROM Pedidos p
JOIN Clientes c ON p.cliente_id = c.cliente_id;

-- Itens de cada pedido
SELECT
    i.pedido_id,
    pr.nome AS produto,
    i.quantidade
FROM Itens_Pedido i
JOIN Produtos pr ON i.produto_id = pr.produto_id;
```

## Observações

- O script usa `CREATE DATABASE` e `USE`, portanto execute com um usuário com permissão de criação.
- O `DELETE` de cliente é apenas demonstrativo; em um banco real, avalie usar `ON DELETE CASCADE` ou restringir a exclusão.
- O modelo pode evoluir com status do pedido, forma de pagamento e controle de estoque transacional.

## Tecnologias

- MySQL 8
- MySQL Workbench
- SQL (DDL e DML)

---

Atividade desenvolvida para o curso de **Análise e Desenvolvimento de Sistemas — Senac**.
