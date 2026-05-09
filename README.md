# Sincronfy — Site Institucional

> Tecnologia e Gestão Inteligente para Empresas do Futuro.

Site institucional da **Sincronfy**, especializada em tecnologia, consultoria estratégica e gestão empresarial inteligente. Single-page application em HTML/CSS/JS puro, sem build step, com dashboard interativo, gráficos animados e design premium inspirado em Stripe, Vercel e Linear.

---

## Stack

- **HTML5** + **CSS3** (variáveis CSS, glassmorphism, gradientes)
- **JavaScript** vanilla (IntersectionObserver, animação de contadores, máscaras)
- **Chart.js** (via CDN) para gráficos do dashboard
- **Google Fonts** — Inter, Space Grotesk, JetBrains Mono
- Sem dependências de build · sem framework · sem package.json

## Estrutura

\`\`\`
sincronfy-site/
├── index.html
├── README.md
├── LICENSE
├── .gitignore
├── .github/workflows/deploy.yml
└── docs/
    ├── instagram-posts.md
    └── como-publicar.md
\`\`\`

## Rodando localmente

Abra o \`index.html\` direto no navegador, ou rode um servidor local:

\`\`\`bash
python3 -m http.server 8080
# ou
npx serve .
\`\`\`

## Publicando

Veja o guia completo em [\`docs/como-publicar.md\`](docs/como-publicar.md).

### Deploy automático no GitHub Pages
Já incluímos o workflow em \`.github/workflows/deploy.yml\`. Após o push, vá em **Settings → Pages → Source: GitHub Actions**. Cada commit em \`main\` re-publica o site.

### Deploy na Vercel
1. https://vercel.com → Import Project → selecione este repo → Deploy.
2. Em Settings → Domains, conecte \`sincronfy.com.br\`.

## Personalização

| O que mudar | Onde |
|---|---|
| Telefone | buscar \`5561994289091\` e \`(61) 99428-9091\` |
| E-mail | buscar \`sincronfy@gmail.com\` |
| Endereço | buscar \`Setor Bancário Sul\` |
| Cor primária | CSS \`--grad-primary\` |
| Serviços / Benefícios / Tecnologias | arrays no \`<script>\` |
| Depoimentos | seção \`#depoimentos\` |

## Marketing

- \`docs/instagram-posts.md\` — 6 posts prontos com legendas, roteiros e hashtags
- \`docs/como-publicar.md\` — guia passo a passo para publicar

## Contato

- 📞 +55 (61) 99428-9091
- ✉️ sincronfy@gmail.com
- 📍 Setor Bancário Sul · Asa Sul · Brasília – DF

## Licença

MIT — veja [\`LICENSE\`](LICENSE).
