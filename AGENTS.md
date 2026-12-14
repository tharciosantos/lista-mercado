# AGENTS.md — PWA Lista de Mercado

## Visão Geral

- PWA offline-first de lista de compras em React 19, Vite 7, Tailwind CSS 3, `vite-plugin-pwa`, `lucide-react` e ESLint 9.
- Recursos centrais: funcionamento offline (service worker/PWA + persistência local), categorização automática de itens e exportação para WhatsApp.
- Componentes principais em `src/components/` (`Header.jsx`, `Controls.jsx`, `ItemRow.jsx`) e entrada em `src/App.jsx`.
- Sem suíte de testes automatizados configurada atualmente.

## Comandos de Validação

Rodar antes de commitar/abrir PR:

```bash
npm run lint    # ESLint (flat config)
npm run build   # Build de produção (Vite + PWA)
```

- Dev: `npm run dev` | Preview do build PWA: `npm run preview`.

## Guardrails Críticos

- **Offline-first / PWA:** preservar configuração do `vite-plugin-pwa`, manifesto e comportamento offline ao alterar build ou assets.
- **Escopo & Config:** não alterar configs (Vite, Tailwind, ESLint) nem instalar/atualizar dependências sem autorização.
- **Git:** nunca commitar direto na `main` nem usar `--force`; manter diffs pequenos e sem `console.log` temporário.

## Referências Sob Demanda

Leia apenas quando a tarefa exigir:

- Visão do produto e funcionalidades: `README.md`
- Fluxo Git, Conventional Commits e template de PR: `.agents/skills/git-pr-workflow/SKILL.md`
