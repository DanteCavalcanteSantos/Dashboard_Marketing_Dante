# Dashboard de Marketing Digital — três plataformas, um único painel de KPIs

Integração de Google Analytics, Google Ads e Meta Ads em SQL Server, consolidada em um
modelo de Power BI que calcula CPC, CPM, CTR, CPV e ROAS lado a lado — sem depender de
exportar planilha de cada plataforma toda semana.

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

**4. Modelo e KPIs no Power BI** — `Dashboard_Geral.pbix`

O modelo tem cinco tabelas: `Tabela_GoogleAds`, `Tabela_GoogleAnalytics`, `Tabela_Meta`, uma
`Calendario` comum às três — que permite filtrar as plataformas pelo mesmo eixo de tempo — e
uma tabela `Medidas` dedicada, sem dados, só para organizar os cálculos.

Métricas de **custo e eficiência**, calculadas por plataforma porque cada uma tem sua própria
definição de clique (`clicks` no Google Ads, `link_clicks` no Meta):

| Medida | Google Ads | Meta | Leitura |
|---|---|---|---|
| CPC — custo por clique | `CPC_GADS` | `CPC_Meta` | quanto custa trazer uma pessoa |
| CPM — custo por mil impressões | `CPM_GADS` | `CPM_META` | quanto custa ser visto |
| CTR — taxa de cliques | `CTR_GADS` | `CTR_META` | se a criação está funcionando |
| CPV — custo por visualização | `CPV_GADS` | `CPV_META` | eficiência das campanhas de vídeo |

Métricas de **resultado**, consolidadas:

- `Receita_Total` e `Custo_Total` — as duas pontas do investimento.
- `ROAS` — retorno sobre o investimento em anúncios; a resposta direta a "quanto voltou por
  real gasto".
- `CR_GA` — taxa de conversão medida no Google Analytics.
- `Total_impressoes` e `Total_Clicks` — volume agregado das plataformas.
- `Funil_Sessoes_Index`, `Funil_Cliques_Index`, `Funil_Transacoes_Index` — os três degraus do
  funil normalizados em índice, o que permite comparar a queda entre etapas mesmo com as
  métricas em escalas muito diferentes.
- `Atualizacao` — carimbo da última atualização, visível no relatório.

As colunas de retenção de vídeo (`watch_25`, `watch_50`, `watch_75`, `watch_100`) estão
disponíveis nas duas plataformas de mídia paga e mostram onde a audiência abandona.

> **Nota sobre LTV:** o cálculo de lifetime value precisaria da entidade "cliente", que estas
> tabelas não têm — elas registram *transações*, não clientes identificados. Uma adaptação
> usando transações como proxy chegou a ser estudada, mas **não está implementada no modelo
> atual**. Fica como evolução, caso o projeto passe a consumir uma base com identificação de
> cliente.

**5. Páginas do relatório**

- **Geral** — visão consolidada das três plataformas.
- **Google Ads**, **Meta**, **Google Analytics** — uma página por fonte, para descer ao
  detalhe de campanha sem perder o contexto do filtro.

## Stack

![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![T-SQL](https://img.shields.io/badge/T--SQL-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=flat&logo=powerbi&logoColor=black)

## Como reproduzir

1. Execute `Querys/Tabelas_Marketing.sql` em uma instância SQL Server — cria e popula as três
   tabelas com os dados sintéticos.
2. Execute `Querys/view_ga.sql`, `view_gads.sql` e `view_meta.sql` para criar as views.
3. Abra `Dashboard_Geral.pbix` e aponte a conexão para a sua instância.

> Requer .NET Framework 4.8 e uma versão recente do Power BI Desktop. Erros de conexão entre
> Power BI e SQL Server estão documentados em [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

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
├── Erros/                        prints do troubleshooting
└── TROUBLESHOOTING.md            erros de conexão e referências de métricas
```

## Contato

Dante Cavalcante — análise de dados e Business Intelligence
📧 dante.cavalcante96@gmail.com

---

# English

**Digital Marketing Dashboard — three platforms, one KPI panel**

Google Analytics, Google Ads and Meta Ads normalized into a single SQL Server model and
consumed by Power BI through views. Cost and efficiency KPIs (CPC, CPM, CTR, CPV) are
calculated per platform, since each one defines a click differently; revenue-side metrics
(ROAS, conversion rate, funnel indexes) are consolidated across sources.

**Note:** the dataset is synthetic, generated in T-SQL to simulate 90 days across 3 accounts.
The project demonstrates schema design and cross-platform normalization, not the analysis of
a real advertiser.

Stack: SQL Server (T-SQL), Power BI, DAX.
