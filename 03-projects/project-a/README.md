[Home](../../README.md)

# Dashboard | Project A

**Business owner:** Name

## Project requirements

### ℹ️ Background

A description of the project: what it is and why it exists.
Questions answered: What does the dashboard help people find out?
Audience: Who uses it?

### Logic to be aware of

#### Subheading

Description of a piece of logic that someone maintaining this dashboard needs to understand.

#### Another subheading

Description.

### Hard-coding

Places in the notebook or in Tableau where logic is hard-coded.

| Location | Hard-coded logic |
|:---------|:-----------------|
| Notebook name, cell or section | Example: a list of excluded sites |
| Tableau workbook, sheet or calculated field | Example: a fixed target value |

### Secrets used

- **`secret_name`:** What it is used for
- **`another_secret_name`:** What it is used for

### Future scope

Possible future updates...

## 💾 Where does the data come from

```mermaid
flowchart LR
    subgraph DB["Databricks"]
        A[(table_name1)] --> N[Notebook or job name]
        B[(table_name2)] --> N
        N --> O[(output_table_name)]
    end
    O --> T[Tableau data source]
    T --> D[Dashboard name]
```

### Update schedule

| Databricks job | Schedule | Notes |
|:---------------|:---------|:------|
| Job name | For example, daily at 06:00 | Or "Run manually" if there is no job |

### Pipeline inputs

- **`table_name1`:** Optional description
- **`table_name2`:** Optional description

### Pipeline outputs

| Table | Grain (one row per...) |
|:------|:-----------------------|
- **`table_name`:** (Include grain? Or other info?)

### Tableau data source

Published TDS "TDS name" that is updated by a task at the end of the Databricks job.
A hypothetical example. Replace the tables and join keys with the real ones.

```mermaid
flowchart LR
    subgraph DS["Tableau data source: name"]
        F[(table_name)] -->|"Left join on key_1"| D1[(dimension_table_1)]
        F -->|"Inner join on key_2"| D2[(dimension_table_2)]
    end
    DS --> W[Dashboard name]
```

## Key links

* Repo: ...
* Dashboard: ...
