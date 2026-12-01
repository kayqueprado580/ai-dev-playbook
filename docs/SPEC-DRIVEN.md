# Spec-driven development (SDD)

Toda demanda de **desenvolvimento** (feature, fix, refactor com regra de negócio) segue este fluxo **antes** de implementar código.

**Exceções** (pode ir direto): pergunta factual, typo, commit/push sob pedido, ajuste cosmético trivial.

## 1. Gate — perguntas obrigatórias

Se alguma resposta estiver ambígua, **perguntar ao usuário** antes de codar. Não inventar escopo.

| # | Pergunta | Precisa estar claro |
|---|----------|---------------------|
| Q1 | **O quê** entrega? | Resultado observável |
| Q2 | **Por quê** agora? | Problema / valor |
| Q3 | **Domínio**? | Módulo / área do sistema |
| Q4 | **Fora de escopo**? | O que explicitamente não fazer |
| Q5 | **Aceite**? | Como saber que está pronto |
| Q6 | **Risco**? | Dados, permissões, prod, regressão |
| Q7 | **Docs de fato** a tocar? | Decisões/OPS permanentes — ou nenhum |

## 2. Artefatos em `TODO/` (local — nunca commit)

Criar/atualizar a partir de `examples/TODO/_TEMPLATE.md`:

1. **Contexto** — branch, domínio, links para `docs/` e código-alvo  
2. **Mapa mental** — mermaid ou bullets (fluxo / dependências / feito vs falta)  
3. **TODO passo a passo** — checklist com aceite por passo  
4. Backlog do domínio, se a frente for nova  

Planejamento **não** vai em `docs/`. Em `docs/` só documentação de fato.

## 3. Ordem de trabalho

```text
perguntas (gate)
  → TODO + mapa
  → confirmar com usuário se ambíguo
  → implementar
  → testes
  → CHANGELOG + context
  → promover doc de fato se necessário
  → arquivar TODO
```

## 4. Ao fechar a frente

- [ ] Critérios de aceite marcados  
- [ ] Testes relevantes verdes  
- [ ] `CHANGELOG.md` + `context.md` atualizados  
- [ ] Decisão/ops permanentes em `docs/` (se houver)  
- [ ] TODO arquivado ou marcado como feito  

## 5. Anti-padrões

- Codar sem TODO/mapa em frentes não triviais  
- Commitar `TODO/`, `*_TODO.md`, `*_MAPA*.md`  
- Duplicar checklist de sprint dentro de `docs/`  
- Expandir escopo sem atualizar o TODO da frente  
