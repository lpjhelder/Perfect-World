# 💻 Exemplos de Código

Coleção de exemplos práticos para desenvolvimento com Perfect World.

## 📂 Por Linguagem

### Python
- **Protocol Client** - Cliente básico de protocolo
- **Database Tools** - Ferramentas de BD
- **File Parsers** - Parsers de arquivos

### JavaScript/Node.js
- **Web API** - API REST para dados
- **Real-time Dashboard** - Dashboard em tempo real
- **Socket Handlers** - Manipulação de sockets

### C++
- **Memory Injection** - Injeção de memória
- **Hook Library** - Biblioteca de hooks
- **Performance Tools** - Ferramentas de performance

### C#
- **Game Client** - Cliente de jogo
- **Admin Tools** - Ferramentas administrativas
- **Bot Framework** - Framework para bots

## 🎯 Por Categoria

### Network Programming
```python
# Exemplo: Conexão básica com servidor
import socket

def connect_to_server(host, port):
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.connect((host, port))
    return sock
```

### Database Operations
```javascript
// Exemplo: Query de personagens
const getCharactersByLevel = async (minLevel) => {
    return await db.query(
        'SELECT * FROM characters WHERE level >= ?', 
        [minLevel]
    );
};
```

### File Parsing
```cpp
// Exemplo: Parser de arquivo .data
struct DataHeader {
    uint32_t magic;
    uint32_t version;
    uint32_t count;
};
```

## 📚 Tutoriais

### Iniciante
- [Setup do Ambiente](./tutorials/setup.md)
- [Primeiro Protocol Client](./tutorials/first-client.md)
- [Parsing Basic Files](./tutorials/file-parsing.md)

### Intermediário
- [Custom Server Implementation](./tutorials/server-impl.md)
- [Memory Hooking](./tutorials/memory-hooks.md)
- [Database Integration](./tutorials/database.md)

### Avançado
- [Protocol Encryption](./tutorials/encryption.md)
- [Performance Optimization](./tutorials/optimization.md)
- [Reverse Engineering](./tutorials/reverse-eng.md)

---

*Exemplos práticos para acelerar seu desenvolvimento*