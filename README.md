# ClimaGyn Runner

Jogo runner 3D com temática de natureza, parte do ecossistema ClimaGyn (ConectaGyn). Usa o Gemini para gerar conteúdo e o Firebase para dados do jogo.

Demo: https://climagyn-runner.vercel.app

## Stack

React 19 · Vite · Three.js (`@react-three/fiber`) · Zustand · Firebase (Firestore) · Gemini (`@google/genai`)

## Como rodar

Pré-requisito: Node 20+.

```bash
npm ci
cp .env.example .env.local   # preencha GEMINI_API_KEY
npm run dev
```

| Comando | O que faz |
|---|---|
| `npm run dev` | servidor de desenvolvimento |
| `npm run lint` | checagem de tipos (`tsc --noEmit`) |
| `npm run build` | build de produção em `dist/` |

## Estrutura

```
components/   System (áudio), UI (HUD), World (cenário, jogador, fases)
services/     integração com o Gemini
firebase.ts   inicialização do Firebase; regras em firestore.rules
store.ts      estado do jogo (Zustand)
```

## Contribuindo

Veja [CONTRIBUTING.md](CONTRIBUTING.md).
\n## Licença\n\n[MIT](LICENSE) © ConectaGyn\n
---
ConectaGyn
