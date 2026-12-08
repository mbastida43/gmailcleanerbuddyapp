# Roteiro do vídeo — verificação OAuth (`gmail.modify`)

Vídeo para a **Central de verificação** do Google Auth Platform (Fase 1 do
[checklist](checklist-publicacao.md)). Quem assiste é um revisor do Google, em inglês.

## Antes de gravar

1. **App em inglês:** no seletor de idioma da tela inicial, escolha **English**.
2. **Conta de teste** com e-mails de vários remetentes, cadastrada em *Test users*
   (ex.: `marlon.bastida.nuvem1@gmail.com`). Não use a conta pessoal: o ranking mostra remetentes.
3. **Revogar o acesso anterior**, senão a tela de consentimento não aparece:
   app → **Sign out**, e em `myaccount.google.com/permissions` (logado na conta de teste)
   remova o *Inbox Cleaner Buddy*.
4. Celular: modo não perturbe, brilho alto, gravador de tela nativo (sem cortes).
5. Escolha um remetente "descartável" com poucos e-mails para limpar no vídeo.

## Cena 1 — computador (≈30 s)

Grave a tela do PC (Win+Alt+R ou OBS):

1. `console.cloud.google.com/auth/clients?project=gmail-cleaner-buddy-500300` → mostre o
   **client ID** `509052485005-j2gsd3pf…` e o client Android.
2. Abra `/auth/scopes` e mostre o `gmail.modify` em *Seus escopos restritos*.

Serve para o revisor ligar o vídeo ao projeto: no app Android não existe barra de endereço
mostrando o client ID na tela de consentimento.

## Cena 2 — celular, um take só, sem cortes (≈2–3 min)

| # | Ação | O que tem que aparecer |
|---|---|---|
| 1 | Abrir o **Inbox Cleaner Buddy** a partir do ícone | Nome e ícone do app |
| 2 | Tela inicial, parar 3 s | Texto *"Authorize access to your Gmail account…"* |
| 3 | Tocar **Sign in with Google**, escolher a conta de teste | Seletor de conta do Google |
| 4 | Aviso "Google hasn't verified this app" → **Continue** | Normal em modo *Testing* |
| 5 | **Tela de consentimento: parar 5 s, rolar até o fim** | Nome do app + a permissão *"Read, compose, and send emails from your Gmail account"* (texto do Google para `gmail.modify`) |
| 6 | Marcar a permissão (se houver caixa) → **Continue** | — |
| 7 | Esperar a análise terminar | *"Analyzing your mailbox..."* → *"Analysis complete!"* |
| 8 | Mostrar o ranking e os números do topo | Remetentes + contagem de e-mails (só cabeçalho *From*, nunca assunto ou corpo) |
| 9 | Tocar **Clean** num remetente | Confirmação *"Move emails from … to the trash?"* |
| 10 | Confirmar | *"N emails moved to the trash"* |
| 11 | Abrir o **app Gmail** → **Lixeira** | Os e-mails daquele remetente na lixeira (recuperáveis 30 dias) |
| 12 | Voltar ao app → **Sign out** | Volta à tela inicial (cache local apagado) |

## Narração ou legendas (inglês)

Pode narrar ou pôr legenda; não é obrigatório, mas ajuda. Frases curtas, na ordem:

1. "This is Inbox Cleaner Buddy, OAuth client ID 509052485005-j2gsd3pf…, project gmail-cleaner-buddy."
2. "The user signs in with Google and grants the gmail.modify scope on the consent screen."
3. "The app reads only the From header and size of each message to rank senders. It never reads subjects or bodies."
4. "When the user confirms, the app moves that sender's messages to Trash. Nothing is permanently deleted."
5. "Everything runs on the device. No server receives Gmail data. Signing out deletes the local cache."

## Publicar

- YouTube → **Não listado** (não privado: o revisor precisa abrir sem login).
- Título: `Inbox Cleaner Buddy – OAuth gmail.modify demo`.
- Colar o link na Central de verificação junto com a
  [justificativa](oauth-justificativa-gmail-modify.md).

## Motivos comuns de reprovação

- Tela de consentimento cortada ou passada rápido demais (cena 2, item 5).
- Vídeo com cortes entre o login e o uso do escopo.
- Não mostrar a funcionalidade que **modifica** (mover para a lixeira): sem isso o Google
  pergunta por que não basta `gmail.readonly`.
- App em português: o revisor pode pedir de novo em inglês.
