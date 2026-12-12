# Portfólio Andressa Montenegro | Personal EZBody

Site de apresentação profissional que desenvolvi para a **Andressa Montenegro**, esteticista, técnica de enfermagem e Personal licenciada em EZBody na Baixada Fluminense (RJ).

🔗 **Site no ar:** `https://Andressa-montenegro.vercel.app` *(trocar pelo link do Vercel)*
📄 **Versão em PDF:** `portfolio-andressa-montenegro.pdf`

---

## O desafio

A cliente precisava de uma página para apresentar sua formação, explicar o EZBody (treinamento muscular por eletroestimulação) e levar o visitante direto para o WhatsApp, funcionando bem no celular, que é de onde vêm quase todos os contatos.

## O que eu entreguei

- **Página única e leve**, sem frameworks, em HTML, CSS e JavaScript puro.
- **Galerias de fotos que rolam sozinhas.** A rolagem para quando a pessoa toca ou passa o mouse, dá pra arrastar até a foto desejada e depois volta a rolar. Funciona nos dois sentidos, sem limite nas pontas.
- **Botões de WhatsApp com mensagem pronta**, para o contato começar já com o assunto definido.
- **Linha do tempo da formação**, organizada na ordem que a cliente pediu.
- **Layout responsivo**, pensado primeiro para o celular.
- **Identidade visual da marca**: paleta marsala e branca, tipografia Cormorant Garamond e Jost, e favicon criado a partir da logo.
- **Versão em PDF** do portfólio, com os links clicáveis, para enviar direto pelo WhatsApp.
- **Textos revisados** para que cada seção traga uma informação diferente, sem repetição.
- Respeito a quem prefere **menos animação** no aparelho (`prefers-reduced-motion`) e navegação por teclado nas galerias.

## Tecnologias

| Área | O que usei |
|---|---|
| Estrutura e estilo | HTML5, CSS3 (grid, flexbox, variáveis CSS) |
| Interação | JavaScript puro (`requestAnimationFrame`, Pointer Events, `IntersectionObserver`) |
| Fontes | Google Fonts |
| Hospedagem | Vercel, com deploy automático a cada `git push` |
| PDF | Playwright (Chromium) |

## Como rodar localmente

```bash
git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
cd NOME-DO-REPOSITORIO
```

Abra o `index.html` no navegador. Não precisa instalar nada.

## Como publicar

O projeto é um único `index.html` na raiz. Ao conectar o repositório ao [Vercel](https://vercel.com), o deploy é automático, sem configuração extra.

```bash
git add .
git commit -m "Atualiza portfólio"
git push origin main
```

## Estrutura

```
├── index.html                          # o site completo (estilo e script incluídos)
├── portfolio-andressa-montenegro.pdf   # versão em PDF
└── README.md
```

## Sobre mim

Sou o **Wallace**, desenvolvedor web freelancer. Crio sites profissionais para pequenos negócios do varejo, principalmente boutiques de moda, e aprofundo meus estudos em e-commerce com JavaScript e Supabase.

📩 Quer um site assim para o seu negócio? Me chame no [LinkedIn](https://www.linkedin.com/in/wallace-lopes-dev) ou no Instagram `@SEU-USUARIO`.

---

*Projeto desenvolvido sob encomenda. Textos, fotos e marca pertencem à cliente e são usados aqui com a autorização dela.*
