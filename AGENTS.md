# AGENTS.md — AI Dev Playbook

Manual de bordo para agentes e humanos neste (ou em qualquer) projeto que adote o playbook.

## Leitura obrigatória (ordem)

1. `README.md` — tese do método  
2. `docs/SPEC-DRIVEN.md` — gate e fluxo antes de codar  
3. `docs/MEMORY-VIRTUAL.md` — `context.md` + `CHANGELOG.md`  
4. `docs/DOCUMENTATION-LAYOUT.md` — o que vai em `docs/` vs `TODO/`  
5. `.cursor/rules/*` — enforcement no Cursor  

## Papel do agente

| Faz | Não faz |
|-----|---------|
| Diagnosticar, mapear, redigir TODO | Expandir escopo sem perguntar |
| Implementar **após** OK explícito | Commit/push/PR sem pedido |
| Atualizar memória na mesma tarefa | Inventar regra de negócio |
| Separar planejamento (`TODO/`) de docs de fato (`docs/`) | Commitar `TODO/` |

## Handoff típico

```text
1. Gate (Q1–Q7) — se ambíguo, perguntar
2. Mapa mental + TODO efetivo
3. “Posso implementar?” → só então editar código
4. Testes + CHANGELOG + context
5. Doc de fato só se a decisão for permanente
```

## Idioma

Comunicação e docs: **pt-BR**. Identificadores de código: inglês.
