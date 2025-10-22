# 🔌 Análise de Protocolos

Documentação e análise dos protocolos de rede do Perfect World.

## 📡 Protocolos Documentados

### Cliente ↔ Servidor
- **Login Protocol** - Autenticação e handshake
- **Game Protocol** - Comunicação in-game
- **Chat Protocol** - Sistema de mensagens
- **Trade Protocol** - Sistema de comércio

### Estruturas Base
```
Packet Header:
[2 bytes] - Length
[2 bytes] - Command ID
[4 bytes] - Session ID
[N bytes] - Data
```

## 📊 Comandos Conhecidos

| ID | Nome | Direção | Descrição |
|----|------|---------|-----------|
| 0x0001 | LOGIN_REQ | C→S | Requisição de login |
| 0x0002 | LOGIN_RESP | S→C | Resposta do login |
| 0x0003 | CHAR_LIST | S→C | Lista de personagens |
| ... | ... | ... | ... |

## 🔍 Análise

### Ferramentas Recomendadas
- **Wireshark** - Captura de pacotes
- **PacketEditor** - Editor em tempo real
- **Custom Scripts** - Automação de análise

### Metodologia
1. Capturar tráfego com Wireshark
2. Identificar padrões nos pacotes
3. Documentar estruturas encontradas
4. Implementar decoders

## 📁 Arquivos

- `/captures/` - Capturas de exemplo
- `/decoders/` - Scripts de decodificação
- `/docs/` - Documentação detalhada

---

*Reverse engineering ético para fins educacionais*