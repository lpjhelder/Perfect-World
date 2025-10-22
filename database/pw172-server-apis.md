# Estruturas de Servidor Perfect World

Documentação das APIs e estruturas de servidores Perfect World baseada em código-fonte real:

**Fontes Verificadas:**
- **PW172v11x64** (v1.7.2) - https://github.com/hrace009/PW172v11x64
- **PW Server 1.7.6** - Comunidade ativa romanvip.ru (versão mais recente)
- **Multi-servidor 1.1.3-1.5.5** - Ambiente 15-em-1 (romanvip.ru)

## Arquitetura do Servidor

### Daemons do Sistema
```bash
# Estrutura de daemons do servidor
gauthd      # Servidor de autenticação
gamed       # Servidor principal do jogo  
gdeliveryd  # Servidor de delivery/mensagens
gfactiond   # Servidor de facções/guilds
gamedbd     # Servidor de banco de dados
gacd        # Anti-cheat daemon
uniquenamed # Servidor de nomes únicos
```

### Configuração de Inicialização
```bash
# Script de inicialização (start.sh)
cd /gauthd; ./gauthd gamesys.conf > /logs/gauthd.log &
cd /uniquenamed; ./uniquenamed gamesys.conf > /logs/uniquenamed.log &
cd /gamedbd; ./gamedbd gamesys.conf > /logs/gamedbd.log &
cd /gacd; ./gacd gamesys.conf > /logs/gacd.log &
cd /gfactiond; ./gfactiond gamesys.conf > /logs/gfactiond.log &
cd /gdeliveryd; ./gdeliveryd gamesys.conf > /logs/gdeliveryd.log &
cd /gamed; ./gamed gamesys.conf > /logs/gamed.log &
```

## Sistema de Classes

#### Configurações de Classes
```lua
-- Constantes de classes de personagem baseadas no código real
USER_CLASS_SWORDSMAN = 0    -- Blademaster/Warrior (вар)
USER_CLASS_MAGE = 1         -- Wizard/Mage (маг)
USER_CLASS_NEC = 2          -- Venomancer/Necromancer (шаман)
USER_CLASS_HAG = 3          -- Barbarian/Druid (друид)
USER_CLASS_ORGE = 4         -- Werebeast/Psychic (оборотень)
USER_CLASS_ASN = 5          -- Assassin (син)
USER_CLASS_ARCHER = 6       -- Archer (лучник)
USER_CLASS_ANGEL = 7        -- Cleric/Priest (жрец)
USER_CLASS_BLADE = 8        -- Seeker/Blade (страж)
USER_CLASS_GENIE = 9        -- Mystic (мистик)
USER_CLASS_SHADOW = 10      -- Shadow/Reaper (призрак)
USER_CLASS_FAIRY = 11       -- Stormbringer/Fairy (жнец)
USER_CLASS_SHOOTER = 12     -- Gunslinger/Shooter (стрелок)
USER_CLASS_PALADIN = 13     -- Paladin (паладин)
USER_CLASS_COUNT = 14       -- Total de classes
```

## APIs de Manipulação de Dados

### Funções de Personagem
```lua
-- Obter informações do personagem
game__GetRoleVar(type, roleid)
-- Tipos disponíveis:
-- PIMP_CLS = 0           -- Classe do personagem
-- PIMP_SEC_LEVEL = 1     -- Nível secundário  
-- PIMP_LEVEL = 2         -- Nível principal
-- PIMP_SP = 3            -- Pontos de skill
-- PIMP_MONEY = 4         -- Dinheiro
-- PIMP_USERID = 5        -- ID do usuário
-- PIMP_REPUTATION = 6    -- Reputação

-- Adicionar gold/dinheiro
game__PlayerAddGold(roleid, count)
game__PlayerGiveGold(roleid, money)
game__PlayerSpendGold(roleid, money)

-- Adicionar VIP
game__PlayerAddVip(roleid, count)

-- Sistema de level up
game__PlayerLvlUp(roleid, max_level, count)
game__PetLvlUp(roleid, max_level, count)
game__ElfLvlUp(roleid, max_level, count, exp, sp)

-- Teleporte
game__PlayerTeleport(roleid, tag, x, y, z)

-- Verificar coordenadas
game__PlayerCheckCoord(roleid, tag, radius, x, y, z)

-- Aprender skills
game__PlayerLearnSkill(roleid, skill_id, skill_level)
game__LearnSkill(roleid, skill_id, skill_level)
game__RemoveSkill(roleid, skill_id)

-- Títulos
game__PlayerObtainTitle(roleid, title, time)
game__PlayerDeleteTitle(roleid, title)

-- Controle de HWID
game__SetPlayerHwid(roleid, hwid)
game__GetPlayerHwid(roleid)

-- Desconectar jogador
game__PlayerDisconnect(roleid)
```

