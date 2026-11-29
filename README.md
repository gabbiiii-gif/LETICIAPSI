# Letícia Pais — Psicóloga

Site institucional da psicóloga **Letícia Pais** (CRP 10/11502), especializada em Terapia Cognitivo-Comportamental (TCC). Apresenta a profissional, as áreas de atuação e as modalidades de atendimento, publica artigos no blog e leva o visitante direto para o agendamento pelo WhatsApp.

**No ar:** https://www.leticiapaispsi.com.br

![React](https://img.shields.io/badge/React_18-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite_7-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white)

## O que o site tem

| Seção | Conteúdo |
|---|---|
| Sobre | apresentação da profissional e da abordagem |
| Como posso te ajudar | regulação emocional, neurodivergência feminina, autoestima e autoconhecimento, relacionamentos saudáveis, ansiedade e sobrecarga |
| Modalidades | terapia individual e em grupo, presencial em Altamira/PA ou online |
| Blog | artigos sobre psicologia, bem-estar e TCC, com página própria para cada post |
| Perguntas frequentes | dúvidas comuns sobre o processo terapêutico |
| Contato | formulário que abre a conversa no WhatsApp |

## Destaques técnicos

- SPA em React 18 com as rotas `/`, `/blog` e `/blog/:postId` (React Router).
- SEO por página com `react-helmet`. No build, `tools/generate-llms.js` lê essas tags e gera o `public/llms.txt`.
- Tema claro e escuro, guardado no navegador do visitante.
- Animações com Framer Motion e componentes acessíveis do shadcn/ui (Radix).
- Sem backend: os posts do blog ficam no próprio código.
- Base gerada no Hostinger Horizons e mantida como projeto Vite. Os plugins do editor visual (`plugins/`) só rodam em desenvolvimento.

## Rodar localmente

Requer Node.js 22 (veja `.nvmrc`).

```bash
npm install
npm run dev       # http://localhost:3000
npm run build     # gera o llms.txt e o build em dist/
npm run preview   # serve o build em http://localhost:3000
npm run lint
```

## Estrutura

```
src/
  components/   seções da página inicial (Hero, About, Services, BlogSection, FAQ, Contact...)
  pages/        Home, Blog e BlogPost
  lib/          blogData.jsx (posts do blog) e utilitários
  context/      ThemeContext (tema claro/escuro)
tools/          generate-llms.js
plugins/        plugins do editor visual (só em desenvolvimento)
```

## Publicar um post

Acrescente um post ao array de `src/lib/blogData.jsx`, no mesmo formato dos que já existem. A listagem do blog e a página do post se atualizam sozinhas no próximo build.

## Contato profissional

- Instagram: [@psi.leticiapais](https://instagram.com/psi.leticiapais)
- WhatsApp: (93) 99171-0671
- E-mail: psileticiapais@gmail.com
- Atendimento: Djalma Dutra, Centro — Altamira/PA

---

Desenvolvido por [Gabriel Reis](https://github.com/gabbiiii-gif) · [Moriv Systems](https://morivsystems.com.br)
