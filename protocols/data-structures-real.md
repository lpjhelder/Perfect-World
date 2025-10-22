# Estruturas de Dados Reais - Perfect World

Estruturas de dados extraídas do repositório shadowvzs/pwTools com implementações reais em JavaScript.

## Estruturas de Pacotes

### Cabeçalho de Protocolo
```javascript
// Estrutura base para todos os protocolos
protocol: {
    port: 29400,           // Porta do servidor
    request: 0x1f43,       // Código de requisição
    response: "9f43"       // Código de resposta
}
```

### Estruturas de Personagem (Role)

#### Dados Básicos do Personagem
```javascript
base: [
    [ "version", "UByte" ],
    [ "id", "UInt32" ],
    [ "name", "String" ],
    [ "race", "UInt32" ],
    [ "cls", "UInt32" ],           // Classe do personagem
    [ "gender", "UByte" ],
    [ "custom_data", "Octets" ],
    [ "config_data", "Octets" ],
    [ "custom_stamp", "UInt32" ],
    [ "status", "UByte" ],
    [ "delete_time", "UInt32" ],
    [ "create_time", "UInt32" ],
    [ "lastlogin_time", "UInt32" ],
    [ "forbidden", ["Array", forbiddenScheme] ],
    [ "help_states", "Octets" ],
    [ "spouse", "UInt32" ],
    [ "user_id", "UInt32" ],
    [ "cross_data", "Octets" ],
    [ "reserved2", "UByte" ],
    [ "reserved3", "UByte" ],
    [ "reserved4", "UByte" ]
]
```

#### Status do Personagem
```javascript
status: [
    [ "version", "CUInt" ],
    [ "level", "UInt32" ],
    [ "culti", "UInt32" ],         // Cultivação
    [ "exp", "UInt32" ],
    [ "sp", "UInt32" ],            // Spirit Points
    [ "pp", "UInt32" ],            // Prestige Points
    [ "hp", "UInt32" ],
    [ "mp", "UInt32" ],
    [ "pos_x", "Float" ],
    [ "pos_y", "Float" ],
    [ "pos_z", "Float" ],
    [ "map", "UInt32" ],
    [ "pk_status", "UInt32" ],
    [ "pk_time", "UInt32" ],
    [ "hero_time", "UInt32" ],
    [ "reputation", "UInt32" ],
    [ "custom_status", "Octets" ],
    [ "filter_data", "Octets" ],
    [ "charactermode", "Octets" ],
    [ "instancekeylist", "Octets" ],
    [ "dbltime_expire", "UInt32" ],
    [ "dbltime_mode", "UInt32" ],
    [ "dbltime_begin", "UInt32" ],
    [ "dbltime_used", "UInt32" ],
    [ "dbltime_max", "UInt32" ],
    [ "time_used", "UInt32" ],
    [ "dbltime_data", "Octets" ],
    [ "storesize", "UInt16" ],
    [ "petcorral", "Octets" ],
    [ "property", "Octets" ],
    [ "var_data", "Octets" ],
    [ "skills", "Octets" ],
    [ "storehousepasswd", "Octets" ],
    [ "waypointlist", "Octets" ],
    [ "coolingtime", "Octets" ],
    [ "npc_relation", "Octets" ],
    [ "multi_exp_ctrl", "Octets" ],
    [ "storage_task", "Octets" ],
    [ "guild_contrib", "Octets" ],
    [ "force_data", "Octets" ],
    [ "online_award", "Octets" ],
    [ "profit_time_data", "Octets" ],
    [ "country_data", "Octets" ],
    [ "reserved4", "UInt32" ],
    [ "reserved5", "UInt32" ]
]
```

#### Inventário
```javascript
inventory: [
    [ "capacity", "UInt32" ],
    [ "timestamp", "UInt32" ],
    [ "gold", "UInt32" ],
    [ "items", ["Array", itemScheme, ['inventory', 'capacity']] ],
    [ "reserved1", "UInt32" ],
    [ "reserved2", "UInt32" ]
]
```

#### Equipamentos
```javascript
equipments: [
    [ "items", ["Array", itemScheme] ]
]
```

#### Armazém (Banker)
```javascript
banker: [
    [ "capacity", "UInt32" ],
    [ "gold", "UInt32" ],
    [ "items", ["Array", itemScheme ] ],
    [ "materials_capacity", "CUInt"],
    [ "fashion_capacity", "CUInt"],
    [ "materials", ["Array", itemScheme ] ],
    [ "fashions", ["Array", itemScheme ] ]
]
```

#### Tarefas (Tasks)
```javascript
tasks: [
    [ "reserved", "UInt32" ],
    [ "task_data", "Octets" ],
    [ "task_complete", "Octets" ],
    [ "task_finishtime", "Octets" ],
    [ "items", ["Array", itemScheme] ]
]
```

### Estrutura de Item
```javascript
const itemScheme = [
    [ "length", "CUInt" ],
    [ "id", "UInt32" ],
    [ "pos", "UInt32" ],
    [ "count", "UInt32" ],
    [ "max_count", "UInt32" ],
    [ "data", "Octets" ],
    [ "proctype", "UInt32" ],
    [ "expire_date", "UInt32" ],
    [ "guid1", "UInt32" ],
    [ "guid2", "UInt32" ],
    [ "mask", "UInt32" ]
];
```

### Estrutura de Banimento
```javascript
const forbiddenScheme = [
    [ "length", "CUInt" ],
    [ "type", "UByte" ],
    [ "time", "UInt32" ],
    [ "create_time", "UInt32" ],
    [ "reason", "String" ]
];
```

## Estruturas de Guild

