# Estruturas de Banco de Dados Perfect World

Análise e documentação das estruturas de banco de dados do Perfect World baseada em código-fonte real de emuladores e servidores.

## Status do Projeto

Este diretório está sendo populado com dados reais extraídos de:
- Código-fonte de emuladores funcionais
- Análise de dumps de banco de dados
- Documentação técnica verificada
- Engenharia reversa de componentes de servidor

## Fontes de Dados

### Repositórios Analisados
- **hrace009/PW-Panel** - Laravel framework com estruturas reais de banco de dados Perfect World
- **hrace009/PW172v11x64** - Código-fonte completo do servidor Perfect World v1.7.2
- shadowvzs/pwTools - Estruturas de dados JavaScript reais
- lpcvoid/pw-emulator - Esquemas de banco Pascal

### Tabelas Identificadas do PW-Panel

#### Sistema de Usuários (Tabela `users`)
```sql
-- Tabela principal de usuários baseada em hrace009/PW-Panel
users:
- ID (primary key)
- name 
- email
- phonenumber
- passwd / passwd2 
- qq
- truename
- answer
- creatime
- money (decimal 10,0)
- bonuses (decimal 10,0)
```

#### Sistema de Loja e Economia
```sql
-- Tabelas de loja virtual (pwp_shops)
pwp_shops:
- id, name, image, icon, description
- poin (decimal 10,0), price, discount
- item_id, octet, mask, count, max_count
- protection_type, expire_date, times_bought
- custom_quantity, shareable

-- Logs de compras (pwp_shop_logs)  
pwp_shop_logs:
- id, userid, item_name, item_id
- price, poin (decimal 10,0)
- timestamps
```

#### Sistema de Pagamentos
```sql
-- PayPal (pwp_paypals)
pwp_paypals:
- id, user_id, transaction_id
- amount, money (decimal 10,0)
- timestamps

-- Transferências bancárias (pwp_bank_log)
pwp_bank_log:
- id, fullname, banknum, gameID, loginid
- email, phone, type, bankname
- amount (decimal 10,0), status, reason

-- iPaymu (pwp_ipaymu)
pwp_ipaymu:
- id, trx_id, user_id, amount
- money (decimal 10,0), status, status_code
- sid, reference_id
```

#### Sistema de Personagens e Jogadores
```sql
-- Dados de personagens (pwp_players)
pwp_players:
- id, name, cls, gender, spouse
- level, level2, hp, mp
- pariah_time, reputation, time_used
- pk_count, dead_flag, force_id
- title_id, faction_id, faction_name
- faction_role, faction_contrib, faction_feat
- equipment (text)

-- Facções/Guilds (pwp_factions)
pwp_factions:
- id, name, level, master, master_name
- members, reputation, time_used, pk_count
- announce (text), sys_info (text)
- last_op_time, territories, contribution
```

#### Sistema de Territórios
```sql
-- Territórios (pwp_territories)
pwp_territories:
- id, level, owner, owner_name, occupy_time
- challenger, challenger_name, deposit
- cutoff_time, battle_time, bonus_time
- color, status, timeout, max_bonus
- challenge_time, challenger_details (text)
```

#### Sistema de Serviços e Votação
```sql
-- Serviços (pwp_services)
pwp_services:
- key, icon, currency_type, price
- enabled, timestamps

-- Sistema de votação (pwp_votes)
pwp_votes:
- id, name, link, hour_limit
- reward_amount, type

-- Logs de votação (pwp_votelogs)
pwp_votelogs:
- user_id, ip_address, reward
- site_id, timestamps
```

#### Sistema de Vouchers e Transferências
```sql
-- Vouchers (pwp_vouchers)
pwp_vouchers:
- id, code, amount, times_redeemed

-- Transferências entre zonas (pwp_transfer)
pwp_transfer:
- user_id, zone_id, cash, timestamps
```

### Estruturas do Servidor (PW172v11x64)

#### Configurações de Classes
```lua
-- Definições de classes do jogo
USER_CLASS_SWORDSMAN = 0    -- Guerreiro
USER_CLASS_MAGE = 1         -- Mago  
USER_CLASS_NEC = 2          -- Necromante
USER_CLASS_HAG = 3          -- Druida
USER_CLASS_ORGE = 4         -- Lobisomem
USER_CLASS_ASN = 5          -- Assassino
USER_CLASS_ARCHER = 6       -- Arqueiro
USER_CLASS_ANGEL = 7        -- Sacerdote
USER_CLASS_BLADE = 8        -- Lâmina
USER_CLASS_GENIE = 9        -- Gênio
USER_CLASS_SHADOW = 10      -- Sombra
USER_CLASS_FAIRY = 11       -- Fada
USER_CLASS_SHOOTER = 12     -- Atirador
USER_CLASS_PALADIN = 13     -- Paladino
```

#### APIs de Servidor
```lua
-- Funções de manipulação de personagens
game__GetRoleVar(type, roleid)
game__PlayerAddGold(roleid, count)
game__PlayerAddVip(roleid, count)
game__PlayerLvlUp(roleid, max_level, count)
game__PlayerTeleport(roleid, tag, x, y, z)
game__PlayerLearnSkill(roleid, skill_id, skill_level)

-- Funções de inventário
game__InvPlayerGiveItem(roleid, inv, id, count, time, proctype)
game__InvPlayerSpendItem(roleid, inv, id, count)
game__InvGetCountPlayerItem(roleid, inv, id)

-- Funções de mundo e objetos
game__GetWorldVar(var_id, type, pos)
game__SetWorldVar(var_id, type, pos, value)
game__GetObjectVar(type, id, tid)
```

## Estrutura Planejada

- `schemas/` - Esquemas de banco de dados extraídos
- `migrations/` - Scripts de migração e setup
- `stored-procedures/` - Procedures e funções do banco
- `analysis/` - Análise de relacionamentos e otimizações
---

*Estruturas de banco de dados baseadas em análise de código-fonte real e documentação técnica verificada*