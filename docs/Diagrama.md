# Arquitetura e Banco de Dados

## Fluxo da Aplicação (Tauri + SQLite)
```mermaid
flowchart LR
    UI[Frontend: React + shadcn/ui] -->|Zustand State| IPC[Tauri Bridge]
    IPC -->|SQL Queries| DB[(SQLite Local: estoque.db)]
```

## Modelagem Entidade-Relacionamento (ERD)
```mermaid
erDiagram
    CATEGORIES ||--o{ ITEMS : classifica
    ITEMS ||--o{ MOVEMENTS : possui

    CATEGORIES {
        int id PK
        string name
    }

    ITEMS {
        int id PK
        string sku
        string name
        int category_id FK
        float current_stock
        float min_stock
        string unit
    }

    MOVEMENTS {
        int id PK
        int item_id FK
        string type "IN | OUT"
        float quantity
        string reason "Serventia / Origem"
        datetime created_at
    }
```
