# Recursos da Comunidade Perfect World - RageZone

Informações técnicas e recursos identificados no fórum RageZone para desenvolvimento de servidores Perfect World.

## RageZone - Perfect World Section

### Seções Ativas
- **Perfect World Developments** - Desenvolvimentos e projetos ativos
- **Perfect World Releases** - Lançamentos de código e ferramentas
- **Perfect World Tutorials** - Tutoriais técnicos detalhados
- **Perfect World Help** - Suporte técnico da comunidade
- **Perfect World Showcase** - Demonstrações de projetos

### Tutoriais Técnicos Destacados

#### Setup e Configuração
- **Perfect World 1.5.1 Server Setup SIMPLIFIED (2024)** - Tutorial atualizado de configuração
- **Perfect World 1.4.1 in Docker with Ubuntu 22.04** - Containerização moderna
- **Installing WSL and Importing Linux Distributions** - Setup em ambiente Windows

#### Desenvolvimento de Servidor
- **Perfect World Client Structure** - Estrutura detalhada do cliente
- **How to edit skills full guide (SERVER SIDE)** - Edição de habilidades no servidor
- **GS.CONF limit = variables v144+** - Configurações do GameServer
- **Hex-Edit the GS to increase server EXP/Spirit** - Modificações via hex editing

#### Customização e Modding
- **Change Dungeon Timers** - Modificação de timers de dungeons
- **Same-sex marriage in perfect world properly done** - Customizações sociais
- **Remove Races (All Version)** - Modificação de raças disponíveis
- **Change '5' Points Per Level** - Modificação de pontos por nível

#### Ferramentas e Editores
- **Angelica User Interfaces Editor** - Editor de interface do usuário
- **Npcgen Editor by Luka** - Editor de NPCs
- **sTaskEdit** - Editor de tasks/missões
- **sTASKedit by RAY35 v2.189.1** - Editor moderno de tasks.data (romanvip.ru)
- **CPW Setup and Patching** - Sistema de patches
- **AiPolocy + NpcGen v1.7.4-1.7.6** - Editor de NPCs para versões recentes

#### Análise Técnica
- **Perfect World v70+ Create Monster Fix** - Correções de spawn de monstros
- **Fix all LOMA Maps to work with PW** - Compatibilidade de mapas
- **Instance names** - Documentação de instâncias
- **All Map IDs (1.1.6 to 1.6.0)** - IDs de mapas por versão

#### Configuração de Rede
- **Absolute basics in networking (TCP/IP) - Hosting 101** - Fundamentos de rede
- **Protecting Your Admin Pages** - Segurança de páginas administrativas
- **How to fix auth server** - Solução de problemas do servidor de autenticação

#### Versionamento
- **PWi Patch Versions** - Histórico de versões oficiais
- **Server version identification** - Identificação de versões
- **v155/v1.5.5 gs "fix"** - Correções específicas da versão 155

### Comunidade Russa - romanvip.ru

#### Estatísticas da Comunidade (Outubro 2025)
- **Tópicos**: 611 tópicos ativos
- **Mensagens**: 3.456 mensagens
- **Usuários**: 3.932 membros registrados
- **Seções Ativas**: Сборки серверов (24 tópicos), Программы (88 tópicos), Гайды (127 tópicos)

#### Recursos Ativos Verificados
- **sTASKedit by RAY35 update 2.189.1** - Editor de tasks.data atualizado
- **AiPolocy + NpcGen v1.7.4-1.7.6** - Ferramentas para versões recentes
- **Chat-PW-Inspector** - Sistema de auto-ban por moderação
- **PW Server 1.7.6** - Discussões ativas sobre versão mais recente
- **php Iweb** - Sistema web de administração

### Repositórios GitHub Relacionados

#### Ferramentas de Desenvolvimento
- **hrace009/PW-Panel** - Laravel framework completo para administração de servidores Perfect World
- **hrace009/PW172v11x64** - Código-fonte completo do servidor Perfect World v1.7.2
- **hrace009/pwAdmin** - Interface web baseada em JSP com PW-Java API
- **emudevs/sGSHOPedit** - Editor de loja virtual para Perfect World
- **emudevs/FixGeneratorRateEditor** - Editor de rates e fix generator  
- **JonMagon/PWLuaOOG** - Ferramenta para desenvolvimento de bots OOG
- **minch-dev/PerfectWorldPanGu** - Calculadora de recursos de crafting

#### Código-fonte e Emuladores
- **shadowvzs/pwTools** - Conjunto de ferramentas JavaScript para Perfect World
- **lpcvoid/pw-emulator** - Implementação Pascal de emulador Perfect World
- **PW Server 1.7.6** - Versão mais recente com G17 e Arena funcional (romanvip.ru)
- **Multi-servidor PW 1.1.3-1.5.5** - 15 versões em uma VM (romanvip.ru)

### Estruturas Técnicas Documentadas

#### Sistema de Classes (PW172v11x64)
```lua
-- Baseado no código-fonte real do hrace009/PW172v11x64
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
```

