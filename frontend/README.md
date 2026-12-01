# frontend: interface do Tastory

> Responsável: Lara. A interface consome a API pelo contrato, o Swagger (`/docs` e
> [`openapi.json`](../docs/tecnico/openapi.json)), com o guia de uso em [`API.md`](../docs/tecnico/API.md).

React + Vite + TypeScript + Tailwind. As rotas ficam em `src/App.tsx`, e as telas, em `src/pages/`:

- **Antes de entrar:** apresentação (`/bem-vindo`) e login ou cadastro (`/login`). A política de privacidade
  (`/privacidade`) abre para todo mundo.
- **No menu:** Início, Para você (filmes, séries e música, com o **Pede aí** e a **Sessão pipoca**), Diário (abas
  Linha do tempo, Em números e Retrospectiva, em polaroides ou em tabela), Listas, Meu perfil e Comunidade (com a busca
  de pessoas, em `/comunidade/pessoas`).
- **Outras telas:** Busca, página do título (com as resenhas em `/media/:id/resenhas`), do episódio e da faixa, perfil
  de outra pessoa (abas Perfil, Resenhas, Diário e Números), Minha conta (abas Perfil, Privacidade, Serviços e Meus
  dados), O que o Tastory acha do meu gosto (`/meu-gosto`), Minha atividade, Sobre, Como recomendamos e o questionário
  inicial, em seis passos: três de filmes e séries e três de música.
- **Administração:** Painel (taxa de aceitação, satisfação e aceitação por tipo de ponte), Usuários, Catálogo (com
  sincronização e importação do TMDB) e Moderação.
- **Em qualquer tela:** a lupa da Busca, o botão **+ Registrar**, que registra no diário algo visto ou ouvido fora
  do feed, o sino **O que rolou**, com as notificações, e o menu da pessoa (avatar), com atalhos e **Sair**.

![Início do Tastory](screenshots/inicio.png)

## Rodar

Na raiz do repositório:

```bash
./demo.sh --reset   # 1ª vez: recria o banco (catálogo de exemplo, populares do TMDB se houver chave e a vitrine) e sobe tudo
./demo.sh           # nas próximas
```

Ou manualmente: suba a API (`./dev.sh`) e, em outro terminal, `cd frontend && npm install && npm run dev`.
Abra http://localhost:5173.

Testes: `npm test` roda o Vitest (`src/__tests__/`), e `npm run build` confere os tipos e gera a versão de produção.
O CI roda os dois em todo PR.

## Roteiro da demo (≈ 7 min)

Rode `./demo.sh --reset` antes da call. Com a vitrine, a conta **demo** já vem cheia: diário com filmes, séries e
discos, Quero ver, os cinco favoritos e pessoas de exemplo na Comunidade.

1. Abra http://localhost:5173. Quem não entrou vê a **apresentação**: o que é o Tastory, como funciona em quatro
   passos e o aviso de que os registros aparecem na Comunidade.
2. Clique em **Já tenho conta** e entre como **demo** (`demo@tastory.dev` / `demo123`). O **Início** traz a aposta do
   dia, os atalhos do **Pede aí**, da **Sessão pipoca** e do **Meu gosto em uma frase**, os bilhetinhos e convites de
   quem você segue, a **Dobradinha do dia** e o desafio do mês.
3. No **Para você**, cada sugestão vem **explicada** ("Porque você curtiu …"):
   - no **Pede aí**, escreva "algo leve para a Sessão da Tarde": o pedido vira clima, ocasião e tempo, sem IA;
   - ligue a **Sessão pipoca**: só o que cabe na hora do dia e nos serviços que a pessoa assina;
   - **Já vi** em uma sugestão → dê estrelas e escreva uma resenha. O carimbo **Visto!** confirma;
   - **Quero ver** → o título vai para **Listas → Quero ver**;
   - o **✕** no canto do pôster é o **Não me interesso**: tira o título do feed, e o aviso oferece **Desfazer**;
   - em **Música**, os discos chegam ligados ao que a pessoa viu, por pontes como a trilha sonora ou o compositor;
   - **Ver mais sugestões**, no fim da página, traz mais títulos, e **↻ Trocar sugestões** recomeça. Um card só conta
     como exibido depois de 1 segundo na tela.
4. Abra um título: a imagem larga no topo, onde assistir, o trailer, as resenhas em abas e **Títulos parecidos**.
   Em **Compartilhar**, deixe um bilhetinho para alguém que você segue.
5. Abra o **Diário**: a **Linha do tempo**, em polaroides ou em tabela; **Em números**, com o top 10 dos mais amados e
   dos mais odiados e os gráficos, por período (clicar numa barra mostra esses títulos na linha do tempo); e a
   **Retrospectiva**.
6. Abra **Meu perfil** e, pela **Comunidade**, o perfil de outra pessoa: **Vocês combinam** e o que ver ou ouvir
   junto. O sino **O que rolou** mostra quem seguiu, curtiu, comentou ou indicou algo.
