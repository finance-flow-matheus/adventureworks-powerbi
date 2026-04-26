# Modelagem semântica

## Princípio

O modelo Power BI é uma camada **read-only de visualização** sobre o
catálogo Gold do Databricks. Nada de transformação pesada aqui — se
precisar de cálculo derivado complexo, faça na Gold do Databricks
e exponha via view.

## Decisões

### Conexão

- **Modo**: DirectQuery (não Import).
- **Por quê**: dados já estão modelados na Gold, evitamos duplicação,
  e o Free Edition do Databricks tem cota suficiente pra demo.
- **Trade-off**: cada visual = 1 query. Performance depende do
  warehouse estar quente. Para produção, considerar Import + refresh.

### Tabelas no modelo

(preencher conforme as views forem importadas)

| View Gold | Papel no modelo | Granularidade |
|---|---|---|
| `kpi_receita_mensal` | Fact | Mês × Território |
| `kpi_receita_por_produto` | Fact | Mês × Produto |
| `kpi_performance_vendedor` | Fact | Ano × Vendedor |
| `kpi_clientes_rfm` | Fact | Cliente |
| `kpi_produtos_abc` | Fact + dim derivada | Produto |

### Dimensões compartilhadas

Por enquanto, sem dimensões físicas — cada KPI traz suas chaves
desnormalizadas (territory_name, category_name, etc). Se duas KPIs
precisarem cruzar, criamos dimensões depois.

### Medidas DAX

Princípio: medida só quando precisa de filtro/contexto. Se a view
já entrega o número agregado, **não duplica em DAX**.

Casos legítimos para DAX:
- Variação MoM/YoY sobre `kpi_receita_mensal`
- Tooltips contextuais
- Conditional formatting

### Convenções de nome

- Tabelas: nome da view (`kpi_receita_mensal`)
- Colunas: snake_case mantido
- Medidas: PascalCase com prefixo da área (`Receita.MoM%`, `Vendedor.AtingimentoMeta`)
- Pages: nome curto em PT-BR
