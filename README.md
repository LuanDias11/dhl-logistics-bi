# DHL Logistics BI

Dashboard desenvolvido em **Power BI** para análise de operações logísticas, com foco em vendas, recebimentos, clientes, fornecedores e desempenho de produtos.

> **Contexto:** projeto de portfólio elaborado a partir de uma base de teste com dados genéricos. Não representa indicadores oficiais, sistemas internos ou resultados operacionais reais da DHL.

## Objetivo

Consolidar dados de recebimento e expedição em uma visão analítica, facilitando o acompanhamento de volumes, tendências, concentração por cliente e fornecedor e comportamento das operações.

## Dashboard

O relatório está organizado em quatro páginas:

1. **Visão Executiva** — visão consolidada dos principais indicadores e tendências.
2. **Análise de Vendas** — desempenho por cliente, produto, cidade e UF, além de padrões por dia da semana e horário.
3. **Análise de Recebimento** — acompanhamento de volumes recebidos, fornecedores, produtos e informações de validade.
4. **Glossário** — definições dos indicadores e termos utilizados no relatório.

## Fonte de dados

Foram consideradas exclusivamente as duas tabelas do arquivo de teste:

- **Notas Fiscais - Recebimento** — 2.115 registros.
- **Notas Fiscais - Expedição** — 3.274 registros.

As abas auxiliares do arquivo de origem não fazem parte da análise e a planilha Excel original não está incluída neste repositório.

## Tecnologias e recursos

- **Power BI Desktop** — construção do relatório e camada semântica.
- **Power Query** — preparação e transformação dos dados.
- **DAX** — medidas, indicadores e regras analíticas.
- **Modelagem dimensional** — organização das tabelas fato e dimensões compartilhadas.

## Modelo analítico

O modelo utiliza duas tabelas fato — recebimento e expedição — relacionadas a dimensões comuns, como calendário e produtos, para permitir análises integradas entre os processos.

## Indicadores e análises

Entre os elementos contemplados no relatório:

- volumes recebidos e expedidos;
- clientes, cidades e produtos atendidos;
- evolução temporal das vendas e dos recebimentos;
- participação dos principais clientes, produtos e fornecedores;
- distribuição geográfica das vendas;
- padrões de movimentação por dia da semana e hora;
- recorrência de compras por cliente;
- acompanhamento de datas de recebimento e validade.

## Premissas e limitações

- A base é genérica e destinada a demonstração técnica.
- Os resultados apresentados não devem ser interpretados como números oficiais da DHL.
- A comparação entre recebimento e expedição considera os registros disponíveis nas respectivas tabelas.
- Indicadores que dependem de saldo médio de estoque ou de atributos não presentes na fonte não podem ser calculados diretamente com precisão.

## Arquivo Power BI

O arquivo fonte atualizado ainda precisa ser enviado para a pasta `dashboard/` deste repositório com o nome `DHL_Logistics_BI.pbix`. A planilha Excel original foi mantida fora do repositório.

---

Desenvolvido como projeto de portfólio para demonstrar competências em Business Intelligence, modelagem de dados, Power Query, DAX e visualização de indicadores logísticos.