### Sistema de Inventário
```lua
-- Dar itens
game__InvPlayerGiveItem(roleid, inv, id, count, time, proctype)

-- Gastar itens
game__InvPlayerSpendItem(roleid, inv, id, count)

-- Contar itens
game__InvGetCountPlayerItem(roleid, inv, id)

-- Obter posições de itens
game__GetInvPosItemTable(roleid, inv, table)

-- Atualizar proctype de itens
game__PlayerUpdateItemsProctype(roleid, inv, id, proctype, type)
-- Tipos de operação:
-- ITEM_CHANGE_PROCTYPE = 0
-- ITEM_ADD_PROCTYPE = 1
-- ITEM_CHANGE_PROCTYPE_ALL = 2
-- ITEM_ADD_PROCTYPE_ALL = 3

-- Destruir itens por proctype
game__DestroyProctypeItems(roleid, inv, proctype)
game__TestItemProctype(roleid, pos, proctype)
game__AddItemProctype(roleid, pos, proctype)

-- Refresh do inventário
game__InsRefresh(roleid)
```

### Sistema de Storage/Armazenamento
```lua
-- Manipular storage do jogador
game__GetStorage(roleid, pos)
game__SetStorage(roleid, pos, value)

-- Storage LUA
game__LoadLuaStorage(type, key)
game__SaveLuaStorage(type, key, data, size)
```

### Sistema de Chat e Comunicação
```lua
-- Enviar mensagens
game__ChatMsg(type, roleid, channel, utf8_msg, shift_pos)

-- Tipos de chat:
-- CHAT_SINGLE = 0      -- Chat individual
-- CHAT_INSTANCE = 1    -- Chat de instância
-- CHAT_WORLD = 2       -- Chat mundial
-- CHAT_MAX = 3         -- Máximo

-- Canais de chat:
-- GN_CHAT_CHANNEL_LOCAL = 0        -- Local (branco)
-- GN_CHAT_CHANNEL_FARCRY = 1       -- Mundo
-- GN_CHAT_CHANNEL_TEAM = 2         -- Party
-- GN_CHAT_CHANNEL_GUILD = 3        -- Guild
-- GN_CHAT_CHANNEL_TRADE = 4        -- Trade
-- GN_CHAT_CHANNEL_GLOBAL = 15      -- Interserver
-- GN_CHAT_CHANNEL_ALLIANCE = 16    -- Aliança
-- GN_CHAT_CHANNEL_CENTER = 17      -- Centro da tela

-- Enviar dados/broadcast
game__Send(roleid)
game__SendBroadCast(roleid)
```

### Sistema de Mundo e Objetos
```lua
-- Variáveis de mundo
game__GetWorldVar(var_id, type, pos)
game__SetWorldVar(var_id, type, pos, value)

-- Tipos de variáveis de mundo:
-- WORLD_LOCAL = 0      -- Local ao mundo
-- WORLD_DB = 1         -- Salva no banco por dungeon
-- WORLD_GLOBAL = 2     -- Global para todas as locações

-- Informações de mundo
game__GetWorldTag()
game__GetWorldIndex()

-- Objetos e NPCs
game__GetObjectVar(type, id, tid)
-- Tipos:
-- NPC_TID_BY_ID = 0
-- NPC_ID_BY_TID = 1
-- NPC_COORDS_BY_TID = 2
-- MINE_GET_TID_BY_ID = 3

-- Criar objetos
game__CreateObj(type, roleid, id, time, count)

-- Nomes
game__GetName(type, id)
-- Tipos:
-- NAME_ROLE = 0        -- Nome do personagem
-- NAME_ITEM = 1        -- Nome do item
```

