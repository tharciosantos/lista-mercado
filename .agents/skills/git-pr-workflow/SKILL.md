---
name: git-pr-workflow
description: GitHub Flow, Conventional Commits, and Pull Request template for PWA Lista de Mercado. Use when creating branches, committing changes, or opening a Pull Request.
---

# Git & Pull Request Workflow — PWA Lista de Mercado

## Branches e Commits

- Sempre partir da `main` atualizada (`git checkout main && git pull origin main`).
- Padrão de branch: `feat/`, `fix/`, `refactor/`, `docs/`, `chore/`.
- Nunca commitar direto na `main` nem usar `git push --force`.
- Commits atômicos em Conventional Commits: `tipo(escopo): descrição concisa (≤ 72 chars)`.

## Pull Request

- **Título:** `tipo(escopo): descrição concisa no presente (≤ 72 chars)`.
- **Sem emojis** no título, cabeçalhos ou listas.
- **Checklist:** executar `npm run lint` e `npm run build` com exit code 0 antes de marcar `[x]`.

### Template Oficial

```markdown
## Resumo

<!-- 1 a 3 frases diretas explicando o que mudou, componentes afetados e o impacto. -->

## Tipo de Mudança

- [ ] Feature
- [ ] Fix
- [ ] Refactor
- [ ] Docs
- [ ] Chore

## Changelog

### Features

- <!-- Verbo no presente + entrega objetiva -->

## Como Testar

1. Rode `npm run dev` (ou `npm run build && npm run preview` para validar PWA).
2. Abra a aplicação e confira `<!-- comportamento esperado -->`.

## Checklist

- [ ] Build passa (`npm run build`)
- [ ] Lint passa (`npm run lint`)
- [ ] Apenas arquivos do escopo alterados
```
