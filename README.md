# Perfect World - Repositório Técnico de Desenvolvimento

**Hub centralizado de conhecimento técnico para desenvolvimento de servidores Perfect World**

Este repositório reúne informações reais e verificadas sobre Perfect World, extraídas de código-fonte de projetos open-source, análise de emuladores funcionais e documentação da comunidade técnica. Destinado para desenvolvedores de servidores, engenheiros de software e pesquisadores técnicos.

## Objetivo do Repositório

Centralizar conhecimento técnico fundamentado sobre Perfect World, baseado em:
- Análise de código-fonte real de emuladores funcionais
- Documentação extraída de projetos open-source
- Informações verificadas da comunidade técnica
- Engenharia reversa ética e educacional

## Fontes de Dados Verificadas

### Repositórios Analisados
- **hrace009/PW-Panel** - Laravel framework para administração de servidores Perfect World
- **hrace009/PW172v11x64** - Código-fonte completo do servidor Perfect World v1.7.2
- **shadowvzs/pwTools** - Implementações JavaScript com estruturas reais
- **lpcvoid/pw-emulator** - Emulador Pascal com packet handlers autênticos  
- **emudevs/sGSHOPedit** - Editor de loja C# para Perfect World
- **emudevs/FixGeneratorRateEditor** - Editor de rates e fix generator

### Estruturas de Banco Descobertas
- **Sistema de Usuários** - Tabela users com autenticação e economia
- **Sistema de Loja Virtual** - pwp_shops com itens e transações
- **Sistema de Pagamentos** - PayPal, transferências bancárias, iPaymu
- **Sistema de Personagens** - Stats, equipamentos, facções
- **Sistema de Territórios** - Controle de territórios e battles
- **APIs de Servidor** - Funções LUA para manipulação de dados

### Comunidade Técnica
- **RageZone Perfect World Section** - 15+ anos de desenvolvimento comunitário
- **Tutoriais verificados** - Guias testados pela comunidade
- **Ferramentas reais** - Utilitários desenvolvidos e testados

## Estrutura do Repositório

### `/protocols/` - Protocolos de Rede Reais
- **RPC Calls Documentados** - Chamadas RPC extraídas de código real
- **Estruturas de Dados** - Layouts de pacotes autênticos
- **Packet Handlers** - Implementações de handlers de protocolo
- **Client-Server Communication** - Comunicação documentada

### `/database/` - Estruturas de Banco de Dados
- **Schemas Reais** - Estruturas extraídas de emuladores funcionais
- **Data Types** - Tipos de dados identificados
- **Relationships** - Relacionamentos entre tabelas
- **Performance Optimization** - Otimizações comprovadas

### `/tools/` - Ferramentas da Comunidade
- **Packet Analysis** - Analisadores de pacotes funcionais
- **Database Tools** - Utilitários de manipulação de dados
- **Server Utilities** - Ferramentas de administração de servidor
- **Development Aids** - Auxiliares de desenvolvimento

### `/research/` - Pesquisa e Análise
- **Community Resources** - Recursos da comunidade técnica
- **Version Analysis** - Análise de versões e compatibilidade
- **Technical Documentation** - Documentação técnica avançada
- **Implementation Guides** - Guias de implementação
## Dados Técnicos Disponíveis

### Protocolos RPC Documentados
```
RPC_GETROLE = 3005             // Obter dados do personagem
RPC_PUTROLE = 3024             // Salvar dados do personagem
RPC_GETFRIENDLIST = 201        // Obter lista de amigos
RPC_DBGETMAILLIST = 4251       // Obter lista de emails
RPC_DBAUCTIONOPEN = 810        // Abrir leilão
```

### Estruturas de Dados Reais
```javascript
// Estrutura de inventário (shadowvzs/pwTools)
inventory: [
    [ "capacity", "UInt32" ],
    [ "timestamp", "UInt32" ],
    [ "gold", "UInt32" ],
    [ "items", ["Array", itemScheme] ]
]
```

### Versões Suportadas
- **Perfect World 1.3.8** - World 2, v78 (versão clássica)
- **Perfect World 1.4.1** - Versão popular para desenvolvimento
- **Perfect World 1.5.1** - Versão moderna com tutoriais atualizados
- **Perfect World 1.5.5** - Versão mais recente documentada

## Recursos da Comunidade

### Ferramentas Verificadas
- **pwTools (JavaScript)** - Ferramentas de packet analysis funcionais
- **Angelica UI Editor** - Editor de interface do usuário
- **Npcgen Editor** - Editor de NPCs e spawn points
- **sTaskEdit** - Editor de tasks e missões

### Tutoriais Técnicos
- **Server Setup Guides** - Configuração de servidor simplificada
- **Docker Containerization** - Ambientes de desenvolvimento reproduzíveis
- **Hex Editing Guides** - Modificação de binários do servidor
- **Protocol Analysis** - Análise de comunicação cliente-servidor

## Metodologia de Desenvolvimento

### Abordagem Fundamentada
1. **Extração de Dados Reais** - Apenas código-fonte verificado
2. **Validação Comunitária** - Informações testadas pela comunidade  
3. **Documentação Técnica** - Especificações precisas e detalhadas
4. **Implementação Prática** - Exemplos funcionais e testáveis

### Garantia de Qualidade
- **Fontes Verificadas** - Apenas repositórios e projetos funcionais
- **Dados Testados** - Informações validadas pela comunidade
- **Documentação Clara** - Especificações técnicas precisas
- **Exemplos Práticos** - Implementações de referência funcionais

## Para Desenvolvedores

### Começando
1. **Explore `/protocols/`** - Entenda a comunicação cliente-servidor
2. **Analise `/database/`** - Compreenda as estruturas de dados
3. **Use `/tools/`** - Ferramentas práticas para desenvolvimento
4. **Consulte `/research/`** - Recursos avançados da comunidade

### Configuração de Ambiente
- **Docker Support** - Containers prontos para desenvolvimento
- **Virtual Machines** - Ambientes isolados para testes
- **Development Tools** - Editores e analisadores especializados
- **Community Support** - Fóruns técnicos ativos

## Contribuição

### Como Contribuir
- **Fontes Verificadas** - Apenas informações de código-fonte real
- **Documentação Clara** - Especificações técnicas detalhadas
- **Exemplos Funcionais** - Implementações testáveis
- **Validação Comunitária** - Revisão por desenvolvedores experientes

### Padrões de Qualidade
- **Factual Only** - Sem especulação ou dados inventados
- **Source Attribution** - Creditar fontes e repositórios
- **Technical Accuracy** - Informações precisas e testadas
- **Clear Documentation** - Documentação compreensível e útil
## Recursos Técnicos

### Links Úteis
- **[RageZone Perfect World](https://forum.ragezone.com/community/perfect-world.452/)** - Comunidade técnica ativa
- **[shadowvzs/pwTools](https://github.com/shadowvzs/pwTools)** - Ferramentas JavaScript funcionais
- **[lpcvoid/pw-emulator](https://github.com/lpcvoid/pw-emulator)** - Emulador Pascal com dados reais

### Documentação Técnica
- **Protocol Analysis** - Análise detalhada de protocolos RPC
- **Database Schemas** - Estruturas de banco de dados reais
- **Server Configuration** - Guias de configuração de servidor
- **Development Tools** - Ferramentas de desenvolvimento verificadas

---

*Este repositório está em desenvolvimento ativo. Todas as informações são baseadas em código-fonte real e documentação verificada da comunidade técnica.*

**Aviso Legal**: Este projeto é destinado para fins educacionais e de pesquisa. Respeite os termos de serviço dos jogos oficiais e as leis locais aplicáveis.