### Sistema de Triggers e Eventos
```lua
-- Controle de triggers
game__ActivateTriggerId(trigger)
game__DeactivateTriggerId(trigger)

-- Pool de eventos
game__AddEventPool(id, type, delay)
game__CleanEventPool()
```

### Sistema de PQ (Public Quest)
```lua
-- Manipular contribuição em PQ
game__GetPQContrib(task_id, role_id)
game__SetPQContrib(task_id, role_id, value)

-- Funções customizadas de PQ
function game__PlayerAddCountrib(quest, roleid, value)
    local countrib = game__GetPQContrib(quest, roleid)
    countrib = countrib + value
    game__SetPQContrib(quest, roleid, countrib)
end

function game__PlayerSpendCountrib(quest, roleid, value)
    local countrib = game__GetPQContrib(quest, roleid)
    countrib = countrib - value
    game__SetPQContrib(quest, roleid, countrib)
end
```

### Sistema de Cooldowns
```lua
-- Controle de cooldowns
game__Cooldown(type, roleid, idx, time)
game__MassiveCooldown(type, roleid, table)
```

### Sistema de Patching e Memória
```lua
-- Patch de memória
game__Patch(address, type, value)

-- Tipos de dados:
-- TYPE_CHAR = 0
-- TYPE_SHORT = 1
-- TYPE_INT = 2
-- TYPE_INT64 = 3
-- TYPE_FLOAT = 4
-- TYPE_DOUBLE = 5

-- Obter dados da memória
game__Get(address, type, offset)

-- Manipulação de pacotes
game__Packet(cmd, type, value)

-- Salvar/carregar arquivos
game__SaveFile(src, size, name)
game__LoadFile(src, size, name)
```

## Estruturas de Configuração

### Configurações de Mapas
```lua
-- Verificação MD5 de mapas (global_api.lua)
local maps = {}

-- Exemplo de mapa a01
files["Maps\\a01\\a01.ecbsd"] = "EB7E39C5CCC63C89BDF70D059640E108"
files["Maps\\a01\\a01_1.t2bk"] = "B80267CE39C0017B446350B14784919B"
files["Maps\\a01\\region.clt"] = "634218977D1D14A4ACAA43C8F6328F06"
files["Maps\\a01\\bsdata\\1.dat"] = "B856CB5F4BD82CED21BC660C94E23E10"
files["Maps\\a01\\a01.ecwld"] = "4ECAC6D76BFD9949360374A92129490C"
files["Maps\\a01\\a01.trn2"] = "AAD10EAC61998810D5E0A4562D51F182"
```

### Sistema de Skills
```lua
-- Constantes de skills
SKILL_GETOBJECTCLASS = 1
SKILL_ISVAILD = 2
SKILL_GETBASE = 4
SKILL_GETPARAMS = 8
SKILL_GETREQUIRE = 16
SKILL_GETJUDICABLE = 32
SKILL_GETJUDICABLE_PALSY = 64
SKILL_GETJUDICABLE_SLEEP = 128
SKILL_GETJUDICABLE_SEAL = 256
SKILL_GETJUDICABLE_ROOT = 512
SKILL_GETJUDICABLE_SLOW = 1024
SKILL_GETJUDICABLE_STUN = 2048
SKILL_GETNEEDWEAPON = 4096
SKILL_GETCANATTACK = 8192
SKILL_GETATTACKSPEED = 524288
```

### Sistema de Guild/Facção
```lua
-- Configuração de ranks de guild
function LUA_GUILD_ROLE_RANK()
    local pushd = GUILD_ROLE_RANK
    pushd = IntTable(pushd, 0)   -- Reservado
    pushd = IntTable(pushd, 0)   -- Reservado
    pushd = IntTable(pushd, 1)   -- Mestres (deve ser 1)
    pushd = IntTable(pushd, 1)   -- Marechais
    pushd = IntTable(pushd, 4)   -- Majores
    pushd = IntTable(pushd, 12)  -- Capitães
    pushd = IntTable(pushd, 100) -- Membros
end
```

