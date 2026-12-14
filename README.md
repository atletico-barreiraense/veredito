# Veredito · o tribunal dos amigos

Tribunal online para resolver casos reais entre amigos, de 4 a 16 pessoas, cada uma no próprio celular. Alguém abre o caso (quem acusa, quem é acusado, uma ou mais pessoas, e o que aconteceu), cada um recebe um papel, acusação e defesa mostram provas (prints e fotos), e todos menos os acusados votam em segredo. Cada acusado recebe o próprio veredito; o juiz define a pena. Não há pontuação: o app só ajuda o grupo a decidir.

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

A chave do Firebase é pública, mas dá para fazer ela funcionar só no seu site. Isso fica no Google Cloud, não no Firebase:

1. Abra https://console.cloud.google.com/apis/credentials?project=veredito-7d1b0 (entre com a mesma conta Google do Firebase).
2. Em **Chaves de API**, clique no nome **Browser key (auto created by Firebase)**.
3. Em **Restrições de aplicativo**, marque **Sites**.
4. Clique em **Adicionar** e digite `SEU-USUARIO.github.io/*` (troque pelo seu usuário do GitHub). Adicione também `veredito-7d1b0.firebaseapp.com/*`.
5. Deixe **Restrições de API** como está e clique em **Salvar**. Leva uns 5 minutos para valer.

## Para atualizar o jogo depois

No repositório do GitHub, clique no arquivo → ícone de lápis (ou **Add file → Upload files** para substituir) → **Commit changes**. O site atualiza em 1 ou 2 minutos (às vezes é preciso recarregar a página no celular).

## Bom saber

- **Custos:** um julgamento de 8 pessoas por 1 hora usa algo como 6 mil leituras e 800 gravações. O plano gratuito permite 50 mil leituras e 20 mil gravações por dia, ou seja, umas 8 horas de uso por dia. Se um dia passar disso, o Firebase só pausa até o dia seguinte; no plano Spark nunca há cobrança.
- **Fotos das provas:** são reduzidas no próprio celular (no máximo uns 280 KB cada) antes de ir para o Firestore, que tem 1 GB grátis. Cada lado pode mostrar até 12 provas por caso.
- **Anfitrião:** quem cria a sala deve manter o site aberto durante o julgamento: é o aparelho dele que conta os votos. Se fechar sem querer, é só abrir o site de novo no mesmo celular e navegador.
- **Segurança:** só o anfitrião altera a sala; cada pessoa só grava a própria presença; os votos vão cifrados; as fotos das provas não podem ser alteradas nem apagadas depois de enviadas; ninguém consegue listar as salas existentes.
- **Atualizou as regras?** Sempre que o arquivo `firestore.rules` mudar, cole de novo na aba **Regras** do Firestore e clique em **Publicar**.
- **Teste sem Firebase:** abrindo `index.html` por um servidor local (`localhost`) com o `firebase-config.js` vazio, o jogo funciona entre abas do mesmo navegador, para experimentar.
