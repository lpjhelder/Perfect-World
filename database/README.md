# 🗄️ Estruturas de Banco de Dados

Documentação das estruturas de dados do Perfect World.

## 📋 Principais Tabelas

### Core Tables
- **accounts** - Contas de usuário
- **characters** - Personagens dos jogadores
- **items** - Items no inventário
- **guilds** - Informações de clãs

### Game Data
- **maps** - Dados dos mapas
- **npcs** - NPCs e suas propriedades
- **monsters** - Monstros e stats
- **quests** - Sistema de missões

## 🔧 Schemas

### Characters Table
```sql
CREATE TABLE characters (
    id INT PRIMARY KEY,
    account_id INT,
    name VARCHAR(32),
    class_id INT,
    level INT,
    exp BIGINT,
    x FLOAT,
    y FLOAT,
    z FLOAT,
    -- ... mais campos
);
```

### Items Table
```sql
CREATE TABLE items (
    id BIGINT PRIMARY KEY,
    character_id INT,
    item_id INT,
    count INT,
    slot_index INT,
    properties BLOB
);
```

## 📊 Relacionamentos

```mermaid
erDiagram
    ACCOUNTS ||--o{ CHARACTERS : has
    CHARACTERS ||--o{ ITEMS : owns
    CHARACTERS }o--|| GUILDS : member_of
    CHARACTERS ||--o{ QUESTS : completes
```

## 🔍 Análise de Dados

### Ferramentas
- **MySQL Workbench** - Design visual
- **phpMyAdmin** - Interface web
- **DBeaver** - Cliente universal

### Scripts Úteis
- `/migrations/` - Scripts de migração
- `/backup/` - Scripts de backup
- `/analysis/` - Queries de análise

---

*Schemas baseados em análise da comunidade*