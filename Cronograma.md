
# 📅 Cronograma do Projeto Mini SGBD Paralelo (2 Semanas)

## 🧩 Equipe
- **Pessoa A**: Infraestrutura e concorrência
- **Pessoa B**: Lógica do SGBD e pipeline
- **Pessoa C**: Cliente, testes e documentação

---

## 📅 Semana 1 — Implementação Essencial

### 🔧 Segunda a Quarta-feira (3 dias)
| Tarefa                           | Responsável | Detalhes |
|----------------------------------|-------------|----------|
| Estrutura de pastas do projeto   | Todos       | `cmd/`, `internal/`, `client/`, `docs/` |
| Implementar servidor TCP base    | Pessoa A    | Conexões concorrentes com `go handleClient()` |
| Criar filas com `mutex` e `cond` | Pessoa B    | `parseQueue`, `execQueue`, `logQueue` |
| Implementar parser               | Pessoa B    | Extrair comandos e preparar struct |
| Criar cliente automático básico  | Pessoa C    | Simula vários clientes e comandos |

### 🔨 Quinta e Sexta-feira (2 dias)
| Tarefa                           | Responsável | Detalhes |
|----------------------------------|-------------|----------|
| Implementar master-worker por fila | Pessoa A | Thread pool com goroutines limitadas |
| Executor com RWMutex             | Pessoa B    | `GET`, `SET`, proteção de acesso ao mapa |
| Logger com simulação de latência | Pessoa B    | `time.Sleep()` e envio de resposta |
| Adicionar logs detalhados        | Pessoa C    | Logar cada etapa com tempo e ID |

---

## 📅 Semana 2 — Testes, Otimizações e Entregáveis

### 🧪 Segunda a Quarta-feira (3 dias)
| Tarefa                           | Responsável | Detalhes |
|----------------------------------|-------------|----------|
| Melhorar client: stress test     | Pessoa C    | Simula 10+ conexões e comandos variados |
| Limitar conexões simultâneas     | Pessoa A    | Semáforo para simular limite de pool |
| Melhorias no RWMutex (por chave?)| Pessoa B    | (Opcional) granularidade mais fina |
| Diagrama de arquitetura (pipeline + workers) | Pessoa C | Com ferramentas como draw.io |

### 📦 Quinta e Sexta-feira (2 dias)
| Tarefa                           | Responsável | Detalhes |
|----------------------------------|-------------|----------|
| Criar README completo            | Pessoa C    | Explica padrões, comandos, execução |
| Validar comportamento e erros    | Pessoa A/B  | Testes extremos, comportamento esperado |
| Preparar apresentação final      | Todos       | Slides ou pitch técnico com logs reais |

---

## 🧾 Entregáveis
- Código Go organizado
- README com instruções, arquitetura, padrões usados
- Diagrama de fluxo (pipeline + master-worker)
- Script de testes (clientes concorrentes)
- Log de execução simulando carga real
- Slide ou roteiro de apresentação técnica
