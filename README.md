# SUNVOID

**O site e o bot de uma comunidade com mais de 1.700 membros no Discord.**

![Painel da equipe: o que os editores enviaram, esperando revisão, e o que já foi aprovado ou rejeitado](telas/01-painel-revisao.webp)

> **Vitrine do projeto.** O código é privado. A plataforma está no ar em **[sunvoid.com.br](https://sunvoid.com.br)**; aqui estão o problema, a solução, as telas e as decisões de arquitetura.

*English summary: SUNVOID is the Brazilian community for Zenless Zone Zero, and this is its platform: agent builds, a tier list with an open scoring formula, team compositions, guides, news, redeem codes, deals, a biweekly tournament, player profiles built from the in-game showcase and Pix donations. Sign-in is Discord-only, and the site and the Discord server work as one (roles, announcements, news import, build reviews, support tickets). Next.js, Neon Postgres, Better Auth, Cloudflare R2, Vercel.*

## O problema
SUNVOID nasceu como servidor no Discord, no lançamento do jogo, e ganhou um site que era só uma ferramenta de builds. A equipe editava tudo direto no console do banco de dados, sem painel, sem revisão e sem histórico. Notícias, cargos e avisos viviam no Discord, separados do site.

## A solução
Uma plataforma completa, com um painel para a equipe e o Discord como parte do produto:

- **Painel com revisão:** quem edita envia a mudança, quem revisa vê como vai ficar, ajusta e aprova, ou devolve com o motivo. O que um editor envia só entra no site depois de aprovado.
- **Pessoas e papéis:** comunidade, editor, revisor e administrador. Cada um vê e faz só o que o seu papel permite.
- **Missões e histórico:** a equipe marca o que precisa de atenção, alguém assume e conclui. Toda alteração guarda quem fez e quando.
- **Ofertas:** jogos grátis e promoções de verdade, também de hardware. Os grátis da Epic e as promoções grandes da Steam chegam sozinhos, e quem quiser recebe um resumo semanal por e-mail.
- **Apoio com Pix:** quem apoia entra com o Discord, paga o Pix e recebe o cargo de apoiador na hora, com agradecimento automático.
- **Sunvoid Cup:** a competição da comunidade, a cada 14 dias. A inscrição é pelo site, a liga sai do custo das equipes, para cada um disputar com contas parecidas com a sua, e o ranking é ao vivo. Os títulos chegam sozinhos no Discord.
- **Builds e tier list:** as recomendações da equipe para cada personagem, e uma nota de 0 a 100 com o cálculo aberto. A equipe vê a prévia ao vivo e só então publica.
- **Times, guias e notícias:** composições com substitutos para cada vaga, guias escritos num editor visual, códigos de resgate e as notícias oficiais, junto com os vídeos dos criadores parceiros.
- **O perfil do jogador:** pelo UID do jogo, a vitrine de agentes vira imagem pronta para compartilhar, ao lado das builds curtidas e da ficha de cada um na comunidade: chegada, selos, ajudas dadas e o histórico no Cup.
- **Ajuda entre jogadores:** no Discord, um comando mostra a build de quem pede ajuda, direto da vitrine do jogo. Quem ajuda ganha pontos e concorre a Mentor do Clube.

## Telas
> Telas reais do sistema. No painel, as pessoas e os registros são **fictícios**.

### Pessoas e papéis
O administrador define o papel de cada pessoa num toque.

![Pessoas da equipe com os papéis de editor, revisor e administrador](telas/02-painel-pessoas-e-papeis.webp)

### Início do painel
Os números do conteúdo, as missões abertas e as últimas alterações da equipe.

![Início do painel com indicadores, missões disponíveis e últimas alterações](telas/03-painel-inicio.webp)

### Ofertas
Jogos grátis para resgatar e promoções escolhidas pela equipe, com prazo e preço.

![Ofertas de jogos grátis e promoções](telas/05-ofertas.webp)

### Apoie SUNVOID
O Pix sai do Mercado Pago, e o pagamento é confirmado sozinho. O cargo de apoiador muda conforme o valor acumulado.

![Página de apoio com Pix e os títulos de apoiador](telas/06-apoie.webp)

### No celular
<p>
  <img src="telas/07-celular-revisao.webp" alt="Revisão do painel no celular" width="260">
  &nbsp;
  <img src="telas/08-celular-inicio.webp" alt="Início do painel no celular" width="260">
</p>

## Resultados
- **De 40 minutos ou mais para menos de um minuto:** o tempo que a equipe de oito pessoas leva para montar e publicar uma build, o guia de equipamentos de um personagem, com o novo painel.
- **Nove rotinas automáticas** ligam o site ao Discord: notícias, ofertas, resultados de torneios e acesso editorial dos mentores eleitos.
- **Mais de 1.700 membros** na comunidade do Discord.

## Arquitetura

```mermaid
flowchart LR
  V["Visitante"] --> S["Site (Next.js na Vercel, São Paulo)"]
  E["Equipe"] -->|"login pelo Discord"| P["Painel"]
  P --> DB[("PostgreSQL (Neon)")]
  S --> DB
  P -->|"imagens"| R2["Cloudflare R2"]
  P -->|"anúncios e missões (webhooks)"| D["Servidor no Discord"]
  D -->|"bot lê as notícias"| S
  S -->|"Pix"| MP["Mercado Pago"]
  MP -->|"aviso assinado"| S
  S -->|"cargo de apoiador"| D
```

## Decisões que valem destacar
- **Login só pelo Discord.** A comunidade já vive lá. Quem entra no site já é reconhecido no servidor, então cargos, apoio e permissões andam juntos, sem senha nova para ninguém.
- **Papéis e histórico.** Comunidade, editor, revisor e administrador, cada um com o que pode fazer no painel. Toda alteração fica registrada, com quem fez e quando.
- **O que é publicado é uma foto.** A tier list que o site mostra é a última versão publicada. A equipe mexe à vontade no painel, vê a prévia e o que mudaria, e só então publica.
- **Pagamento confirmado por dois caminhos.** O aviso do Mercado Pago chega assinado e é conferido antes de valer. Ao mesmo tempo, a página consulta o pedido, então o cargo sai mesmo se o aviso atrasar.
- **Conteúdo oficial sem trabalho braçal.** Retratos, vozes, emblemas e ícones vêm das fontes oficiais com um botão no painel, já no tamanho certo. As habilidades chegam em português, com o inglês de referência.
- **Perto de quem usa.** O site roda na região de São Paulo da Vercel, e as imagens ficam no Cloudflare R2.

## Stack
Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · Neon (PostgreSQL) · Drizzle ORM · Better Auth (Discord) · Cloudflare R2 · Tiptap · Mercado Pago (Pix) · Vercel

## Meu papel
Criei SUNVOID no lançamento do jogo. Idealizei, desenhei e desenvolvi a plataforma inteira, da identidade visual à integração com o Discord, e sou o administrador.

---

[Portfólio](https://guilhermetrent.com.br) · [LinkedIn](https://www.linkedin.com/in/guilhermetrent/) · [Outros projetos](https://github.com/guilherme-trent)

<sub>© 2026 Guilherme Trent. Textos, telas e design não podem ser reutilizados sem autorização.</sub>

<sub>Site de fã, sem afiliação com a HoYoverse. Artes e personagens de Zenless Zone Zero são da HoYoverse.</sub>
