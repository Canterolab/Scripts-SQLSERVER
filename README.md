# Scripts SQL Server

Stored procedures em T-SQL para indicadores de uma operação de suporte: volume de chamados fechados e avaliação de atendimento por analista.

## Procedures

| Script | O que retorna | Parâmetros |
| :--- | :--- | :--- |
| [SP_CHAMADOS_FECHADOS_ANALISTA](SP_CHAMADOS_FECHADOS_ANALISTA.sql) | Chamados fechados no dia por analista, somando TomTicket e Sults | `@DATA` |
| [SP_GAMIFICACAO_AVALIACOES_ANALISTAS](SP_GAMIFICACAO_AVALIACOES_ANALISTAS.sql) | Quantidade de cada nota (1 a 10), total, pontos e média por analista | `@DATA_INICIO`, `@DATA_FIM` |

## Como usar

Execute o script no banco para criar ou atualizar a procedure e depois chame:

```sql
EXEC dbo.SP_CHAMADOS_FECHADOS_ANALISTA
    @DATA = '2026-12-01';

EXEC dbo.SP_GAMIFICACAO_AVALIACOES_ANALISTAS
    @DATA_INICIO = '2026-12-01',
    @DATA_FIM    = '2026-12-31';
```

Na segunda, o período considera a data de criação do chamado e inclui o dia final inteiro.

## Tabelas usadas

| Tabela | Colunas | Usada em |
| :--- | :--- | :--- |
| `TOMTICKET_CHAMADOS` | `id`, `operator_name`, `creation_date`, `data_finalizacao` | As duas |
| `SULTS_CHAMADOS` | `responsavel_nome`, `data_finalizacao` | Chamados fechados |
| `AVALIACAO_ATENDIMENTOS` | `id_atendimento`, `avaliacao` | Avaliações |

Os nomes de analistas nos scripts são fictícios. Ajuste o `CASE` e o prefixo `SMS - ` à sua base. `CREATE OR ALTER` pede SQL Server 2016 SP1 ou superior.

## Material de apoio

[Introdução ao SQL](docs/introducao-sql.md): criação de tabelas, `INSERT`, `SELECT`, `UPDATE`, `DELETE` e `JOIN` para quem está começando.

---

Alef Cantero · [canterolab.com.br](https://canterolab.com.br) · [Perfil no GitHub](https://github.com/Canterolab)
