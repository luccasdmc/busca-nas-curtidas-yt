# Busca nas Curtidas

Pesquise por título ou canal nos vídeos que você marcou com "Gostei" no YouTube. É uma página estática que roda no navegador do iPhone, Android, Windows, Mac e Linux.

- Login com o Google, acesso somente de leitura
- A lista fica no próprio aparelho e expira em 30 dias
- Busca que ignora acentos e aceita várias palavras

## Publicar a sua cópia

### 1. GitHub Pages

1. Crie um repositório **público** chamado `busca-nas-curtidas`.
2. Em **Add file > Upload files**, envie `index.html`, `config.js`, `privacy.html`, `README.md` e `LICENSE`.
3. Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em alguns minutos o endereço será `https://SEU-USUARIO.github.io/busca-nas-curtidas/`.

### 2. Credencial no Google Cloud

Os nomes dos menus podem mudar um pouco conforme o idioma e as atualizações do console.

1. Acesse [console.cloud.google.com](https://console.cloud.google.com) e crie um projeto.
2. Em **APIs e serviços > Biblioteca**, ative a **YouTube Data API v3**.
3. Abra **Google Auth Platform** e clique em **Começar**. Nome do app: `Busca nas Curtidas` (evite a palavra "YouTube" no nome). Público: **Externo**.
4. Em **Acesso a dados**, adicione o escopo `https://www.googleapis.com/auth/youtube.readonly`.
5. Em **Público-alvo**, adicione como **usuários de teste** os e-mails de quem vai usar, incluindo o seu.
6. Em **Clientes**, crie um cliente do tipo **Aplicativo da Web**. Em **Origens JavaScript autorizadas**, coloque `https://SEU-USUARIO.github.io` (sem barra no final e sem o nome do repositório).
7. Copie o **ID do cliente**.

### 3. Ligar as duas pontas

1. No GitHub, abra `config.js`, clique no lápis, cole o ID do cliente e salve.
2. Em `privacy.html`, troque `SEU-EMAIL-DE-CONTATO` por um e-mail de contato.
3. Abra o endereço da página e entre com o Google.

## Limites

| Situação | O que acontece |
|---|---|
| App em teste | Só entram os e-mails cadastrados, até 100 |
| App publicado sem verificação | Qualquer conta vê um aviso de "app não verificado"; teto de 100 usuários novos |
| App verificado pelo Google | Sem o aviso e sem o teto |
| Tamanho da lista | Espera-se alcançar as 5.000 curtidas mais recentes |
| Cota da API | 10.000 unidades por dia por projeto no padrão; cada 50 vídeos gastam 1 |

Para abrir ao público geral, publique o app e envie a verificação do escopo sensível. O Google pede página inicial, política de privacidade, domínio comprovado, justificativa do escopo e um vídeo de demonstração.

## Problemas comuns

- **`origin_mismatch`:** a origem cadastrada difere do endereço da página. A mudança pode levar alguns minutos para valer.
- **`access_denied`:** o e-mail ficou de fora dos usuários de teste.
- **Janela de login não abre:** use Safari, Chrome, Edge ou Firefox e libere pop-ups.
- **`accessNotConfigured`:** a YouTube Data API v3 está desativada no projeto.

## Licença

MIT.