7. Use o **+ Registrar**, no topo: busque um título que viu fora do feed e salve. Ele não conta na taxa de
   aceitação, porque não veio de uma sugestão.
8. Pelo avatar, clique em **Sair** e entre como **admin** (`admin@tastory.dev` / `admin123`):
   - **Administração → Painel**: a taxa de aceitação em frases ("De cada 100 sugestões que apareceram, 53 viraram
     Quero ver ou Já vi"), a satisfação e a aceitação dos discos por tipo de ponte;
   - **Usuários**: quem usa o sistema, o que cada pessoa fez e a opção de apagar uma conta;
   - **Catálogo**: busque um filme no TMDB (ex.: *O Agente Secreto*) e clique **+ Importar**;
   - **Moderação**: oculte uma resenha.
9. Para mostrar o *cold start*, crie uma conta nova e clique em **Pular por enquanto** no questionário: o Para você
   mostra **"Em alta agora"**, e a tela nunca fica vazia.
10. Mostre a documentação da API em http://localhost:8000/docs.

| Para você | Página do título |
|---|---|
| ![Para você](screenshots/para-voce.png) | ![Página do título](screenshots/titulo.png) |
| **Comunidade** | **Administração** |
| ![Comunidade](screenshots/comunidade.png) | ![Administração](screenshots/admin.png) |

## Identidade visual

O Tastory é um diário, não um cinema. Desde a entrega final, a base é escura e limpa, inspirada no Letterboxd (PR
[#69](https://github.com/joaolevi/cinematch/pull/69)): pôsteres limpos, ações com ícone e uma cor para cada
significado. A identidade de diário (papel, polaroide, post-it, fita e letra à mão) fica só nos pontos de destaque.
A identidade do MVP, o "diário aconchegante", com papel pautado em tudo, foi substituída.

![Diário com as polaroides](screenshots/diario.png)

![Perfil](screenshots/perfil.png)

### A regra que segura tudo

**Fundo escuro e limpo para o conteúdo; papel, polaroide e post-it só onde merecem destaque.**

- **Moldura:** o cabeçalho e as margens continuam uma folha pautada (`.desk`), e a página escura fica dentro dela,
  como uma pasta. As abas do menu saem da página.
- **Papel:** as janelas do **Já vi** e do **+ Registrar**, o menu da pessoa, o login, o questionário inicial, o
  desafio do mês, "Do meu diário" no Início, o "Vocês combinam" no perfil, a Retrospectiva, o "O que o Tastory acha do
  meu gosto", as páginas Sobre, Como recomendamos e Privacidade e os resumos da Administração.
- **Cartões escuros** para telas de ajuste, como Minha conta, e para fichas.
- **Polaroide para o que a pessoa viu ou ouviu:** o diário, "Do meu diário" no Início, os favoritos do perfil e o que
  ela marca no questionário. A fita fica para os favoritos, a Retrospectiva e o status na página do título. Sugestões,
  busca, fileiras e listas usam pôster limpo: ao passar o mouse ou focar, ele mostra quem fez, os gêneros, a duração e
  o que a pessoa marcou.
- **Apresentação:** começa na folha de papel e termina num corte em diagonal para o fundo escuro.

As telas usam a largura toda. A grade de pôsteres é `MEDIA_GRID`, em `src/ui.ts`: de 3 colunas no celular a 10 nas
telas muito largas. O diário usa a `DIARY_GRID`, mais densa.

### Cores

Os tokens ficam em `src/index.css`, no bloco `@theme`, e viram classes do Tailwind (`bg-coral`, `text-sage`...).

| Token | Cor | Uso |
|---|---|---|
| `bg` | `#17110f` | Fundo da página e texto sobre botões coloridos |
| `surface`, `surface-2` | `#231a17`, `#2e2320` | Cards e campos |
| `line` | `#3d302b` | Bordas e divisórias |
| `cream` | `#f5ebe0` | Texto principal no escuro |
| `muted` | `#b5a495` | Texto de apoio |
| `accent` (= `amber`) | `#f2b33d` | Marca e ações de registrar: botões **Já vi** e **+ Registrar**, estrelas e nota |
| `coral` | `#e8735a` | **Quero ver** e a etiqueta da lista Quero ver |
| `sage` | `#7fa58b` | Apoio |
| `movie`, `series`, `album` | `#8fb3c9`, `#c2a8e6`, `#8fc09d` | Tipo de mídia: azul para filme, lilás para série e verde para álbum |
| papel | `#f1e6d6` | Folhas pautadas; a tinta é `#2b211c` e a tinta vermelha, `#b9452f` |

Regras:

- Uma cor, um significado: âmbar é registrar e nota, coral é Quero ver, e os tipos de mídia têm cores próprias, que
  não se confundem com as ações.
- Cada tipo de mídia tem uma cor fixa, em `MEDIA_STYLE` (`src/format.ts`), que vem do tema. Sobre o papel, as cores
  dos tipos e o âmbar escurecem sozinhas, para manter o contraste (`.paper` em `src/index.css`).
- Cada gênero tem uma cor fixa, calculada pelo nome (`colorFor` em `src/format.ts`). Use o `GenreChip`.
- Cada aba de fichário tem a sua cor, pela posição (`tabColor` em `src/ui.ts`).
- Nos gráficos, só a maior barra ganha cor; as outras ficam em `#76655b`. As cores foram testadas para
  daltonismo e contraste contra o fundo dos cards.
- Texto vai em `cream`, `muted` ou nos tons `stone-*` do Tailwind. Não use `slate-*`, que é frio.

### Fontes

- **Fraunces** (serifada, arredondada) nos títulos `h1`, no "Tast" do logo e nos números grandes: `font-display`.
- **Caveat** (letra à mão): o "ory" do logo, os subtítulos das páginas ("a história do meu gosto", "sempre com o
  porquê"), os títulos laterais e dos destaques (**Sessão pipoca**, **Pede aí**, **O que rolou**), legendas das
  polaroides, post-its e recados de telas vazias: `font-hand`. Títulos laterais vão à mão, não em versalete.
- **Nunito** no resto. As três vêm do Google Fonts, carregadas em `index.html`.

O logo junta as duas primeiras: "Tast" impresso e "ory" escrito à mão, com a mesma altura de letra e a mesma linha
de base. O gosto vira uma história que a pessoa escreve. Sobre fundo escuro, o "ory" fica num recorte de papel.

### Elementos

| Elemento | Onde | No código |
|---|---|---|
| Marcador de página desenhado à mão | Logo, favicon e prévia do link | `Logo` em `Layout.tsx`, `public/og.jpg` |
| Abas de fichário coloridas | Menu, abas do Diário, Administração, login | classe `.nb-tab`, `tabColor` |
| Folha pautada com margem | Os pontos de papel da lista acima | classes `.paper`, `.ruled` |
| Marca-texto | Palavras importantes, como na frase do gosto | classe `.marker` |
| Polaroide com legenda à mão | O que a pessoa viu ou ouviu; com fita só nos destaques | `Polaroid` (`tape`), `polaroid` no `MediaCard` |
| Ícones das ações | O olho do **Já vi**, o marcador do **Quero ver**, o play do **Estou assistindo** e o x do **Não me interesso**; cheio quando a ação já foi feita | `ActionIcon` |
| Imagem larga no topo | Página do título, com o pôster por cima | `backdrop_url` da mídia, em `MediaPage.tsx` |
| Post-its | Recados dos bilhetinhos, Resenhas mais curtidas na Comunidade, Retrospectiva, Administração e avisos | classes `.postit`, `.toast-note`, `Toast` |
| Fitas coloridas para escolher | Questionário inicial e janela do **Já vi** | classe `.tape-chip` |
| Etiqueta da lista Quero ver | Quando o nome da lista aparece no meio de uma frase | `ListName` |
| Selo **Visto** e carimbo **Visto!** | Busca, listas e fileiras; ao registrar um título | `sticker` no `MediaCard`, `SeenStamp` |
| Recados à mão | Telas vazias e de espera | `HandNote` |
| Textura de grão | Fundo de todas as telas | `body::before` em `index.css` |

**Gráficos vivos.** As barras crescem ao abrir a aba e deslizam quando o período muda. Clicar em uma barra mostra
esses títulos na linha do tempo.

**Botões de fechar e tirar** ficam sempre no canto superior direito: o X das janelas, o **Não me interesso** nos
pôsteres do feed e o tirar da lista.

### Textos

- O diário fala na primeira pessoa, como quem escreve nele: "Sou do time do drama", "minha nota média", "Top 10
  que eu mais amei", "Querido diário, eu vi:". As outras telas falam com a pessoa ("Para você", "Você viu em...").
- Botões dizem a ação ("Editar registro"); o status fica em outro texto ("Você viu em 06/11/2026"). Não junte
  os dois com traço.
- Use o plural certo com `plural()`, nunca "título(s)".
- Nada de termos técnicos ou em inglês na tela: "Administração", não "Admin"; "Catálogo de exemplo", não "Mock".
- Telas vazias e de espera usam um recado à mão (`HandNote`), não texto cinza solto.
- Cada página define o nome da aba do navegador com `usePageTitle`, por exemplo "Meu diário | Tastory".

### Celular

| Início | Página do título |
|---|---|
| ![Início no celular](screenshots/celular-inicio.png) | ![Página do título no celular](screenshots/celular-titulo.png) |

No celular, as abas do menu ficam numa linha que rola para o lado, e o cabeçalho mostra só o logo, a lupa, o
**+ Registrar**, o sino e o avatar.

### Prévia do link

`index.html` tem as tags `og:*` usadas pelo WhatsApp e afins. A imagem precisa de endereço completo: no build de
produção, `VITE_PUBLIC_URL` recebe o `TASTORY_PUBLIC_URL` do `.env.production`.
