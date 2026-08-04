# Dashboard de Marketing Digital — três plataformas, um único painel de KPIs

Integração de Google Analytics, Google Ads e Meta Ads em SQL Server, consolidada em um
modelo de Power BI que calcula CPC, CPM, CTR, taxa de conversão e LTV lado a lado — sem
depender de exportar planilha de cada plataforma toda semana.

<!-- Exporte a página principal do Power BI para img/dashboard.png e descomente a linha:
![Dashboard de Marketing](img/dashboard.png)
-->

## Problema

Quem anuncia em mais de uma plataforma vive o mesmo problema: cada painel nativo tem sua
própria definição de clique, de impressão e de conversão. Comparar o custo por aquisição do
Google com o do Meta vira um exercício de planilha manual, refeito toda semana, com erro
embutido.

O projeto resolve isso na origem: normaliza as três fontes em um único banco, com chave de
origem (`source_system`) e nomenclatura unificada, para que o Power BI leia um modelo só.

## Dados

> **Aviso de transparência:** os dados são **sintéticos**, gerados por T-SQL com
> `CHECKSUM(NEWID())` para simular 90 dias de operação a partir de 01/01/2024 em 3 contas.
> Não há dado de cliente real. O objetivo do projeto é a modelagem — o esquema, a
> normalização entre plataformas e as métricas — não a análise de um anunciante específico.

| Tabela | Origem simulada | Colunas-chave |
|---|---|---|
| `ga` | Google Analytics | sessões, transações, receita de transações, 3 metas de conversão, source/medium |
| `gads` | Google Ads | custo, impressões, cliques, video views, retenção 25/50/75/100% |
| `meta` | Meta Ads | custo, impressões, link clicks, video views, retenção 25/50/75/100% |

Campanhas classificadas em Always On, Search, Awareness, Performance e Outros.

## Solução

**1. Modelagem no SQL Server** — `Querys/Tabelas_Marketing.sql`

Criação das três tabelas com tipos explícitos e chave primária identity, seguida da carga.
A classificação de campanha é resolvida no banco, não no Power BI:

```sql
CASE
    WHEN source_medium IN ('always_on', 'facebook aon | conversoes',
                           'instagram aon | conversoes', 'aon | google ads | conversoes',
                           'aon | youtube | conversoes')          THEN 'Always On'
    WHEN source_medium IN ('search conversoes',
                           'search conversoes | Brand')           THEN 'Search'
    WHEN source_medium IN ('Video | awareness')                   THEN 'Awareness'
    WHEN source_medium IN ('influencer', 'sendmail / email',
                           'push')                                THEN 'Performance'
    ELSE 'Outros'
END AS campaign
```

**2. Coluna de origem com constraint** — o que permite empilhar as três fontes sem perder
rastreabilidade:

```sql
ALTER TABLE ga   ADD source_system VARCHAR(10);
ALTER TABLE ga   ADD CONSTRAINT df_ga_source_system   DEFAULT 'GA'   FOR source_system;
ALTER TABLE gads ADD CONSTRAINT df_gads_source_system DEFAULT 'GADS' FOR source_system;
ALTER TABLE meta ADD CONSTRAINT df_meta_source_system DEFAULT 'META' FOR source_system;
```

**3. Views de consumo** — `Querys/view_ga.sql`, `view_gads.sql`, `view_meta.sql`

O Power BI nunca lê a tabela física. Lê views que já entregam os nomes em português e o
recorte necessário, isolando o relatório de mudanças no esquema:

```sql
CREATE VIEW vw_ga1 AS
SELECT id, date,
       account_id           AS id_conta,
       source_medium        AS recursos,
       campaign             AS campanha,
       sessions             AS sessoes,
       transactions         AS transacoes,
       transactions_revenue AS transacoes_receita,
       goal1_competions, goal2_competions, goal3_competions,
       source_system
FROM ga;
```

**4. KPIs no Power BI** — `Dashboard_Geral.pbix`

| KPI | Leitura |
|---|---|
| **CPC** | custo por clique — quanto custa trazer uma pessoa |
| **CPM** | custo por mil impressões — quanto custa ser visto |
| **CTR** | cliques ÷ impressões — se a criação está funcionando |
| **Taxa de conversão** | transações ÷ sessões |
| **Retenção de vídeo** | quartis 25/50/75/100% — onde a audiência abandona |
| **LTV** | valor no tempo, adaptado (ver nota) |

> **Nota metodológica sobre o LTV:** a base não tem identificador de cliente, apenas de
> transação. O LTV aqui é calculado sobre transações, não sobre clientes únicos — é uma
> aproximação de valor médio por transação no período e não substitui um LTV real de coorte.
> A limitação está registrada porque muda como o número deve ser lido.

