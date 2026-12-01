# AI Dev Playbook

Playbook pessoal de **como eu desenvolvo com agentes de IA** (Cursor e similares): spec antes de código, autorização humana, memória entre sessões e documentação que sobrevive ao chat.

> Isto é **método**, não código de cliente. Use em qualquer stack (Laravel, Nest, Node, etc.).

## Por que existe

Agente sem processo vira vibe-coding. Este repo documenta o sistema que uso em projetos reais:

1. **Gate de perguntas** (o quê / por quê / fora de escopo / aceite / risco)
2. **Mapa + TODO** locais (não misturar com docs de produto)
3. **OK explícito** antes de editar código
4. **CHANGELOG + context** append-only (memória virtual)
5. **Docs de fato** em `docs/` — permanentes e indexáveis

## Começar em 5 minutos

1. Clone este repo (ou copie `.cursor/rules/` + `AGENTS.md` para o seu projeto)
2. Leia [`AGENTS.md`](./AGENTS.md)
3. Leia [`docs/SPEC-DRIVEN.md`](./docs/SPEC-DRIVEN.md) e [`docs/MEMORY-VIRTUAL.md`](./docs/MEMORY-VIRTUAL.md)
4. No Cursor, as rules em `.cursor/rules/` entram como always-on (ajuste `alwaysApply` se quiser)

## Conteúdo

| Path | Função |
|------|--------|
| [`AGENTS.md`](./AGENTS.md) | Ordem de leitura e handoffs para agentes |
| [`.cursor/rules/`](./.cursor/rules/) | Rules Cursor (SDD, auth, memória, docs, git, idioma) |
| [`docs/`](./docs/) | Spec, memória, layout de documentação |
| [`docs/domains/_TEMPLATE/`](./docs/domains/_TEMPLATE/) | Modelo de índice de domínio |
| [`examples/`](./examples/) | TODO template + domínio fictício Acme Orders |

## Fluxo (visão rápida)

```text
perguntas (gate)
  → TODO + mapa mental
  → confirmação do humano
  → implementar + testes
  → CHANGELOG + context
  → promover doc de fato (se necessário)
```

## O que isto **não** é

- Não é boilerplate de produto
- Não contém código, dados ou docs de empresas onde trabalho
- Não substitui CI, code review humano nem ownership de negócio

## Autor

**Kayque Prado** — Tech Lead / Fullstack Sênior  
GitHub: [kayqueprado580](https://github.com/kayqueprado580) · LinkedIn: [kayque-p-584669116](https://www.linkedin.com/in/kayque-p-584669116/)

## Licença

MIT — use, adapte, atribua se quiser.
