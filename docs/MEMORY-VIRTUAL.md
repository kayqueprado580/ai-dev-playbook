# Memória virtual — `context.md` + `CHANGELOG.md`

Sem estes arquivos atualizados, agentes (e humanos) perdem o fio entre chats e PRs.

## Arquivos

| Arquivo | Função |
|---------|--------|
| `context.md` | Memória operacional: escopo, problema, decisão, aceite, risco |
| `CHANGELOG.md` | Histórico objetivo de mudanças (Changed / Fixed / Security) |

## Regras

1. Toda alteração **funcional** atualiza **os dois** na mesma tarefa.  
2. Entradas **append-only no topo** com data: `## [AAAA-MM-DD] — Título`.  
3. **Nunca** apagar, fundir ou sobrescrever entradas antigas.  
4. Mesmo dia = **entradas separadas** (um bloco por tarefa lógica).  
5. Texto curto e rastreável; citar rotas/IDs de comportamento quando importar.  

## Template — `context.md`

```markdown
## [AAAA-MM-DD] — Título curto

- **Escopo:** arquivos / módulos
- **Problema:** o que estava errado ou faltando
- **Decisão:** o que foi feito e por quê
- **Aceite:** como validar
- **Risco / pendente:** o que ficou para depois
```

## Template — `CHANGELOG.md`

```markdown
## [AAAA-MM-DD] — Título curto

### Changed
- …

### Fixed
- …

### Security
- … (se houver)
```

## Planejamento vs entrega

Docs em `docs/` e arquivos em `TODO/` **não** substituem CHANGELOG/context.  
Quando o código for implementado, registre **nova** entrada de entrega.