### Lista de Guilds
```javascript
const guildList = [
    [ "length", "UByte" ],
    [ "unknown1", "UInt32" ],
    [ "unknown2", "UByte" ],
    [ "unknown3", "UByte" ],
    [ "id", "UInt32" ],
    [ "name", "String" ],
    [ "level", "UByte" ],
    [ "master_id", "UInt32" ],
    [ "master_role", "UByte" ],
    [ "members", ["Array", guildListMembers] ],
    [ "slogan", "String" ],
    [ "unknown4", "UByte" ]
];
```

### Membros da Guild
```javascript
const guildListMembers = [
    [ "length", "CUInt" ],
    [ "role_id", "UInt32" ],
    [ "cls", "UByte" ]           // Classe do membro
];
```

### Informações Detalhadas da Guild
```javascript
guildInfoScheme: {
    protocol: {
        port: 29400,
        request: 0x1200,
        response: "9200"
    },
    misc: [
        [ "ret_code", "UInt32" ]
    ],
    info: [
        [ "id", "UInt32" ],
        [ "name", "String" ],
        [ "level", "UByte" ],
        [ "master_id", "UInt32" ],
        [ "slogan", "String" ]
    ]
}
```

### Membros com Detalhes
```javascript
const guildInfoMembers = [
    [ "length", "CUInt" ],
    [ "role_id", "UInt32" ],
    [ "level", "UByte" ],
    [ "rank", "UByte" ],
    [ "login_day", "UByte" ],
    [ "unknown1", "UByte" ],
    [ "unknown2", "UByte" ],
    [ "unknown3", "UByte" ],
    [ "name", "String" ],
    [ "title", "String" ]
];
```

## Estruturas de Usuário

### Lista de Personagens do Usuário
```javascript
const userRoleList = [
    [ "count", "CUInt" ],
    [ "id", "UInt32" ],
    [ "name", "String" ]
];

const userRoleListScheme = {
    protocol: {
        port: 29400,
        request: 0x0d49,
        response: "8d49"
    },
    misc: [
        [ "ret_code", "UInt32" ]
    ],
    base: [
        [ "roles", [ "Array", userRoleList ] ]
    ]
};
```

### Informações do Usuário
```javascript
userInfoScheme: {
    protocol: {
        port: 29400,
        request: 0x0bba,
        response: "8bba"
    },
    misc: [
        [ "ret_code", "UInt32" ]
    ],
    info: [
        [ "role_id", "UInt32" ],
        [ "logicuid", "UInt32" ],
        [ "cash", "UInt32" ],           // Cash/Gold do jogo
        [ "money", "UInt32" ],
        [ "cash_add", "UInt32" ]        // Cash adicionado
    ]
}
```

## Estruturas de Território

### Informações de Território
```javascript
const territoryInfo = [
    [ "length", "CUInt" ],
    [ "id", "UInt16" ],
    [ "level", "UInt16" ],
    [ "owner", "UInt32" ],
    [ "occupy_time", "UInt32" ],
    [ "challenger", "UInt32" ],
    [ "deposit", "UInt32" ],
    [ "cutoff_time", "UInt32" ],
    [ "battle_time", "UInt32" ],
    [ "bonus_time", "UInt32" ],
    [ "color", "UInt32" ],
    [ "status", "UInt32" ],
    [ "timeout", "UInt32" ],
    [ "max_bonus", "UInt32" ],
    [ "unknown1", "UInt32" ],
    [ "unknown2", "UInt32" ]
];
```

## Estruturas de Email

### Email do Sistema
```javascript
const sysMailScheme = {
    protocol: {
        port: 29100,
        request: 0x1076,
        response: "8077"
    },
    sys: [
        [ "tid", "UInt32" ],
        [ "sender_id", "UInt32" ],
        [ "sys_type", "UByte" ],
        [ "target_id", "UInt32" ],
        [ "title", "String" ],
        [ "message", "String" ],
        [ "item_id", "UInt32" ],
        [ "pos", "UInt32" ],
        [ "count", "UInt32" ],
        [ "max_count", "UInt32" ],
        [ "octet", "Octets" ],
        [ "proctype", "UInt32" ],
        [ "expire", "UInt32" ],
        [ "guid1", "UInt32" ],
        [ "guid2", "UInt32" ],
        [ "mask", "UInt32" ],
        [ "gold", "UInt32" ]
    ]
};
```

## Estruturas de GM (Game Master)

### Lista de Jogadores Online
```javascript
const role_info = [
    [ "count", "CUInt" ],
    [ "user_id", "UInt32" ],
    [ "role_id", "UInt32" ],
    [ "link_id", "UInt32" ],
    [ "local_sid", "UInt32" ],
    [ "gs_id", "UInt32" ],
    [ "status", "UByte" ],
    [ "name", "String" ]
];

const onlineListScheme = {
    protocol: {
        port: 29100,
        request: 0x1076,
        response: "8161"
    },
    base: [
        [ "localsid", "UInt32" ],
        [ "gm_role_id", "UInt32" ],
        [ "unknown4", "UInt32" ],
        [ "online_list", ["Array", role_info] ]
    ]
};
```

## Tipos de Dados

### Tipos Básicos
- **UByte**: Unsigned 8-bit integer (0-255)
- **UInt16**: Unsigned 16-bit integer (0-65535)
- **UInt32**: Unsigned 32-bit integer (0-4294967295)
- **Float**: 32-bit floating point
- **String**: UTF-16LE encoded string with length prefix
- **Octets**: Variable length binary data with length prefix
- **CUInt**: Compressed unsigned integer (1, 2, or 4 bytes)
- **Array**: Array of structures with count prefix

---

*Estruturas extraídas do repositório shadowvzs/pwTools - implementações reais de Perfect World*