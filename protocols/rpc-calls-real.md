# Protocolos RPC Perfect World - Dados Reais

Documentação dos protocolos RPC (Remote Procedure Call) extraídos do repositório shadowvzs/pwTools com dados autênticos.

## GameDB - Database Server Protocols

### Role/Character Management
```
RPC_DBCREATEROLE = 3007        // Criar personagem
RPC_DBDELETEROLE               // Deletar personagem  
RPC_DBUNDODELETEROLE           // Desfazer deleção
RPC_GETROLE = 3005             // Obter dados do personagem
RPC_GETROLEINFO = 3051         // Obter informações do personagem
RPC_DELROLE = 3006             // Deletar role
RPC_PUTROLEBASE = 3012         // Salvar dados básicos
RPC_GETROLEBASE                // Obter dados básicos
RPC_PUTROLESTATUS              // Salvar status do personagem
RPC_GETROLESTATUS = 3015       // Obter status do personagem
RPC_GETROLEPOCKET = 3053       // Obter inventário
RPC_PUTROLEPOCKET = 3052       // Salvar inventário
RPC_PUTROLEEQUIPMENT           // Salvar equipamentos
RPC_GETROLEEQUIPMENT           // Obter equipamentos
RPC_PUTROLETASK                // Salvar tarefas
RPC_GETROLETASK                // Obter tarefas
RPC_PUTROLEDATA = 8002         // Salvar dados gerais
RPC_GETROLEDATA                // Obter dados gerais
```

### User Management
```
RPC_PUTUSER = 3001             // Salvar usuário
RPC_GETUSER                    // Obter usuário
RPC_DELUSER                    // Deletar usuário
RPC_GETUSERROLES = 3401        // Obter personagens do usuário
RPC_QUERYUSERID = 8001         // Consultar ID do usuário
RPC_FORBIDUSER = 8004          // Banir usuário
RPC_UID2LOGICUID = 3411        // Converter UID
RPC_ROLEID2UID                 // Converter Role ID para UID
```

### Trading System
```
RPC_TRADEINVENTORY = 3020      // Inventário de trade
RPC_TRADESAVE                  // Salvar trade
RPC_GETMONEYINVENTORY = 3022   // Obter dinheiro do inventário
RPC_PUTMONEYINVENTORY          // Salvar dinheiro do inventário
```

### Friends System
```
RPC_GETFRIENDLIST = 201        // Obter lista de amigos
RPC_PUTFRIENDLIST = 200        // Salvar lista de amigos
RPC_PUTMESSAGE = 215           // Enviar mensagem
RPC_GETMESSAGE                 // Obter mensagem
```

### Task System
```
RPC_GETTASKDATARPC = 115       // Obter dados de tarefa
RPC_PUTTASKDATARPC = 135       // Salvar dados de tarefa
```

### Faction/Guild System
```
RPC_ADDFACTION = 4600          // Adicionar facção
RPC_DELFACTION                 // Deletar facção
RPC_ADDMEMBER                  // Adicionar membro
RPC_DELMEMBER                  // Remover membro
RPC_UPDATEUSERFACTION          // Atualizar facção do usuário
RPC_UPDATEFACTION              // Atualizar facção
RPC_DBFACTIONUPGRADE = 4610    // Upgrade de facção
RPC_GETFACTIONINFO = 4606      // Obter informações da facção
RPC_GETUSERFACTION             // Obter facção do usuário
RPC_GETFACTIONDETAIL           // Obter detalhes da facção
RPC_DBVERIFYMASTER             // Verificar mestre
```

### Auction System
```
RPC_DBAUCTIONOPEN = 810        // Abrir leilão
RPC_DBAUCTIONBID               // Dar lance
RPC_DBAUCTIONGET = 813         // Obter leilão
RPC_DBAUCTIONCLOSE = 815       // Fechar leilão
RPC_DBAUCTIONLIST = 812        // Listar leilões
RPC_DBAUCTIONTIMEOUT = 814     // Timeout de leilão
```

### Mail System
```
RPC_DBGETMAILLIST = 4251       // Obter lista de emails
RPC_DBGETMAIL                  // Obter email
RPC_DBGETMAILATTACH            // Obter anexo do email
RPC_DBSETMAILATTR              // Definir atributos do email
RPC_DBSENDMAIL                 // Enviar email
RPC_DBDELETEMAIL               // Deletar email
```