#### APIs de Servidor Identificadas
```lua
-- Manipulação de personagens
game__GetRoleVar(type, roleid)
game__PlayerAddGold(roleid, count)
game__PlayerLvlUp(roleid, max_level, count)
game__PlayerTeleport(roleid, tag, x, y, z)
game__PlayerLearnSkill(roleid, skill_id, skill_level)

-- Sistema de inventário
game__InvPlayerGiveItem(roleid, inv, id, count, time, proctype)
game__InvPlayerSpendItem(roleid, inv, id, count)
game__InvGetCountPlayerItem(roleid, inv, id)

-- Controle de mundo
game__GetWorldVar(var_id, type, pos)
game__SetWorldVar(var_id, type, pos, value)
game__ChatMsg(type, roleid, channel, utf8_msg, shift_pos)
```

### Tecnologias Utilizadas

#### PW-Panel (hrace009)
- **Framework**: Laravel PHP
- **Banco de Dados**: MySQL com migrations
- **Frontend**: Blade templates, Livewire
- **Autenticação**: Laravel Fortify com 2FA
- **Pagamentos**: PayPal, transferências bancárias, iPaymu

#### PW172v11x64 (hrace009)  
- **Linguagem**: C++ com scripts LUA
- **Arquitetura**: Multi-daemon (gauthd, gamed, gdeliveryd, gfactiond, gamedbd)
- **Scripting**: Sistema LUA para configurações e lógica de jogo
- **Network**: TCP/UDP com protocolo proprietário

#### Editores Gráficos
- **010 Editor** - Editor hexadecimal com templates
- **Blender Import/Export** - Ferramentas para modelos 3D (.ski files)
- **PCK Protection Tools** - Ferramentas de proteção de arquivos

#### Desenvolvimento
- **Docker Containers** - Ambientes containerizados
- **VMware/VirtualBox** - Virtualização para desenvolvimento
- **WSL Integration** - Windows Subsystem for Linux
- **Linux Automation Scripts** - Scripts de setup automatizado
- **Chat-PW-Inspector** - Sistema de auto-ban e moderação de chat (romanvip.ru)
- **php Iweb** - Sistema web para administração PW (romanvip.ru)

#### Modificação de Jogo
- **Weapon Refine Color Editor** - Modificação de cores de refinamento
- **Fashion Effects Editor** - Editor de efeitos de fashion
- **Skill Damage/Delay Editor** - Modificação de habilidades
- **Monster/NPC Generators** - Geradores automáticos

### Versões Documentadas

#### Versões Ativas na Comunidade Russa (romanvip.ru)
- **PW Server 1.7.6** - Versão mais recente com G17 e Arena funcional
- **PW Server 1.7.4** - G17 and functional Arena
- **PW Server 1.5.5** - Versão estável popular (lua builds)
- **Multi-servidor 1.1.3-1.5.5** - 15 versões em um VirtualBox/VMware

#### Versões Estáveis
- **Perfect World 1.3.8 (World 2, v78)** - Versão clássica estável
- **Perfect World 1.4.1** - Versão popular para desenvolvimento
- **Perfect World 1.4.2 v33** - Com habilidades completas para Tideborne
- **Perfect World 1.5.1** - Versão mais recente com tutoriais atualizados
- **Perfect World 1.5.5 (v155)** - Versão avançada com correções

#### Características por Versão
- **v141-v146**: Upgrade paths documentados
- **v144+**: Novos limites de configuração GS
- **v152**: Códigos fonte servidor/cliente disponíveis
- **v155**: Correções para templates e spawn de monstros

### Comunidade Ativa

#### Desenvolvedores Ativos
- **shadowvzs** - Autor do pwTools, contribuições técnicas
- **343** - Moderador técnico, tutoriais avançados
- **crucifix** - Tutoriais de setup simplificado
- **jv90** - Especialista em modificações de servidor
- **hrace009** - Cross-server e desenvolvimento avançado

#### Recursos de Suporte
- **Complete PW Package** - Pacote completo de recursos
- **Useful tools & links for aspiring PWServer Developers** - Compilação de ferramentas
- **Regular community updates** - Atualizações frequentes da comunidade

### Tópicos Técnicos Frequentes

#### Problemas Comuns
- **Authentication server issues** - Problemas de autenticação
- **Magic defend errors** - Erros de defesa mágica
- **Map compatibility** - Compatibilidade de mapas
- **Client-server version mismatch** - Incompatibilidade de versões

#### Soluções Documentadas
- **Monster spawn fixes** - Correções de spawn
- **Dungeon timer modifications** - Modificação de timers
- **Overcasting fixes** - Correções de overcasting
- **Teleport stone cooldown** - Modificação de cooldowns

### Metodologia da Comunidade

#### Abordagem de Desenvolvimento
1. **Virtual Machine Setup** - Uso de VMs para isolamento
2. **Hex Editing** - Modificações diretas em binários
3. **Docker Containerization** - Ambientes reproduzíveis
4. **Community Testing** - Testes colaborativos

#### Padrões de Qualidade
- **Tutorial Verification** - Verificação por múltiplos usuários
- **Version Compatibility** - Testes em múltiplas versões
- **Documentation Standards** - Padrões de documentação
- **Code Sharing Ethics** - Ética no compartilhamento de código

---

*Informações compiladas da seção Perfect World do fórum RageZone - comunidade técnica ativa com mais de 15 anos de desenvolvimento*