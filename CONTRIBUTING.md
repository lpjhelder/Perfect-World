# Guia de Contribuição - Perfect World Developer Hub

Bem-vindo ao repositório técnico do Perfect World. Este documento estabelece as diretrizes para contribuições profissionais ao projeto.

## Configuração do Ambiente de Desenvolvimento

### Requisitos do Sistema
```bash
# Ferramentas obrigatórias
- Git 2.30+
- Visual Studio 2022 ou equivalente (para projetos C++)
- Python 3.11+ (para scripts de análise)
- Node.js 18+ (para ferramentas web)

# Ferramentas recomendadas
- IDA Pro 8.0+ (análise estática)
- Ghidra 10.4+ (engenharia reversa)
- Wireshark 4.0+ (análise de protocolos)
- Docker (ambientes isolados)
```

### Setup Inicial
```bash
# 1. Fork e clone o repositório
git clone https://github.com/SEU-USUARIO/Perfect-World.git
cd Perfect-World

# 2. Configure repositório upstream
git remote add upstream https://github.com/lpjhelder/Perfect-World.git

# 3. Configure branch padrão
git checkout main
git pull upstream main

# 4. Configure informações do desenvolvedor
git config user.name "Seu Nome"
git config user.email "seu.email@exemplo.com"
```

## Estrutura do Projeto

### Organização de Diretórios
```
Perfect-World/
├── docs/                   # Documentação técnica
│   ├── protocols/          # Especificações de protocolos
│   ├── database/           # Schemas e estruturas de BD
│   ├── file-formats/       # Formatos de arquivo
│   └── api/                # Documentação de APIs
├── tools/                  # Ferramentas de desenvolvimento
│   ├── analyzers/          # Analisadores de protocolo/arquivo
│   ├── parsers/            # Parsers de formato
│   ├── generators/         # Geradores de código
│   └── utilities/          # Utilitários diversos
├── research/               # Pesquisa e engenharia reversa
│   ├── memory-analysis/    # Análise de memória
│   ├── cryptography/       # Análise criptográfica
│   ├── file-formats/       # Descoberta de formatos
│   └── security/           # Pesquisa de segurança
├── examples/               # Implementações de exemplo
│   ├── clients/            # Clientes de exemplo
│   ├── servers/            # Implementações de servidor
│   └── libraries/          # Bibliotecas de referência
└── templates/              # Templates de contribuição
```

## Áreas de Contribuição

### Desenvolvimento de Ferramentas
**Objetivo**: Criar ferramentas profissionais para análise e desenvolvimento.

**Tipos de ferramentas necessárias**:
- Analisadores de protocolos de rede
- Parsers para formatos de arquivo proprietários
- Editores visuais para dados do jogo
- Frameworks para desenvolvimento de servidores
- Bibliotecas de integração e APIs

**Padrões técnicos**:
- Arquitetura modular e extensível
- APIs bem documentadas
- Testes unitários e de integração
- Performance otimizada para datasets grandes
- Compatibilidade multiplataforma quando possível

### Documentação Técnica
**Objetivo**: Documentar sistemas, protocolos e formatos de dados.

**Tipos de documentação**:
- Especificações de protocolos de rede
- Estruturas de banco de dados
- Formatos de arquivo binário
- APIs e interfaces de programação
- Guias de implementação e integração

**Padrões de documentação**:
- Especificações técnicas precisas e testáveis
- Exemplos de código funcionais
- Diagramas e fluxogramas quando apropriado
- Referências cruzadas e índices
- Versionamento adequado das especificações

### Pesquisa e Engenharia Reversa
**Objetivo**: Descobrir e documentar sistemas não documentados.

**Metodologias aceitas**:
- Análise estática de binários
- Análise dinâmica e debugging
- Interceptação e análise de tráfego de rede
- Análise de formatos de arquivo
- Pesquisa de vulnerabilidades (responsável)

**Padrões de pesquisa**:
- Metodologia científica reproduzível
- Documentação detalhada do processo
- Validação independente dos resultados
- Considerações éticas e legais
- Benefício para a comunidade técnica

