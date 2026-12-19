João Renato — Portfólio

Portfólio interativo em 3D, onde o scroll conduz a câmera por uma história: o meu nome se forma em partículas, um túnel leva até uma espiral de cards com quem eu sou, minha formação, as tecnologias que uso, meus principais projetos e como falar comigo.

🔗 Site no ar: joaorenatodev.vercel.app

<!-- Quando tiver um print ou GIF do site, salve em public/preview.png e tire as marcas de comentário da linha abaixo: ![Prévia do portfólio](public/preview.png) -->

Dica: no celular, deite o aparelho. Os cards aparecem melhor na horizontal.

O que tem no site
Abertura: o nome se forma com milhares de partículas conforme a página rola.
Túnel: molduras que acendem em laranja enquanto a câmera passa, com as tecnologias que uso.
Espiral de cards: sobre mim, formação, o que eu uso (cubos 3D girando), meus 3 principais projetos, conteúdo e contato.
Painel de detalhes: ao clicar em um projeto, abre a descrição completa, as tecnologias e o link (site, GitHub ou vídeo).
Conteúdo em HTML: os textos principais também existem em HTML normal, para buscadores e leitores de tela.
Tecnologias
Next.js e React
TypeScript
Three.js com React Three Fiber
Tailwind CSS
Lenis para o scroll suave
Hospedagem na Vercel
Como rodar

Precisa do Node.js (versão 20 ou mais nova).

bash
npm install
npm run dev

Abra http://localhost:3000. Para testar a versão de produção:

bash
npm run build
npm start
Como o projeto está organizado
src/
  app/              página, layout e estilos globais
  components/
    canvas/         cena 3D: nome em partículas, túnel, espiral de cards e câmera
    ui/             legenda, barra de progresso e painel de detalhes
  data/
    portfolio.ts    todos os textos e cards do site
    socials.ts      e-mail e redes sociais
  lib/
    timeline.ts     roteiro da câmera (o que acontece em cada ponto do scroll)
    cardTexture.ts  desenho dos cards
public/
  logos/            imagens usadas nos cards (capas, ícones, foto)
Como atualizar o conteúdo

Quase tudo se edita sem mexer na cena 3D:

Textos, projetos, formação: src/data/portfolio.ts
E-mail e redes sociais: src/data/socials.ts
Imagens: coloque os arquivos em public/logos/ e ajuste o caminho no arquivo de dados.
Ritmo da animação: src/lib/timeline.ts e a altura da página em src/app/page.tsx.

Cada git push na branch main publica a nova versão automaticamente na Vercel.

Contato
E-mail: joaorenatoneto.dev@gmail.com
LinkedIn: João Renato Neto
Instagram: @neto_odev
TikTok: @netoodev
GitHub: @joaonetttto