## Stack

![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![T-SQL](https://img.shields.io/badge/T--SQL-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)

## Como reproduzir

1. Execute `Querys/Tabelas_Marketing.sql` em uma instância SQL Server — cria e popula as três
   tabelas com os dados sintéticos.
2. Execute `Querys/view_ga.sql`, `view_gads.sql` e `view_meta.sql` para criar as views.
3. Abra `Dashboard_Geral.pbix` e aponte a conexão para a sua instância.

> Requer .NET Framework 4.8 e uma versão recente do Power BI Desktop — ver
> [Solução de problemas](#solução-de-problemas).

## Estrutura

```
├── Dashboard_Geral.pbix          painel consolidado das três plataformas
├── Querys/
│   ├── Tabelas_Marketing.sql     DDL e carga das tabelas ga, gads e meta
│   ├── Organizando_Tabelas.sql   ajuste de identificadores de conta
│   ├── Cliente_SQL.sql           consultas de cliente
│   ├── Query_FaturasSQL.sql      consultas de faturamento
│   ├── Usuario_Query1.sql        consultas de usuário
│   ├── view_ga.sql               view do Google Analytics
│   ├── view_gads.sql             view do Google Ads
│   └── view_meta.sql             view do Meta Ads
├── Figuras/                      planos de fundo e ícones do painel
└── Erros/                        registro de troubleshooting
```

## Solução de problemas

**`System.EnterpriseServices` ao conectar o Power BI ao SQL Server**

```
Falha ao carregar o arquivo do assembly 'System.EnterpriseServices, Version=4.0.0.0,
Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a' para o tipo de fonte de dados 'SQL'
```

Acontece quando o Power BI Desktop está desatualizado e roda sobre uma versão antiga do
gateway de dados. O Power BI depende de componentes do .NET Framework para inicializar os
conectores e assemblies de acesso ao SQL Server.

Resolvido com duas ações:

1. **Atualizar o .NET Framework para 4.8** — ver
   [Microsoft Learn](https://learn.microsoft.com/pt-br/power-bi/connect-data/desktop-error-launching-desktop).

   ![Atualização do .NET Framework](Erros/.NetFramework.png)

2. **Reinstalar o Power BI Desktop** pela Microsoft Store.
   Versão anterior: `2.142.928.0` 64-bit (abril/2025) · versão que resolveu:
   `2.149.1429.0` 64-bit (novembro/2025).

   ![Erro resolvido](Erros/Erro%20resolvido.png)

Discussão relacionada:
[serverfault.com](https://serverfault.com/questions/1142336/system-enterpriseservices-error-when-trying-to-connect-excel-or-powerbi-to-a-sql)

## Referências de métricas

- [CPC — custo por clique](https://convertanaweb.com.br/calculadora-de-cpc-custo-por-clique/)
- [CPM — custo por mil impressões](https://blog.aqui.eletromidia.com.br/o-que-e-cpm/)
- [CTR — taxa de cliques](https://sebrae.com.br/sites/PortalSebrae/o-que-e-ctr-no-marketing-digital-e-como-melhorar,bd09941d02597810VgnVCM1000001b00320aRCRD)
- [CPV — custo por visita](https://www.ekyte.com/guide/pt-br/conceitos/custo-por-visita-cpv-no-marketing-digital-como-calcular-e-usar/)
- [Impressão em marketing digital](https://agencianovaacao.com.br/dicionario-de-marketing/o-que-e-impressao-no-marketing-digital/)
- [Engajamento com o conteúdo](https://clickup.com/pt-BR/blog/474043/engajamento-com-o-conteudo)
- [LTV — lifetime value](https://www.docusign.com/pt-br/blog/ltv)
- [Conversões no Google Analytics](https://support.google.com/analytics/answer/12159447?hl=pt-BR)
- [Lei de Pareto](https://genyo.com.br/lei-de-pareto/)

## Contato

Dante Cavalcante — análise de dados e Business Intelligence
📧 dante.cavalcante96@gmail.com

---

# English

**Digital Marketing Dashboard — three platforms, one KPI panel**

Google Analytics, Google Ads and Meta Ads normalized into a single SQL Server model and
consumed by Power BI through views, exposing CPC, CPM, CTR, conversion rate, video retention
quartiles and LTV side by side.

**Note:** the dataset is synthetic, generated in T-SQL to simulate 90 days across 3 accounts.
The project demonstrates schema design and cross-platform normalization, not the analysis of
a real advertiser.

Stack: SQL Server (T-SQL), Power BI.
