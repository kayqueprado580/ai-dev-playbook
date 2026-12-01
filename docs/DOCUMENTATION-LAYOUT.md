# Layout de documentação

## Separação sagrada

| Pasta | Conteúdo | Versionar? |
|-------|----------|------------|
| `docs/` | Fatos permanentes: decisões, contratos, OPS, arquitetura | **Sim** |
| `TODO/` | Planejamento da frente: mapa, checklist, scratch | **Não** |

## Árvore alvo em `docs/`

```text
docs/
  architecture/   — visão geral, ADRs, diagramas
  api/            — contratos e inventários de endpoints
  domains/        — um pacote por domínio/módulo
  flows/          — fluxos ponta a ponta
```

## Ao documentar um módulo novo

1. Criar `docs/domains/<nome>/` a partir de `_TEMPLATE/`  
2. Índice README com “onde ler o quê” + fora de escopo  
3. Se houver muitos endpoints → `docs/api/<nome>.md`  
4. Atualizar `AGENTS.md` se a ordem de leitura mudar  
5. Registrar entrega em `context.md` + `CHANGELOG.md`  

## Formato

- Markdown, **pt-BR**  
- Títulos claros, objetivo e conciso  
- Mermaid quando ajudar  
- Relacionar UI ↔ API ↔ serviço quando for fullstack  