### Cash/Payment System
```
RPC_CASHSERIAL = 8009          // Serial do cash
RPC_GETADDCASHSN = 514         // Obter número serial de adição de cash
RPC_DBSELLPOINT = 611          // Vender pontos
RPC_DBBUYPOINT = 615           // Comprar pontos
RPC_DBSYNCSELLINFO = 612       // Sincronizar informações de venda
RPC_DBSELLTIMEOUT              // Timeout de venda
RPC_DBSELLCANCEL               // Cancelar venda
RPC_DBTRANSPOINTDEAL = 618     // Negociação de pontos
```

### Battle System
```
RPC_DBBATTLECHALLENGE = 865    // Desafio de batalha
RPC_DBBATTLELOAD = 863         // Carregar batalha
RPC_DBBATTLESET                // Configurar batalha
RPC_DBBATTLEEND = 868          // Finalizar batalha
RPC_DBBATTLEMAIL = 871         // Email de batalha
RPC_DBBATTLEBONUS              // Bônus de batalha
```

### Storage/Warehouse
```
RPC_PUTROLESTOREHOUSE          // Salvar armazém
RPC_GETROLESTOREHOUSE          // Obter armazém
RPC_CLEARSTOREHOUSEPASSWD      // Limpar senha do armazém
```

## GDelivery - Game Server Protocols

### Authentication & Login
```
PROTOCOL_PLAYERLOGIN = 65      // Login do jogador
PROTOCOL_PLAYERLOGIN_RE = 66   // Resposta do login
PROTOCOL_PLAYERLOGOUT = 69     // Logout do jogador
PROTOCOL_PLAYERKICKOUT = 63    // Expulsar jogador
PROTOCOL_PLAYEROFFLINE = 67    // Jogador offline
```

### Character Management
```
PROTOCOL_ROLELIST = 82         // Lista de personagens
PROTOCOL_ROLELIST_RE = 83      // Resposta da lista
PROTOCOL_CREATEROLE = 84       // Criar personagem
PROTOCOL_CREATEROLE_RE = 85    // Resposta da criação
PROTOCOL_DELETEROLE = 86       // Deletar personagem
PROTOCOL_DELETEROLE_RE = 87    // Resposta da deleção
PROTOCOL_UNDODELETEROLE = 88   // Desfazer deleção
PROTOCOL_UNDODELETEROLE_RE = 89// Resposta do desfazer
```

### World & Game State
```
PROTOCOL_ENTERWORLD = 72       // Entrar no mundo
PROTOCOL_STATUSANNOUNCE = 6    // Anúncio de status
PROTOCOL_PLAYERSTATUSSYNC = 95 // Sincronização de status
PROTOCOL_ONLINEANNOUNCE = 4    // Anúncio online
PROTOCOL_ROLESTATUSANNOUNCE = 7// Anúncio de status do role
```

### Chat System
```
PROTOCOL_PUBLICCHAT = 79       // Chat público
PROTOCOL_PRIVATECHAT = 96      // Chat privado
PROTOCOL_CHATBROADCAST = 120   // Broadcast de chat
PROTOCOL_WORLDCHAT = 133       // Chat mundial
PROTOCOL_FACTIONCHAT = 4803    // Chat da facção
PROTOCOL_CHATMULTICAST = 81    // Multicast de chat
PROTOCOL_CHATSINGLECAST = 94   // Singlecast de chat
```

### Friends System
```
PROTOCOL_ADDFRIEND = 202       // Adicionar amigo
PROTOCOL_ADDFRIEND_RE = 203    // Resposta adicionar amigo
PROTOCOL_GETFRIENDS = 206      // Obter amigos
PROTOCOL_GETFRIENDS_RE = 207   // Resposta obter amigos
PROTOCOL_SETGROUPNAME = 208    // Definir nome do grupo
PROTOCOL_SETGROUPNAME_RE = 209 // Resposta definir nome
PROTOCOL_SETFRIENDGROUP = 210  // Definir grupo do amigo
PROTOCOL_SETFRIENDGROUP_RE = 211// Resposta definir grupo
PROTOCOL_DELFRIEND = 212       // Deletar amigo
PROTOCOL_DELFRIEND_RE          // Resposta deletar amigo
PROTOCOL_FRIENDSTATUS          // Status do amigo
PROTOCOL_GETSAVEDMSG = 217     // Obter mensagens salvas
PROTOCOL_GETSAVEDMSG_RE = 218  // Resposta mensagens salvas
```

