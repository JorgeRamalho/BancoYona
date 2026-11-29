# Banco Yona

Página de apresentação de um banco digital, para quem quer conhecer a história da marca desde 2019 e reservar um cupom de inauguração.

🌐 **Site:** [https://banco-yona.vercel.app/](https://banco-yona.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/BancoYona](https://github.com/JorgeRamalho/BancoYona)

## Sobre

O Banco Yona é um banco digital lançado em 2019. Esta página conta a jornada da marca — da fundação à pandemia, à superação e à fase atual — e apresenta a identidade visual, os produtos e uma prévia do aplicativo. O cadastro de inauguração acontece no próprio navegador e devolve um cupom personalizado, sem servidor próprio.

## Funcionalidades

- História da marca em linha do tempo: fundação em 2019, pandemia, superação e a fase atual
- Prévia do aplicativo com saldo, atalhos (TED, boleto, cartão e metas) e movimentações de exemplo
- Produtos em destaque: conta, cartão Yona Coral, investimentos simples e clube de experiências
- Identidade visual com a paleta (Azul Yona, Turquesa Digital, Coral Humano e Luz de Lançamento) e as fontes Plus Jakarta Sans e Inter
- Mosaico fotográfico da campanha
- Formulário de inauguração com validação de nome, idade mínima de 18 anos, cidade, telefone, e-mail e endereço, e geração de um cupom no formato `YONA-...`
- Tema claro e escuro, lembrado no navegador e alinhado à preferência do sistema na primeira visita
- Menu que se adapta à tela, barra de progresso da rolagem e animações (parallax, revelação ao rolar, inclinação dos cartões e aura do cursor) que respeitam a opção de reduzir movimento

## Tecnologias

- Next.js 16, com App Router e exportação estática
- React 19
- TypeScript
- CSS, na folha global `styles.css`
- Node.js, para os scripts npm (a publicação usa Node.js 22)
- ESLint, no script `npm run lint`

## Como executar

```bash
git clone https://github.com/JorgeRamalho/BancoYona.git
cd BancoYona
npm install
npm run dev
```

O aplicativo abre em `http://localhost:3000`.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `app/` | Página e layout do Next.js |
| `components/` | Seções da página, cabeçalho, rodapé e formulário |
| `components/effects/` | Progresso da rolagem, parallax, revelação e inclinação |
| `hooks/` | Tema claro/escuro e redução de movimento |
| `styles.css` | Estilos globais |
| `.github/workflows/` | Publicação estática no GitHub Pages |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
