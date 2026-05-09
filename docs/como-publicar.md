# Como publicar o site Sincronfy
**3 caminhos · do mais rápido ao mais profissional**

O arquivo `sincronfy.html` já está pronto e roda como qualquer página web. Você só precisa colocar ele em algum servidor para que tenha um endereço (URL) na internet. Abaixo, três opções — escolha conforme sua pressa e seu orçamento.

---

## ⚡ OPÇÃO 1 — Vercel (RECOMENDADA · grátis · 3 minutos)

**Por que escolher:** site super rápido, SSL automático (cadeado verde), domínio grátis tipo `sincronfy.vercel.app`, e dá pra plugar seu domínio próprio (`sincronfy.com.br`) depois. Esta é a forma mais profissional e simples.

### Passo a passo

1. **Crie uma conta** em https://vercel.com (use o login do Google ou GitHub).
2. **Renomeie o arquivo** `sincronfy.html` para `index.html` (importante: o navegador procura por esse nome por padrão).
3. **Crie uma pasta** no seu computador chamada `sincronfy-site` e coloque o `index.html` dentro.
4. Na Vercel, clique em **"Add New… → Project"**.
5. Clique em **"Deploy from local"** ou arraste a pasta direto na tela de upload.
6. Clique em **Deploy**. Em ~30 segundos seu site está no ar.
7. A Vercel te dá uma URL automática (ex.: `sincronfy-abc123.vercel.app`). Copie essa URL — é o seu site.

### Conectar o domínio próprio (`sincronfy.com.br`)

1. Compre o domínio no **Registro.br** (sufixo `.com.br`) ou na **GoDaddy/Namecheap** (`.com`). Custa R$ 40–80/ano.
2. Na Vercel, vá em **Project → Settings → Domains**.
3. Adicione `sincronfy.com.br`. A Vercel mostra 2 registros DNS (tipo A e CNAME).
4. Entre no painel do **Registro.br** e cole esses registros DNS no seu domínio.
5. Espere 5 min – 24h para propagar. Pronto: seu site responde em `sincronfy.com.br` com SSL grátis.

---

## 🟢 OPÇÃO 2 — Netlify (grátis · arrastar e soltar · 1 minuto)

Mais simples ainda que a Vercel. Ideal se você quer publicar AGORA e ajustar depois.

### Passo a passo

1. Acesse https://app.netlify.com/drop (não precisa nem criar conta no início).
2. **Arraste o arquivo** `sincronfy.html` (ou a pasta toda) direto pra tela do navegador.
3. O site fica online em ~10 segundos com uma URL tipo `gracious-tesla-abc.netlify.app`.
4. Para customizar: crie a conta grátis, vá em **Site settings → Change site name** e escolha algo como `sincronfy.netlify.app`.
5. Para conectar domínio próprio: **Domain management → Add custom domain**, e configure DNS igual à opção Vercel.

---

## 🟦 OPÇÃO 3 — Wix (você já tem conta)

Como você já está logado no Wix, dá pra usar o site lá. **Atenção:** o Wix é um construtor visual e não foi feito pra rodar HTML completo, então o resultado fica abaixo das opções 1 e 2. Use só se for obrigatório ficar no Wix.

### Caminho A — Embed HTML (rápido, mas com limitações)

1. No Wix, abra/crie um site.
2. Entre no **Wix Editor**.
3. Clique em **"+ Adicionar"** (ícone de mais) → **"Incorporar"** (ou Embed) → **"Incorporar HTML"** (Embed HTML).
4. Cole o conteúdo do arquivo `sincronfy.html` no campo **"Adicionar seu código"** e clique em **Atualizar**.
5. Redimensione o widget para ocupar a página inteira.
6. Clique em **Publicar** (canto superior direito).
7. Pronto — seu site fica em `usuario.wixsite.com/nome-do-site`.

⚠️ **Limitação:** o widget de embed do Wix tem altura limitada. Funciona, mas pode ficar com scroll dentro de scroll em alguns navegadores.

### Caminho B — Wix Studio + código (mais limpo)

1. Use o **Wix Studio** (não o Editor clássico) — ele permite hospedar arquivos estáticos em `/public/`.
2. Em Wix Studio: **Dev Mode → Public & Backend → public/** → arraste o `sincronfy.html`.
3. Acesse `seudominio.wixsite.com/site/sincronfy.html`.

---

## 🟣 OPÇÃO 4 — Hospedagem tradicional (Hostinger, KingHost, Locaweb)

Se você prefere comprar uma hospedagem comum (R$ 9–25/mês):

1. Compre uma **hospedagem compartilhada** + domínio (Hostinger é a mais barata e moderna).
2. Acesse o painel da hospedagem (cPanel).
3. Vá em **Gerenciador de Arquivos → public_html/**.
4. Apague o arquivo padrão (geralmente `index.html` ou `default.html`).
5. Faça **upload** do `sincronfy.html` e renomeie para `index.html`.
6. Ative o **SSL grátis** no cPanel (botão "Let's Encrypt") — isso ativa o cadeado verde.
7. Pronto — seu site responde em `seudominio.com.br`.

---

## 📋 CHECKLIST ANTES DE PUBLICAR

Antes de divulgar nas redes, confira:

- [ ] **Telefone correto:** (61) 99428-9091 ✅
- [ ] **Email correto:** sincronfy@gmail.com ✅
- [ ] **Endereço:** Setor Bancário Sul · Asa Sul · Brasília – DF ✅
- [ ] **CNPJ:** se preferir não exibir, já está fora; quando tiver, podemos adicionar
- [ ] **Links das redes sociais:** atualmente apontam para `#` — substitua pelos URLs reais (Instagram, LinkedIn) antes de publicar
- [ ] **Logos dos clientes:** os nomes "Aurora Group / Vortex Lab / etc" são fictícios — troque pelos clientes reais ou peça pra eu remover
- [ ] **Depoimentos:** mesma coisa, são placeholders. Substitua pelos reais.
- [ ] **CNPJ:** se quiser exibir no rodapé, me avise que adiciono
- [ ] **Política de Privacidade e Termos:** crie e linke (importante por LGPD)
- [ ] **Pixel do Facebook / Google Analytics:** se quiser rastrear visitantes, adicione antes de publicar

---

## 🎯 MINHA RECOMENDAÇÃO

**Para você publicar HOJE:** vai de **Vercel** (Opção 1) com domínio `sincronfy.vercel.app` por 1 semana enquanto compra o `.com.br`. Custo zero, profissionalismo máximo, SSL automático, super rápido.

**Depois:** compre `sincronfy.com.br` no Registro.br (~R$ 40/ano) e conecte na Vercel. Em 1h você tem o domínio próprio rodando com cadeado verde.

Posso te ajudar com qualquer um desses passos — se travar em algum, me chama.