### Trading System
```
PROTOCOL_TRADESTART = 4001     // Iniciar trade
PROTOCOL_TRADESTART_RE = 4002  // Resposta iniciar trade
PROTOCOL_TRADEADDGOODS = 4004  // Adicionar itens
PROTOCOL_TRADEADDGOODS_RE = 4005// Resposta adicionar itens
PROTOCOL_TRADEREMOVEGOODS = 4006// Remover itens
PROTOCOL_TRADEREMOVEGOODS_RE = 4007// Resposta remover itens
PROTOCOL_TRADEMOVEOBJ = 4008   // Mover objeto
PROTOCOL_TRADEMOVEOBJ_RE = 4009// Resposta mover objeto
PROTOCOL_TRADESUBMIT = 4010    // Submeter trade
PROTOCOL_TRADESUBMIT_RE = 4011 // Resposta submeter
PROTOCOL_TRADECONFIRM = 4012   // Confirmar trade
PROTOCOL_TRADECONFIRM_RE = 4013// Resposta confirmar
PROTOCOL_TRADEDISCARD = 4014   // Descartar trade
PROTOCOL_TRADEDISCARD_RE = 4015// Resposta descartar
PROTOCOL_TRADEEND              // Finalizar trade
```

### Mail System
```
PROTOCOL_ANNOUNCENEWMAIL = 4201// Anunciar novo email
PROTOCOL_GETMAILLIST = 4202    // Obter lista de emails
PROTOCOL_GETMAILLIST_RE = 4203 // Resposta lista de emails
PROTOCOL_GETMAIL = 4204        // Obter email
PROTOCOL_GETMAIL_RE = 4205     // Resposta obter email
PROTOCOL_GETMAILATTACHOBJ = 4206// Obter anexo
PROTOCOL_GETMAILATTACHOBJ_RE = 4207// Resposta anexo
PROTOCOL_DELETEMAIL = 4208     // Deletar email
PROTOCOL_DELETEMAIL_RE = 4209  // Resposta deletar
PROTOCOL_PRESERVEMAIL = 4210   // Preservar email
PROTOCOL_PRESERVEMAIL_RE = 4211// Resposta preservar
PROTOCOL_PLAYERSENDMAIL = 4212 // Enviar email
PROTOCOL_PLAYERSENDMAIL_RE = 4213// Resposta enviar
PROTOCOL_SYSSENDMAIL = 4214    // Enviar email do sistema
PROTOCOL_SYSSENDMAIL_RE = 4215 // Resposta email sistema
```

### Auction System
```
PROTOCOL_AUCTIONOPEN = 800     // Abrir leilão
PROTOCOL_AUCTIONOPEN_RE = 801  // Resposta abrir leilão
PROTOCOL_AUCTIONBID = 802      // Lance
PROTOCOL_AUCTIONBID_RE = 803   // Resposta lance
PROTOCOL_AUCTIONLIST = 804     // Lista de leilões
PROTOCOL_AUCTIONLIST_RE = 805  // Resposta lista
PROTOCOL_AUCTIONCLOSE = 806    // Fechar leilão
PROTOCOL_AUCTIONCLOSE_RE = 807 // Resposta fechar
PROTOCOL_AUCTIONGET = 808      // Obter leilão
PROTOCOL_AUCTIONGET_RE = 809   // Resposta obter
PROTOCOL_AUCTIONGETITEM = 820  // Obter item do leilão
PROTOCOL_AUCTIONGETITEM_RE = 821// Resposta obter item
PROTOCOL_SENDAUCTIONBID = 822  // Enviar lance
PROTOCOL_AUCTIONLISTUPDATE = 823// Atualizar lista
PROTOCOL_AUCTIONLISTUPDATE_RE = 824// Resposta atualizar
```

---

*Dados extraídos do repositório shadowvzs/pwTools - estruturas reais de protocolo Perfect World*