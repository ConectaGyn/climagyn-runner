# Contribuindo com o ClimaGyn Runner

Este repositório segue o padrão da organização ConectaGyn (referência: `prototipo-campus`).

## Ambiente

Node 20+.

```bash
npm ci
cp .env.example .env.local   # preencha GEMINI_API_KEY
npm run dev
```

Checagem de tipos: `npm run lint`. Build: `npm run build`.

## Commits e PRs

- Mensagem no formato `tipo: resumo em minúsculas`, curta e no imperativo: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`, `perf`. Ex.: `fix: corrige colisão no labirinto`.
- A `main` é protegida: toda mudança entra por pull request, com o CI passando.
- Um assunto por PR, com descrição de como testar.

## Estilo

- `.editorconfig`: UTF-8, LF, 2 espaços (4 em Python e Kotlin).
- Textos para o usuário em português.

## Segurança

- Nunca commite `.env`, chaves de API ou credenciais. Use `.env.example` para documentar variáveis.
- Dados grandes (datasets brutos, dumps) não vão para o git.
