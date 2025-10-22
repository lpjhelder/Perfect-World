# Templates de Contribuição

Templates padronizados para contribuições técnicas no repositório Perfect World.

## Templates Disponíveis

### Documentação Técnica
- **[API Documentation](./api-template.md)** - Documentação de APIs e interfaces
- **[Protocol Analysis](./protocol-template.md)** - Análise e especificação de protocolos
- **[Tool Documentation](./tool-template.md)** - Documentação de ferramentas e utilitários
- **[Research Report](./research-template.md)** - Relatórios de pesquisa e descobertas

### Estruturas de Código
- **[Tool Structure](./tool-structure/)** - Estrutura padrão para ferramentas
- **[Library Template](./library-template/)** - Template para bibliotecas
- **[Server Implementation](./server-template/)** - Template para servidores
- **[Analysis Script](./analysis-script-template/)** - Scripts de análise

### Issues e Pull Requests
- **[Bug Report](./bug-report.md)** - Relatório de bugs e problemas
- **[Feature Request](./feature-request.md)** - Solicitação de funcionalidades
- **[Pull Request](./pull-request.md)** - Template para PRs
- **[Security Issue](./security-issue.md)** - Relatório de vulnerabilidades

## Diretrizes de Contribuição

### Padrões de Código

#### Convenções de Nomenclatura
```
Variáveis:       snake_case
Funções:         snake_case
Classes:         PascalCase
Constantes:      UPPER_CASE
Arquivos:        kebab-case
Diretórios:      kebab-case
```

#### Estrutura de Projeto
```
projeto-nome/
├── src/                    # Código fonte principal
│   ├── core/              # Funcionalidades centrais
│   ├── utils/             # Utilitários e helpers
│   └── tests/             # Testes unitários
├── include/               # Headers públicos (C/C++)
├── docs/                  # Documentação específica
│   ├── api/              # Documentação de API
│   └── examples/         # Exemplos de uso
├── examples/              # Exemplos práticos
├── tests/                 # Testes de integração
├── cmake/                 # Scripts de build (C++)
├── requirements.txt       # Dependências (Python)
├── package.json          # Dependências (Node.js)
├── README.md             # Documentação principal
└── LICENSE               # Licença do projeto
```

### Documentação Técnica

#### Padrão de Comentários
```cpp
/**
 * Calcula o dano físico entre atacante e alvo
 * 
 * @param attacker Ponteiro para estrutura do atacante
 * @param target Ponteiro para estrutura do alvo
 * @param weapon_damage Dano base da arma
 * @return Dano final calculado (mínimo 1)
 * 
 * @note Implementa a fórmula descoberta através de engenharia reversa
 * @see calculate_magical_damage() para dano mágico
 */
int calculate_physical_damage(character_t* attacker, 
                             character_t* target, 
                             int weapon_damage);
```

#### Especificações de API
```markdown
## Endpoint: POST /api/characters/{id}/items

### Descrição
Adiciona um item ao inventário do personagem especificado.

### Parâmetros
- `id` (path, integer): ID do personagem
- `item_id` (body, integer): ID do template do item
- `quantity` (body, integer): Quantidade a adicionar

### Resposta
```json
{
  "success": true,
  "item": {
    "id": 12345,
    "template_id": 67890,
    "quantity": 1,
    "slot_index": 10
  }
}
```

### Códigos de Erro
- `404`: Personagem não encontrado
- `400`: Item inválido ou inventário cheio
- `403`: Sem permissão para modificar personagem
```

### Controle de Versão

#### Convenções de Commit
```
tipo(escopo): descrição curta

Tipos válidos:
- feat: nova funcionalidade
- fix: correção de bug
- docs: mudanças na documentação
- style: formatação, pontos e vírgulas, etc
- refactor: refatoração de código
- test: adição ou correção de testes
- chore: atualizações de build, etc

Exemplos:
feat(protocol): adiciona suporte ao comando GUILD_INFO
fix(database): corrige query de busca de personagens
docs(api): atualiza documentação de endpoints
refactor(parser): simplifica lógica de parsing de .data
```

#### Fluxo de Trabalho Git
```bash
# 1. Criar branch para feature/fix
git checkout -b feat/protocol-guild-support

# 2. Fazer commits atômicos
git add src/protocol/guild.c
git commit -m "feat(protocol): adiciona estrutura base para guild packets"

git add docs/protocol/guild.md
git commit -m "docs(protocol): documenta especificação de packets de guild"

# 3. Atualizar com upstream antes de PR
git fetch upstream
git rebase upstream/main

# 4. Push e abertura de PR
git push origin feat/protocol-guild-support
```

### Qualidade de Código

#### Requisitos Mínimos
- **Compilação**: Código deve compilar sem warnings
- **Testes**: Cobertura mínima de 80% para novas funcionalidades
- **Documentação**: Todas as APIs públicas devem ser documentadas
- **Formatação**: Seguir padrões de formatação da linguagem

#### Ferramentas de Qualidade
```bash
# C/C++
clang-format -style=Google -i src/*.cpp
clang-tidy src/*.cpp -- -std=c++17

# Python
black src/
pylint src/
pytest tests/ --cov=src --cov-report=html

# JavaScript
eslint src/
prettier --write src/
jest --coverage
```

### Processo de Review

#### Critérios de Aceitação
- Funcionalidade implementada conforme especificação
- Código bem documentado e testado
- Performance adequada para o caso de uso
- Compatibilidade com sistemas existentes
- Segurança verificada (sem vazamentos, inputs validados)

#### Checklist de Review
```markdown
### Funcionalidade
- [ ] Implementação está correta e completa
- [ ] Edge cases são tratados adequadamente
- [ ] Performance é aceitável

### Código
- [ ] Segue padrões de codificação estabelecidos
- [ ] Está bem documentado
- [ ] Não introduz duplicação desnecessária

### Testes
- [ ] Testes unitários cobrem funcionalidade principal
- [ ] Testes de integração passam
- [ ] Casos de erro são testados

### Documentação
- [ ] README atualizado se necessário
- [ ] API documentada adequadamente
- [ ] Exemplos de uso fornecidos
```

## Templates Específicos

### Template de Ferramenta
```
nome-ferramenta/
├── src/
│   └── main.py              # Ponto de entrada
├── tests/
│   └── test_main.py         # Testes principais
├── docs/
│   ├── usage.md             # Guia de uso
│   └── api.md               # Documentação da API
├── examples/
│   └── basic_usage.py       # Exemplo básico
├── requirements.txt          # Dependências
└── README.md                # Documentação principal
```

### Template de Análise de Protocolo
```markdown
# Protocolo: [NOME_DO_PROTOCOLO]

## Visão Geral
Breve descrição do propósito e contexto do protocolo.

## Estrutura de Dados
```c
typedef struct {
    // Definição da estrutura
} protocol_packet_t;
```

## Comandos Suportados
| ID | Nome | Direção | Descrição |
|----|------|---------|-----------|

## Exemplos de Uso
### Captura de Exemplo
```hex
00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F
```

### Implementação de Referência
```python
def parse_packet(data):
    # Implementação
    pass
```

## Notas de Compatibilidade
- Versões suportadas
- Limitações conhecidas
- Considerações de segurança
```

---

*Templates para manter consistência e qualidade nas contribuições*