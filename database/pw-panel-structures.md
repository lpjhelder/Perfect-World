# Estruturas de Banco do PW-Panel

Documentação das estruturas de banco de dados reais extraídas do repositório **hrace009/PW-Panel**, um sistema Laravel completo para administração de servidores Perfect World.

*Fonte: https://github.com/hrace009/PW-Panel*

## Tabelas do Sistema

### Tabela `users` - Sistema de Usuários

```sql
-- Tabela principal de usuários do jogo
CREATE TABLE users (
    ID INT PRIMARY KEY,
    name VARCHAR(255),
    email VARCHAR(255),
    phonenumber VARCHAR(255),
    passwd VARCHAR(255),
    passwd2 VARCHAR(255),
    qq VARCHAR(255),
    truename VARCHAR(255),
    answer VARCHAR(255),
    creatime TIMESTAMP,
    money DECIMAL(10,0) DEFAULT 0,
    bonuses DECIMAL(10,0) DEFAULT 0,
    profile_photo_path VARCHAR(2048),
    two_factor_secret TEXT,
    two_factor_recovery_codes TEXT,
    remember_token VARCHAR(100),
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    -- Índices
    FULLTEXT INDEX fulltext_index (name, email, truename)
);
```

### Sistema de Loja Virtual

#### Tabela `pwp_shops` - Itens da Loja
```sql
CREATE TABLE pwp_shops (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255),
    image VARCHAR(255),
    icon VARCHAR(255),
    description TEXT,
    poin DECIMAL(10,0) DEFAULT 0,
    price INT,
    discount INT,
    item_id INT,
    octet TEXT,
    mask INT,
    count INT,
    max_count INT,
    protection_type INT,
    expire_date INT,
    times_bought INT,
    custom_quantity TINYINT,
    shareable TINYINT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

#### Tabela `pwp_shop_logs` - Logs de Compras
```sql
CREATE TABLE pwp_shop_logs (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    userid INT,
    item_name VARCHAR(255),
    item_id INT,
    price INT,
    poin DECIMAL(10,0) DEFAULT 0,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

### Sistema de Pagamentos

#### Tabela `pwp_paypals` - Transações PayPal
```sql
CREATE TABLE pwp_paypals (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    transaction_id VARCHAR(255),
    amount INT,
    money DECIMAL(10,0),
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

#### Tabela `pwp_bank_log` - Transferências Bancárias
```sql
CREATE TABLE pwp_bank_log (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    fullname VARCHAR(255),
    banknum VARCHAR(255),
    gameID INT,
    loginid VARCHAR(255),
    email VARCHAR(255),
    phone VARCHAR(255),
    type ENUM('none', 'inet', 'atm', 'cod') DEFAULT 'none',
    bankname ENUM('none', 'bankName1', 'bankName2', 'bankName3') DEFAULT 'none',
    amount DECIMAL(10,0),
    status ENUM('pending', 'accept', 'reject') DEFAULT 'pending',
    reason VARCHAR(255),
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

#### Tabela `pwp_ipaymu` - Gateway iPaymu
```sql
CREATE TABLE pwp_ipaymu (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    trx_id BIGINT,
    user_id INT,
    amount INT,
    money DECIMAL(10,0),
    status ENUM('pending', 'berhasil', 'expired') DEFAULT 'pending',
    status_code ENUM('0', '1', '2') DEFAULT '0',
    sid VARCHAR(255),
    reference_id VARCHAR(255),
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### Sistema de Personagens

#### Tabela `pwp_players` - Dados de Personagens
```sql
CREATE TABLE pwp_players (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255),
    cls INT,
    gender INT,
    spouse INT,
    level INT,
    level2 INT,
    hp INT,
    mp INT,
    pariah_time INT,
    reputation INT,
    time_used INT,
    pk_count INT,
    dead_flag INT,
    force_id INT,
    title_id INT,
    faction_id INT,
    faction_name VARCHAR(255),
    faction_role INT,
    faction_contrib INT,
    faction_feat INT,
    equipment TEXT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

#### Tabela `pwp_factions` - Sistema de Facções/Guilds
```sql
CREATE TABLE pwp_factions (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255),
    level INT,
    master INT,
    master_name VARCHAR(255),
    members INT,
    reputation INT,
    time_used INT,
    pk_count INT,
    announce TEXT,
    sys_info TEXT,
    last_op_time INT,
    territories INT,
    contribution INT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

### Sistema de Territórios

#### Tabela `pwp_territories` - Controle de Territórios
```sql
CREATE TABLE pwp_territories (
    id INT PRIMARY KEY AUTO_INCREMENT,
    level INT,
    owner INT,
    owner_name VARCHAR(255),
    occupy_time INT,
    challenger INT,
    challenger_name VARCHAR(255),
    deposit INT,
    cutoff_time INT,
    battle_time INT,
    bonus_time INT,
    color INT,
    status INT,
    timeout INT,
    max_bonus INT,
    challenge_time INT,
    challenger_details TEXT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

### Sistema de Serviços

#### Tabela `pwp_services` - Serviços do Servidor
```sql
CREATE TABLE pwp_services (
    key VARCHAR(255) PRIMARY KEY,
    icon VARCHAR(255),
    currency_type ENUM('virtual', 'gold') DEFAULT 'virtual',
    price INT,
    enabled TINYINT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

#### Tabela `pwp_services_logs` - Logs de Serviços
```sql
CREATE TABLE pwp_services_logs (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    userid INT,
    key VARCHAR(255),
    currency_type ENUM('virtual', 'gold') DEFAULT 'virtual',
    price INT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

### Sistema de Votação

#### Tabela `pwp_votes` - Sites de Votação
```sql
CREATE TABLE pwp_votes (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255),
    link VARCHAR(255),
    hour_limit INT,
    reward_amount INT,
    type ENUM('virtual', 'cubi'),
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

#### Tabela `pwp_votelogs` - Logs de Votação
```sql
CREATE TABLE pwp_votelogs (
    user_id INT,
    ip_address VARCHAR(45),
    reward INT,
    site_id INT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### Sistema de Vouchers

#### Tabela `pwp_vouchers` - Códigos de Voucher
```sql
CREATE TABLE pwp_vouchers (
    id INT PRIMARY KEY AUTO_INCREMENT,
    code VARCHAR(255),
    amount INT,
    times_redeemed INT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

#### Tabela `pwp_voucher_logs` - Logs de Uso de Vouchers
```sql
CREATE TABLE pwp_voucher_logs (
    voucher_id INT UNSIGNED,
    user_id INT,
    ip_address VARCHAR(45),
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    FOREIGN KEY (voucher_id) REFERENCES pwp_vouchers(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_voucher_id (voucher_id),
    INDEX idx_user_id (user_id)
);
```

### Sistema de Transferências

#### Tabela `pwp_transfer` - Transferências entre Zonas
```sql
CREATE TABLE pwp_transfer (
    user_id INT,
    zone_id INT,
    cash INT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### Sistema de Notícias

#### Tabela `pwp_news` - Sistema de Notícias
```sql
CREATE TABLE pwp_news (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255),
    slug VARCHAR(255) UNIQUE,
    og_image VARCHAR(255),
    description TEXT,
    keywords TEXT,
    content TEXT,
    category ENUM('update', 'maintenance', 'event', 'contest', 'download', 'guide', 'luckybox', 'other') DEFAULT 'other',
    author INT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

### Sistema de Arena

#### Tabela `pwp_arenalogs` - Logs de Arena
```sql
CREATE TABLE pwp_arenalogs (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    ip_address INET,
    reward INT,
    status INT DEFAULT 1,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### Sistema PaymentWall

#### Tabela `pwp_paymentwall_log` - Logs PaymentWall
```sql
CREATE TABLE pwp_paymentwall_log (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    userID INT,
    amount DECIMAL(10,0),
    refid VARCHAR(255),
    type INT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

## Características Técnicas

### Framework Laravel
- **Migrations**: Sistema completo de migrations para versionamento de banco
- **Relationships**: Uso extensivo de foreign keys e relacionamentos
- **Timestamps**: Controle automático de created_at/updated_at
- **Soft Deletes**: Implementado em tabelas críticas

### Padrões de Design
- **Prefixo pwp_**: Todas as tabelas customizadas usam prefixo pwp_
- **Decimal Economy**: Uso de DECIMAL(10,0) para valores monetários
- **Enum Types**: Status e tipos usando ENUM para consistência
- **IP Tracking**: Rastreamento de IP em logs de segurança

### Segurança
- **Two Factor Auth**: Suporte completo a 2FA
- **Foreign Keys**: Integridade referencial com CASCADE
- **Input Validation**: Validação em nível de aplicação e banco
- **Audit Trail**: Logs detalhados de todas as operações

---

*Estruturas extraídas e documentadas a partir do código-fonte real do PW-Panel*