### Correções e Melhorias
**Objetivo**: Manter qualidade e precisão das informações.

**Tipos de contribuições**:
- Correções de bugs em ferramentas
- Atualizações de documentação obsoleta
- Melhorias de performance
- Refatoração de código legado
- Adição de testes e validações

## Processo de Desenvolvimento

### Fluxo de Trabalho Git
```bash
# 1. Atualizar repositório local
git checkout main
git pull upstream main

# 2. Criar branch para desenvolvimento
git checkout -b tipo/descricao-curta
# Exemplos:
# git checkout -b feat/protocol-analyzer
# git checkout -b docs/database-schema
# git checkout -b fix/parser-memory-leak

# 3. Desenvolvimento iterativo
# Fazer mudanças pequenas e atômicas
git add arquivo1 arquivo2
git commit -m "tipo(escopo): descrição clara"

# 4. Manter sincronizado com upstream
git fetch upstream
git rebase upstream/main

# 5. Push e pull request
git push origin tipo/descricao-curta
# Abrir PR seguindo template
```

### Convenções de Commit
```
tipo(escopo): descrição imperativa em minúscula

Tipos válidos:
- feat: nova funcionalidade ou recurso
- fix: correção de bug ou problema
- docs: mudanças apenas na documentação
- style: mudanças de formatação (espaços, vírgulas, etc)
- refactor: mudanças de código que não alteram funcionalidade
- perf: mudanças que melhoram performance
- test: adição ou correção de testes
- chore: mudanças em build, CI, dependências, etc

Escopos sugeridos:
- protocol: protocolos de rede
- database: estruturas de banco de dados
- parser: parsers de formato de arquivo
- tool: ferramentas de desenvolvimento
- doc: documentação
- example: códigos de exemplo

Exemplos:
feat(protocol): adiciona suporte a comando GUILD_INVITE
fix(parser): corrige vazamento de memória em data parser
docs(database): atualiza schema de tabela characters
refactor(tool): simplifica interface do packet analyzer
```

### Padrões de Código

#### C/C++
```cpp
// Formatação: Google Style Guide
// Compilação: C++17 ou superior
// Headers: include guards ou pragma once

/**
 * @brief Analisa pacote de protocolo
 * @param data Dados do pacote
 * @param size Tamanho dos dados
 * @return Status da análise
 */
protocol_status_t analyze_packet(const uint8_t* data, size_t size) {
    if (!data || size < PROTOCOL_MIN_SIZE) {
        return PROTOCOL_ERROR_INVALID_INPUT;
    }
    
    // Implementação...
    return PROTOCOL_SUCCESS;
}
```

#### Python
```python
# Formatação: Black + isort
# Linting: pylint, flake8
# Type hints obrigatórios para APIs públicas

def parse_data_file(filename: str) -> Dict[str, Any]:
    """
    Analisa arquivo .data e retorna estrutura de dados.
    
    Args:
        filename: Caminho para o arquivo .data
        
    Returns:
        Dicionário com informações do arquivo
        
    Raises:
        FileNotFoundError: Arquivo não encontrado
        InvalidFormatError: Formato de arquivo inválido
    """
    with open(filename, 'rb') as file:
        # Implementação...
        pass
```

#### JavaScript/TypeScript
```typescript
// Formatação: Prettier
// Linting: ESLint
// TypeScript preferível para APIs

interface PacketHeader {
    length: number;
    command_id: number;
    session_id: number;
    timestamp: number;
}

/**
 * Analisa cabeçalho de pacote
 * @param buffer Buffer contendo dados do pacote
 * @returns Estrutura do cabeçalho ou null se inválido
 */
export function parsePacketHeader(buffer: Buffer): PacketHeader | null {
    if (buffer.length < 12) {
        return null;
    }
    
    // Implementação...
}
```

## Processo de Review

### Critérios de Qualidade
**Funcionalidade**:
- Implementação correta e completa
- Tratamento adequado de casos extremos
- Performance aceitável para o caso de uso
- Compatibilidade com sistemas existentes

