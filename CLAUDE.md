# openai-compara

Starter do ChatKit da OpenAI em Next.js: um painel de chat ligado a um workflow do Agent Builder.

## Estrutura
- `app/api/create-session/route.ts`: cria a sessão do ChatKit no servidor (usa `OPENAI_API_KEY`).
- `components/ChatKitPanel.tsx`: integração com `@openai/chatkit-react`. `ErrorOverlay.tsx` mostra os erros.
- `lib/config.ts`: configuração (workflow, prompts iniciais, tema).
- `hooks/useColorScheme.ts`: tema claro/escuro.

## Comandos
- `npm run dev` roda `scripts/dev.mjs`, que **remove `OPENAI_API_KEY` do ambiente do processo** antes do `next dev` para que o Next leia a chave do `.env.local`. Não "corrija" isso.
- `npm run build` / `npm run lint`

## Ambiente
`OPENAI_API_KEY`, `NEXT_PUBLIC_CHATKIT_WORKFLOW_ID`.

## Notas
- O README.md está em UTF-16. Converta para UTF-8 se for editá-lo.