## Constantes de Sistema

### Controle de Debug
```lua
CTRL_GM = 100        -- Controle GM
CTRL_DEBUG = 101     -- Modo debug
CTRL_TARGET = 102    -- Controle de target
```

### Configurações de Limite
```c++
// config.h
#define GL_MAX_MATTER_COUNT 164000    // Máximo de matérias
#define GL_MAX_NPC_COUNT 164000       // Máximo de NPCs
#define GL_MAX_PLAYER_COUNT 8192      // Máximo de jogadores
#define MAX_PLAYER_IN_WORLD (4096*4)  // Jogadores por mundo
#define MAX_GS_NUM 1024               // Número máximo de game servers

#define ITEM_LIST_BASE_SIZE 32        // Tamanho base do inventário
#define ITEM_LIST_MAX_SIZE 128        // Tamanho máximo do inventário
#define TASKITEM_LIST_SIZE 128        // Tamanho da lista de task items
#define TRASHBOX_BASE_SIZE 16         // Tamanho base do baú
#define TRASHBOX_BASE_SIZE4 120       // Tamanho base do baú fashion
#define TRASHBOX_MAX_SIZE 200         // Tamanho máximo do baú
#define GRID_SIGHT_RANGE 60.f         // Alcance de visão
```

## Funções Utilitárias LUA

### Manipulação de Tabelas
```lua
-- Patch de tabelas
function IntTable(pushd, value)
    game__Patch(pushd, TYPE_INT, value)
    return pushd + 4
end

function FloatTable(pushd, value)
    game__Patch(pushd, TYPE_FLOAT, value)
    return pushd + 4
end

function IntIntTable(pushd, value1, value2)
    game__Patch(pushd, TYPE_INT, value1)
    pushd = pushd + 4
    game__Patch(pushd, TYPE_INT, value2)
    return pushd + 4
end

function FloatFloatTable(pushd, value1, value2)
    game__Patch(pushd, TYPE_FLOAT, value1)
    pushd = pushd + 4
    game__Patch(pushd, TYPE_FLOAT, value2)
    return pushd + 4
end
```

### Funções Matemáticas
```lua
-- Obter tempo do dia
function get_time_dey()
    return int(os.time() / 86400)
end

-- Converter string para int
function strtoint(inputstr)
    if inputstr == nil then
        return 0
    end
    return tonumber(inputstr)
end

-- Conversão hexadecimal
function string.fromhex(str)
    return (str:gsub('..', function (cc)
        return string.char(tonumber(cc, 16))
    end))
end

function string.tohex(str)
    return (str:gsub('.', function (c)
        return string.format('%02X', string.byte(c))
    end))
end
```

## Ferramentas Modernas de Desenvolvimento

### Editores de Tasks Atualizados (2025)
- **sTASKedit by RAY35 v2.189.1**
  - Editor moderno de tasks.data
  - Versão mais recente da comunidade romanvip.ru
  - Suporte a múltiplas versões PW
  - Interface atualizada e melhorada

### Sistemas de Moderação Automática
- **Chat-PW-Inspector**
  - Sistema de auto-ban por chat
  - Filtragem automática de linguagem imprópria
  - Configurável por servidor
  - Integração com logs do servidor

### Editores de NPCs para Versões Recentes
- **AiPolocy + NpcGen v1.7.4-1.7.6**
  - Suporte às versões mais recentes do PW
  - Compatibilidade com PW Server 1.7.6
  - Interface modernizada
  - Funcionalidades expandidas

### Versões de Servidor Ativas (romanvip.ru)
- **PW Server 1.7.6** - Versão mais recente com:
  - G17 funcional
  - Arena operacional
  - Correções de bugs
  - Comunidade ativa de desenvolvimento

- **Multi-servidor 1.1.3-1.5.5**
  - 15 versões em uma única VM
  - VirtualBox/VMware ready
  - Ambiente de teste completo
  - Compatibilidade entre versões

---

*APIs e estruturas extraídas do código-fonte real do servidor Perfect World v1.7.2*