**Código**:
- Segue padrões de codificação estabelecidos
- Adequadamente documentado e comentado
- Não introduz duplicação desnecessária
- Arquitetura limpa e extensível

**Testes**:
- Cobertura adequada de testes unitários
- Testes de integração quando aplicável
- Casos de erro testados
- Performance validada

**Documentação**:
- Especificações técnicas precisas
- Exemplos funcionais incluídos
- APIs públicas documentadas
- Considerações de segurança abordadas

### Checklist de Review
```markdown
#### Código
- [ ] Compila sem warnings
- [ ] Segue padrões de formatação
- [ ] Variáveis e funções bem nomeadas
- [ ] Complexidade adequada (não over-engineered)
- [ ] Tratamento de erros implementado

#### Funcionalidade
- [ ] Atende aos requisitos especificados
- [ ] Casos extremos considerados
- [ ] Performance testada
- [ ] Compatibilidade verificada

#### Testes
- [ ] Testes unitários presentes
- [ ] Cobertura de código > 80%
- [ ] Testes de integração quando necessário
- [ ] Casos de falha testados

#### Documentação
- [ ] README atualizado
- [ ] APIs documentadas
- [ ] Exemplos de uso incluídos
- [ ] CHANGELOG atualizado
```

## Considerações Legais e Éticas

### Compliance Legal
- **Reverse Engineering**: Apenas para interoperabilidade e fins educacionais
- **Propriedade Intelectual**: Não incluir código proprietário
- **Termos de Serviço**: Respeitar ToS dos jogos analisados
- **Jurisdição**: Seguir leis aplicáveis na sua jurisdição

### Responsible Disclosure
- **Vulnerabilidades**: Reportar responsavelmente antes da publicação
- **Exploits**: Não publicar exploits funcionais
- **Dados Sensíveis**: Não incluir informações de usuários reais
- **Coordenação**: Comunicar com maintainers sobre descobertas sensíveis

### Ética de Pesquisa
- **Propósito Educacional**: Focar em aprendizado e melhoria técnica
- **Benefício da Comunidade**: Contribuições devem beneficiar todos
- **Transparência**: Documentar metodologias e limitações
- **Reprodutibilidade**: Permitir verificação independente

## Comunicação e Suporte

### Canais de Comunicação
- **Issues do GitHub**: Bugs, feature requests, discussões técnicas
- **Pull Requests**: Revisão de código e discussão de implementação
- **Discussions**: Ideias, perguntas gerais, planejamento
- **Email**: lpjhelder@gmail.com (questões sensíveis ou privadas)

### Tipos de Issue
```markdown
# Bug Report
- Descrição clara do problema
- Passos para reproduzir
- Ambiente (SO, versão, etc.)
- Logs ou screenshots relevantes

# Feature Request
- Justificativa técnica
- Casos de uso específicos
- Proposta de implementação
- Considerações de compatibilidade

# Question/Discussion
- Contexto claro
- Pesquisa prévia realizada
- Objetivos específicos
```

### Expectativas de Resposta
- **Issues críticos**: 24-48 horas
- **Pull Requests**: 3-5 dias úteis
- **Feature Requests**: 1-2 semanas
- **Questões gerais**: 1 semana

## Reconhecimento de Contribuições

### Tipos de Reconhecimento
- **Contributors List**: Todos os contribuidores listados no README
- **Commit Attribution**: Manter autoria original em commits
- **Release Notes**: Mencionar contribuidores significativos
- **Maintainer Status**: Contribuidores consistentes podem se tornar maintainers

### Critérios para Maintainer
- Histórico de contribuições técnicas de qualidade
- Conhecimento profundo do domínio técnico
- Participação ativa em reviews e discussões
- Comprometimento com qualidade e padrões do projeto
- Disponibilidade para suporte contínuo

---

**Agradecemos suas contribuições para fazer este projeto uma referência técnica na comunidade Perfect World!**