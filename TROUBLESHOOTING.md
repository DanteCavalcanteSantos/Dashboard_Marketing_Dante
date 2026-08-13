# Notas técnicas — Dashboard de Marketing Digital

Anotações de bastidor do projeto. Não fazem parte da apresentação do case; ficam aqui para
referência de quem for reproduzir o ambiente.

## Erro de conexão Power BI × SQL Server (System.EnterpriseServices)

Durante o carregamento dos dados no Power BI, ocorreu o erro:

> Falha ao carregar o arquivo do assembly `System.EnterpriseServices, Version=4.0.0.0,
> Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a` para o tipo de fonte de dados `SQL`

O erro aparece quando o Power BI está desatualizado ou rodando sobre uma versão anterior do
gateway de dados.

### Solução aplicada

**1. Atualização do .NET Framework 4.8**

O Power BI depende de componentes do .NET Framework para inicializar conectores, assemblies e
bibliotecas de acesso ao SQL Server.

![Atualização do .NET Framework 4.8](Erros/.NetFramework.png)

Fonte: [Microsoft Learn — Error launching Power BI Desktop](https://learn.microsoft.com/pt-br/power-bi/connect-data/desktop-error-launching-desktop)

**2. Atualização do Power BI Desktop**

A versão instalada também estava comprometendo a conexão com o banco. Desinstalado e
reinstalado pela Microsoft Store.

- Versão anterior: `2.142.928.0` 64-bit (abril de 2025)
- Versão atual: `2.149.1429.0` 64-bit (novembro de 2025)

Com as duas atualizações, a conexão passou a funcionar:

![Conexão restabelecida](Erros/Erro%20resolvido.png)

Discussão relacionada:
[Server Fault — System.EnterpriseServices error connecting Excel/Power BI to SQL Server](https://serverfault.com/questions/1142336/system-enterpriseservices-error-when-trying-to-connect-excel-or-powerbi-to-a-sql)

## Referências consultadas para as definições de KPI

- [CPC — custo por clique](https://convertanaweb.com.br/calculadora-de-cpc-custo-por-clique/)
- [CPM — custo por mil impressões](https://blog.aqui.eletromidia.com.br/o-que-e-cpm/)
- [CTR — taxa de cliques](https://sebrae.com.br/sites/PortalSebrae/o-que-e-ctr-no-marketing-digital-e-como-melhorar,bd09941d02597810VgnVCM1000001b00320aRCRD)
- [CPV — custo por visita](https://www.ekyte.com/guide/pt-br/conceitos/custo-por-visita-cpv-no-marketing-digital-como-calcular-e-usar/)
- [Impressão em marketing digital](https://agencianovaacao.com.br/dicionario-de-marketing/o-que-e-impressao-no-marketing-digital/)
- [Engajamento com o conteúdo](https://clickup.com/pt-BR/blog/474043/engajamento-com-o-conteudo)
- [Google Analytics — conversões](https://support.google.com/analytics/answer/12159447?hl=pt-BR)
- [LTV — lifetime value](https://www.docusign.com/pt-br/blog/ltv)
- [Lei de Pareto](https://genyo.com.br/lei-de-pareto/)

### Nota sobre LTV

O cálculo de lifetime value precisaria da entidade "cliente", que as tabelas de marketing não
têm — elas registram *transações*, não clientes identificados. Uma adaptação usando transações
como proxy foi considerada, mas **a medida não chegou a ser implementada no modelo atual**.
Fica como possível evolução, caso o projeto passe a consumir uma base com identificação de
cliente.
