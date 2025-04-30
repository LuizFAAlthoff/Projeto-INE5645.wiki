# 📌 Projeto Mini SGBD Paralelo — Kanban (2 semanas)

## ✅ Concluído
- [ ] Estrutura de pastas inicial (`cmd/`, `internal/`, `client/`, `docs/`)
- [ ] Inicialização do servidor TCP e aceitação de conexões

---

## 🚧 Em Progresso

### Pessoa A - Concorrência e Infraestrutura
- [ ] Implementar master-worker para cada fila (`parse`, `exec`, `log`)
- [ ] Limitar conexões simultâneas (semáforo)
- [ ] Melhorias e revisão final na sincronização

### Pessoa B - Pipeline e SGBD
- [ ] Parser de comandos (`GET`, `SET`)
- [ ] Executor com `RWMutex`
- [ ] Logger com latência e resultado para cliente
- [ ] (Opcional) Lock por chave

### Pessoa C - Cliente, Testes e Documentação
- [ ] Criar cliente automático com múltiplas conexões
- [ ] Adicionar logs detalhados com timestamp e ID
- [ ] Testes de carga e comportamento sob stress
- [ ] Criar README final com instruções e padrões
- [ ] Criar diagrama de arquitetura (pipeline + workers)
- [ ] Preparar apresentação final (slides ou markdown)

---

## 📝 A Fazer
- [ ] Validar comportamento com testes extremos
- [ ] Medir tempo de resposta por etapa
- [ ] Adicionar simulação de custo computacional (`time.Sleep`)
- [ ] Organizar entrega final do projeto

