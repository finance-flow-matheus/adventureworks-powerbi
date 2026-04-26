# adventureworks-powerbi

Modelo semântico e relatórios Power BI sobre o catálogo Gold do
Databricks (`adventureworks.gold.*`). Versionado em formato PBIP/PBIR
(Power BI Project / Project-as-Folder).

## Stack

- **Power BI Desktop** (Windows) com PBIP habilitado
- **Conexão**: DirectQuery → Databricks SQL Warehouse via Partner Connect
- **Formato salvo**: PBIP (pasta versionável com `.tmdl` para modelo
  e `.json` para relatório)

## Estrutura do repo

```
.
├── docs/                  # decisões de modelagem, scoreboard de KPIs
├── pbip/                  # arquivos PBIP gerados pelo Power BI Desktop
│   ├── adventureworks.pbip
│   ├── adventureworks.SemanticModel/
│   │   └── definition/    # TMDL: tables, measures, relationships
│   └── adventureworks.Report/
│       └── definition/    # JSON: pages, visuals, bookmarks
└── scripts/               # auxiliares (geração de TMDL, lint)
```

## Pré-requisitos

1. **Power BI Desktop** atualizado (mínimo: build de 2024 com PBIP estável).
2. Habilitar **PBIP**:
   - File → Options & Settings → Options → Preview features
   - Marcar **Power BI Project (.pbip) save format**
   - Reiniciar o Desktop
3. **Driver ODBC do Databricks** instalado para DirectQuery
   ([Simba Spark/Databricks ODBC](https://www.databricks.com/spark/odbc-drivers-download)).
4. PAT do Databricks com permissão de query no warehouse.

## Workflow básico

1. Crie ou abra o relatório no Power BI Desktop.
2. **Salve como PBIP** dentro de `pbip/`. O Desktop gera o conjunto
   de pastas `.SemanticModel/` e `.Report/` com TMDL + JSON.
3. Commit & push.

## Integração com adventureworks-databricks

As views consumidas estão em `adventureworks.gold.*`. Quando uma view
mudar (nova coluna, nova métrica), atualizar:
1. O modelo semântico (TMDL) para refletir os novos campos.
2. As medidas DAX que dependerem.
3. Os visuais que apresentem os novos campos.

Mantenha sincronia checando o `catalog/snapshot.json` do repo
`adventureworks-databricks`.

## Limitação importante (macOS)

Power BI Desktop **não roda em macOS nativamente**. Para editar:
- VM Windows (Parallels, VMware, UTM com Windows ARM)
- Boot Camp (apenas Macs Intel)
- PC Windows separado
- Power BI Service (web) — limitado, **não exporta PBIP**

Se editar fora do Mac, dá `git pull` antes e `git push` depois.
