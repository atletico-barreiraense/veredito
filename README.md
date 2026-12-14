# Veredito · o tribunal dos amigos

Jogo de tribunal online para 4 a 16 pessoas, cada uma no próprio celular. Quem cria a sala manda o link no grupo; cada amigo recebe em segredo seu papel (juiz, promotor, defensor, réu, testemunha, perito ou jurado) e o grupo encena o julgamento até o voto secreto e a sentença.

Tudo roda de graça:

| Parte | Onde roda |
|---|---|
| Site (`index.html`) | **GitHub Pages** |
| Salas ao vivo | **Firebase Firestore** + login anônimo (plano gratuito Spark) |

Ninguém precisa criar conta: o Firebase dá a cada aparelho um login anônimo automático.

---

## 1. Criar o projeto no Firebase (uma vez, uns 10 minutos)

1. Entre em https://console.firebase.google.com → **Criar projeto** → nome `veredito` (o Google Analytics pode ficar desativado).
2. Menu **Criação → Authentication → Vamos começar** → aba **Método de login** → **Anônimo** → ative e **Salvar**.
3. Menu **Criação → Firestore Database → Criar banco de dados** → local **southamerica-east1 (São Paulo)** → **modo de produção**.
4. Na aba **Regras** do Firestore, apague tudo, cole o conteúdo do arquivo [`firestore.rules`](firestore.rules) e clique em **Publicar**.
5. **Engrenagem → Configurações do projeto → Geral → Seus apps → ícone `</>` (Web)** → dê um nome e clique em **Registrar app** (não precisa marcar Firebase Hosting).
6. Copie os valores de `firebaseConfig` que aparecem para o arquivo [`firebase-config.js`](firebase-config.js). Esses valores são públicos: podem ir para o GitHub.

## 2. Publicar no GitHub Pages

1. Em https://github.com clique em **+ → New repository** → nome `veredito` → **Public** → **Create repository**.
2. Na página do repositório vazio, clique em **uploading an existing file** e arraste **todos os arquivos desta pasta**: `index.html`, `firebase-config.js`, `firestore.rules`, `firebase.json`, `README.md` e `.gitignore`. Clique em **Commit changes**.
   (O `.gitignore` é um arquivo oculto: se o Windows não mostrar, tudo bem, ele não é essencial.)
3. Vá em **Settings → Pages** → *Source*: **Deploy from a branch** → branch **main**, pasta **/ (root)** → **Save**.
4. Em 1 ou 2 minutos o jogo estará em `https://SEU-USUARIO.github.io/veredito/`.

Nenhum arquivo desta pasta tem senha: pode enviar tudo pelo navegador sem medo.

## 3. Proteger a chave (recomendado, 2 minutos)

A chave do Firebase é pública, mas dá para fazer ela funcionar só no seu site:
Google Cloud Console (https://console.cloud.google.com) → escolha o projeto `veredito` → **APIs e serviços → Credenciais** → clique na chave **Browser key** → **Referenciadores HTTP** → adicione `SEU-USUARIO.github.io/*` e `localhost/*` → **Salvar**.

## Para atualizar o jogo depois

No repositório do GitHub, clique no arquivo → ícone de lápis (ou **Add file → Upload files** para substituir) → **Commit changes**. O site atualiza em 1 ou 2 minutos (às vezes é preciso recarregar a página no celular).

## Bom saber

- **Custos:** uma partida de 8 pessoas por 1 hora usa algo como 6 mil leituras e 800 gravações. O plano gratuito permite 50 mil leituras e 20 mil gravações por dia, ou seja, umas 8 horas de jogo por dia. Se um dia passar disso, o Firebase só pausa até o dia seguinte; no plano Spark nunca há cobrança.
- **Anfitrião:** quem cria a sala deve manter o jogo aberto durante a partida: é o aparelho dele que guarda os segredos e conta os votos. Se fechar sem querer, é só abrir o site de novo no mesmo celular e navegador.
- **Segurança:** só o anfitrião altera a sala; cada jogador só grava a própria presença; fichas e votos vão cifrados; ninguém consegue listar as salas existentes.
- **Teste sem Firebase:** abrindo `index.html` por um servidor local (`localhost`) com o `firebase-config.js` vazio, o jogo funciona entre abas do mesmo navegador, para experimentar.
