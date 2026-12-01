# API do Tastory — guia para quem vai fazer o frontend

- **O contrato é o Swagger:** `http://localhost:8000/docs`, gerado pelo próprio código, sempre igual ao que a API faz.
  O mesmo contrato fica em [`openapi.json`](openapi.json), regenerado com `make openapi` em todo PR que muda uma rota.
  Este guia só traz o que o Swagger não mostra bem: autenticação, o fluxo das telas e as regras de uso.
- **Base URL (local):** `http://localhost:8000`
- **Documentação interativa:** `http://localhost:8000/docs` (Swagger, dá para testar todas as rotas)
- **Contrato OpenAPI:** [`openapi.json`](openapi.json). Serve para gerar clientes/tipos, ex.:
  `npx openapi-typescript docs/tecnico/openapi.json -o src/api-types.ts`
- **CORS:** liberado por padrão para `localhost:5173` (Vite) e `localhost:3000` (Next/CRA).
  Outras origens vão em `TASTORY_CORS_ORIGINS` no `.env`.
- Erros vêm como `{"detail": "mensagem"}` (validação: `detail` é uma lista com `msg`).

## Autenticação

1. `POST /auth/register` `{name, email, password}` (senha de 6 caracteres a 72 bytes) ou `POST /auth/login` `{email, password}` (depois de 5 senhas erradas para o mesmo e-mail em 15 minutos, o login responde 429 com `Retry-After`)
2. Resposta: `{access_token, token_type: "bearer", user: {id, name, email, role, ab_group, onboarded, visibility, services}}`.
   Desde o fim do teste A/B (D29), `ab_group` vem sempre `"A"`.
3. Envie em todas as rotas protegidas: `Authorization: Bearer <access_token>` (validade de 24 h)
4. `role == "admin"` libera as rotas `/admin/*`. Se `onboarded == false`, mostre o onboarding.

Contas de demonstração, no ambiente local: `admin@tastory.dev / admin123`, `demo@tastory.dev / demo123`.

## Rotas principais (resumo)

Resumo das rotas do MVP e de parte das que vieram depois, com as regras de cada uma. As demais ficam só no
Swagger, com as regras na descrição de cada rota. As principais das que entraram em 25 e 26/11 têm o fluxo resumido em
[Funções do fim da entrega](#funções-do-fim-da-entrega).

| Método e rota | Para quê | Corpo / parâmetros |
|---|---|---|
| `GET /me` | Usuário logado | — |
| `GET /me/activity` | O próprio histórico de atividades (RFF31), do mais recente ao mais antigo | `kind` (`registros`, `notas`, `resenhas`, `listas`, `curtidas`, `comentarios` ou `seguindo`), `limit`, `offset` → `[{kind, at, media, rating, text, list_name, person}]`; `kind` de cada linha: `registro`, `lista`, `curtida`, `comentario` ou `seguiu` |
| `GET /me/export` | Baixar os próprios dados (RFF06) | → JSON com `account` (com os favoritos e a foto), `preferences`, `diary`, `episodes` (episódios e faixas marcados), `lists`, `dismissed`, `following`, `review_likes` (quantas curtidas a pessoa deu), `review_comments`, `review_reports`, `taste_adjustments`, `suggestions` (bilhetinhos mandados e recebidos), `invites`, `notifications` e `recommendation_events`; a senha não vai |
| `DELETE /me` | Excluir a própria conta e tudo o que é dela (RFF06) | `{password}` → 204; 403 com senha errada; 400 para contas de administração |
| `PUT /me/experiments` | Sair ou voltar para os experimentos (RFF17) | `{in_experiments: bool}` → o usuário. Desde o fim do A/B (D29), a escolha não muda o feed: `variant` vem sempre `"A"`, e a interface não mostra mais essa opção. A rota e o campo ficam para o histórico |
| `PUT /me/visibility` | Quem vê os meus registros (RFF10) | `{visibility: "all"\|"followers"\|"private"}` → o usuário. Vale na Comunidade, nas resenhas, no perfil e no "Para ver ou ouvir junto" |
| `PUT /me/services` | Os serviços que eu assino (RFF21) | `{services: ["netflix", ...]}`, com as chaves de `GET /media/services` → o usuário; 422 para chave desconhecida |
| `GET /me/taste` | O que o Tastory acha do gosto (RFF07) | → `{genres, decades, people, moods: [{kind, value, label, share, weight}], titles, excluded, adjusted}` |
| `PUT /me/taste/adjustments` | Pedir mais ou menos de algo (RFF07, RFF08) | `{kind: "genre"\|"decade"\|"person"\|"mood"\|"title", value, weight}`: 1,5 mais, 0,5 menos, 0 tira do cálculo, 1 volta ao normal → 204 |
| `DELETE /me/taste/adjustments` | Desfazer todos os ajustes | 204 |
| `GET /me/preferences` | Preferências salvas | — → `{genres, decades, creators, artists, onboarded}` |
| `PUT /me/preferences` | Onboarding | `{genres: string[], decades: number[], creators: string[], artists: string[], liked_media_ids: number[]}`. `genres` junta os gêneros de filme e de música; `artists` são os artistas de música |
| `GET /media` | Busca/listagem | `q`, `type` (`movie`\|`series`\|`album`), `genre`, `person` (nome exato de diretor, criador ou ator), `mood`, `decade` (como `1990`), `sort` (`popularity`\|`title`\|`year`; em `popularity`, com `q`, os títulos que começam com o termo vêm primeiro; em `year`, títulos de anos futuros ficam no fim), `limit`, `offset` → `{items, total}` |
| `GET /media/services` | Serviços de streaming que dá para marcar (RFF21), com quantos títulos do catálogo estão em cada um | → `[{key, label, count}]` |
| `GET /media/occasions` | Ocasiões do momento (RFF20) | → `[{key, label}]`: `a-dois`, `amigos`, `familia` |
| `GET /external/search` | Buscar fora do catálogo (RFF13) | `q`, `type` (`video` = TMDB \| `album` = MusicBrainz) → lista com `media_id` se já estiver no catálogo |
| `POST /external/import` | Trazer um título para o catálogo (RFF13) | `{external_id}` da busca → 201 com o título; 200 se já estava (não gasta o limite); 429 depois de 10 em 24 horas |
| `GET /media/genres` | Lista de gêneros (para filtros/onboarding) | — |
| `GET /media/facets` | Décadas e criadores do catálogo, para o onboarding | `genre` (pode repetir), `limit` |
| `GET /media/trending` | Em alta (sem login). Como o feed, só traz títulos do TMDB com sinopse, pôster e nome legível | `type`, `limit` |
| `GET /media/{id}/similar` | Títulos parecidos, do mesmo tipo, sem o que a pessoa já viu, descartou ou guardou | `limit` |
| `GET /media/{id}` | Detalhe + elenco (`actors`) + média de notas + resenhas + `my_status` + `credit` (a fonte dos dados, com link e licença, RNFF02). As resenhas respeitam quem cada pessoa deixa ver (RFF10) | — |
| `GET /diary` | Diário do usuário (mais recente primeiro) | — |
| `POST /diary` | "Já vi". Sem `consumed_at`, o registro fica sem data. Há um registro por título: registrar de novo atualiza o que já existe | `{media_id, rating?: 0.5–5 (passo 0.5), review?, consumed_at?: "AAAA-MM-DD", spoiler?}`; nas séries, também `status?: "seen"\|"watching"` e `season?` (RFF24) |
| `PATCH /diary/{id}` · `DELETE /diary/{id}` | Editar / remover registro | `{rating?, review?, consumed_at?, excluded?, spoiler?, status?, season?}` |
| `GET /lists` | Listas (a primeira é sempre a watchlist "Quero ver") | — |
| `GET /lists/featured` | As listas em destaque no Início, como o Tema do mês (RFF32). Quando o mês vira, troca para o tema novo | → `[{id, name, description, featured, items}]` |
| `GET /lists/featured/challenge` | O desafio do tema do mês (RFF32) | → `{month, title, goal, badge, done, earned}` ou `null`; `done` são os títulos do tema registrados no mês. Os selos ganhos ficam em `badges` no perfil (`GET /users/{id}`) |
| `GET /lists/{id}` | Uma lista, com os títulos | — |
| `POST /lists` · `PATCH /lists/{id}` · `DELETE /lists/{id}` | Criar / renomear / excluir | `{name}` |
| `POST /lists/{id}/items` · `DELETE /lists/{id}/items/{media_id}` | Adicionar / remover título | `{media_id}` |
| `GET /recommendations` | Feed "Para você" | `type`, `limit`, `exclude` (pode repetir: títulos que já foram mostrados, para trazer outros), `mood`, `max_minutes`, `occasion`, `only_mine` (só nos serviços da pessoa) → `{variant, strategy, items: [{media, score, reason, strategy, because, services}]}`. `services` traz os serviços da pessoa onde o título está, e `streaming`, todos os serviços de assinatura onde ele está, com o logo: `[{key, label, logo}]` (RFF19) |
| `GET /recommendations/watchlist` | O Quero ver ordenado pelo que combina agora (RFF22) | `mood`, `max_minutes`, `occasion`, `only_mine` → `{items, later}`: o que cabe no momento, do que mais combina ao que menos, e o resto |
| `GET /recommendations/pairs` | Dobradinha (RFF27): um filme ou série sugerido e um disco ligado a ele por uma ponte forte ou pelo gosto musical da pessoa | `limit` (até 10), `exclude` (repete: filmes que já estão na tela), `mood`, `max_minutes`, `occasion`, `only_mine` → `[{video: {media, score, reason, strategy, because, services}, album, kind, reason}]`. `kind` é `soundtrack`, `composer`, `same_person`, `biopic`, `documentary` ou `taste` (um disco do gosto musical da pessoa que combina com o filme pelo clima, gênero, década, país ou idioma) |
| `GET /recommendations/together` | Para ver ou ouvir junto com uma a quatro pessoas, no momento (RFF28, RFF20) | `with` (repete: o id de cada pessoa), `limit`, `mood`, `max_minutes`, `occasion`, `only_mine` (os serviços de quem pede) → `[{media, score, reason, strategy, because, services}]`: primeiro o que aparece para todas, e o motivo mostra cada lado. 422 sem ninguém ou com mais de quatro; 404 para perfil privado ou o próprio; 403 quando a pessoa só mostra para quem segue e quem pede não segue |
| `POST /recommendations/{media_id}/feedback` | Botões do feed | `{action: "want"\|"seen"\|"dismiss", rating?, review?, consumed_at?}` |
| `POST /recommendations/impressions` | Avisa quais títulos do feed apareceram na tela. É isso que conta como exibido | `{items: [{media_id, strategy, score}]}` (até 100) |
| `DELETE /recommendations/{media_id}/feedback` | Desfazer o "Não me interesso" | — |
| `GET /community` | Página Comunidade: registros de "Já vi" de todas as pessoas, do mais recente ao mais antigo | `limit`, `before_id` (id do último item carregado), `following=true` (só de quem eu sigo) → `{items: [{id, user_id, user_name, media, rating, review, consumed_at, created_at, likes, liked, comments}]}` |
| `GET /community/reviewers` | Resenhas mais curtidas: quem escreve, pelas curtidas recebidas (RFF30), entre quem tem resenha | `limit` → `[{id, name, titles, reviews, likes}]` |
| `PUT /community/{entry_id}/like` · `DELETE /community/{entry_id}/like` | Curtir ou tirar a curtida de uma resenha (RFF30) | 204; repetir não muda nada; 400 para a própria resenha; 404 para resenha que quem vê não pode ver, oculta ou registro sem texto |
| `GET /community/{entry_id}/comments` · `POST /community/{entry_id}/comments` | Comentários de uma resenha (RFF30), do mais antigo ao mais novo | corpo `{text}`, até 500 caracteres → `{id, user_id, user_name, text, created_at, can_delete}`; 201 ao comentar |
| `DELETE /community/comments/{id}` | Apagar um comentário | 204; só quem escreveu o comentário ou a resenha (senão 403) |
| `GET /users/{id}` | Perfil de uma pessoa, com a compatibilidade de gosto | → `{id, name, is_me, pinned, counts, favorites, recent, compatibility, following, followers, follows, restricted, badges}`; `pinned` são os cinco favoritos escolhidos pela pessoa, e `favorites`, os registros com as notas mais altas; 404 para perfil privado; `restricted` quando a pessoa só mostra para quem segue e quem vê não segue, e aí os registros vêm vazios |
| `PUT /users/{id}/follow` | Seguir a pessoa (RFF09), sem pedido de aceite | 204; repetir não muda nada; 400 para o próprio perfil; 404 para perfil privado |
| `DELETE /users/{id}/follow` | Deixar de seguir | 204, mesmo se não seguia |
| `GET /users/following` | Quem eu sigo, por nome | → `[{id, name}]` |
| `GET /users/suggestions` | Quem seguir (RFF15): pessoas de gosto parecido que eu ainda não sigo | `limit` → `[{id, name, percent, label}]`, com pelo menos 25%, só entre quem deixa ver os registros para todos |
| `GET /users/{id}/followers` · `GET /users/{id}/follows` | Quem segue a pessoa e quem ela segue (RFF09) | → `[{id, name}]`; perfis privados ficam de fora, como nos números do perfil; 404 para perfil privado |
| `GET /health` | Confere se a API está no ar (sem login) | — |
| `POST /admin/media` · `PATCH`/`DELETE /admin/media/{id}` | Gerenciar catálogo | campos de mídia |
| `POST /admin/sync` | Sincronizar catálogo externo | `provider` (`auto`\|`tmdb`\|`mock`), `pages` |
| `GET /admin/tmdb/search` | Buscar no TMDB | `q`, `type` → lista com `media_id` se já estiver no catálogo |
| `POST /admin/tmdb/import` | Importar um título do TMDB | `{type, tmdb_id}` |
| `POST /admin/tmdb/enrich` | Completar títulos sem pôster com dados do TMDB | → `{checked, enriched, not_found, merged}` |
| `GET /admin/reviews` · `PATCH /admin/reviews/{id}` | Moderação | `hidden`; corpo `{hidden: bool}` |
| `GET /admin/comments` · `PATCH /admin/comments/{id}` | Moderação dos comentários nas resenhas (RFF30) | `hidden`; corpo `{hidden: bool}` → `{id, user_name, user_email, entry_id, review_author, media_title, text, hidden, created_at}` |
| `GET /admin/metrics` | Taxa de aceitação. O A/B acabou na D29, e os eventos novos são todos do grupo A | → inclui `by_bridge: [{kind, label, shown, accepted, acceptance_rate}]`, a aceitação dos discos sugeridos por tipo de ponte (EXP03) |
| `GET /admin/users` | Pessoas cadastradas, das mais recentes às mais antigas, com o que cada uma fez | `q` (nome ou e-mail), `kind` (`real` padrão \| `simulated` \| `all`), `limit`, `offset` → `{items: [{id, name, email, role, ab_group, is_synthetic, onboarded, created_at, diary_entries, reviews, shown, accepted, last_active}], total}` |
| `DELETE /admin/users/{id}` | Apaga a conta e tudo o que é dela (diário, listas, preferências e eventos) | 204; 400 para contas de administração; 404 se não existir |

## Objeto `Media`

```json
{
  "id": 7, "type": "movie", "source": "tmdb", "external_id": "movie-155",
  "title": "Batman: O Cavaleiro das Trevas", "year": 2008,
  "overview": "Batman enfrenta o Coringa...",
  "poster_url": "https://image.tmdb.org/t/p/w342/....jpg",
  "genres": ["Ação", "Crime", "Suspense"], "tags": ["joker", "superhero"],
  "creators": ["Christopher Nolan"], "popularity": 84.4
}
```

`poster_url` pode ser `null` (títulos do mock não enriquecidos ou sem pôster no TMDB): desenhe um
placeholder (ex.: gradiente com o título). Exibir dados do TMDB exige o crédito:
*"Este produto usa a API do TMDB, mas não é endossado nem certificado pelo TMDB."*

**Álbuns** (`type: "album"`, `source: "musicbrainz"`) usam o mesmo objeto (D27):

- `creators` traz os artistas; `genres`, o gênero amplo em português ("MPB", "Trilha sonora"); `tags`, os gêneros finos
  do MusicBrainz ("tropicália").
- A capa (`poster_url`) é quadrada e vem do Cover Art Archive.
- `language` é o idioma das letras; um álbum instrumental vem com `null` e a tag `instrumental`.
- `links` traz onde ouvir. Com `level: "artist"`, o link leva à página do artista, porque o disco não tem link próprio
  naquele serviço: mostre como "Ouvir o artista no Spotify".
- `/media/genres` e `/media/facets` trazem só filmes e séries; para os gêneros e artistas de música, use `type=album`.
- **Feed misto (RFF27):** sem `type`, `GET /recommendations` traz os filmes e séries de sempre e, no 3º, 7º, 11º…
  lugar, álbuns com motivo: ligados por uma ponte ao que a pessoa curtiu (`strategy: "bridge"`, com a ponte no
  `reason`) ou de artistas e gêneros escolhidos no onboarding (`strategy: "content"`). Com `type=album`, só álbuns, no
  máximo 2 do mesmo artista no começo da lista. Com `discovery`, parte dos álbuns é de gêneros que a pessoa ainda não
  ouve (`strategy: "discovery"`): 3 de cada 10 em `beyond` e 7 de cada 10 em `outside`. Avise as impressões dos álbuns
  como as dos filmes.
- **Climas (RNFF09, RFF23):** `GET /media/moods` traz os 20 climas `[{key, label, count}]`; cada mídia traz `moods`
  (as chaves). `GET /media?mood=leve` busca filmes, séries e álbuns juntos por clima.
- **Momento (RFF20):** `GET /recommendations` aceita `mood` e `max_minutes` (na série, a duração do episódio; títulos
  sem duração ficam de fora quando há limite).
- **Não por esse motivo (RFF08):** cada sugestão traz `because: {kind, value, label}`, o que está por trás do motivo.
  Para "Não por causa de Matrix", mande `PUT /me/taste/adjustments` com esse `kind` e `value` e `weight: 0.5`.
- **Registro que não conta (RFF07):** `PATCH /diary/{id}` com `{excluded: true}` tira o registro do cálculo do gosto,
  sem tirar do diário.
- **Pontes no detalhe (RFF26):** `GET /media/{id}/connections` traz os títulos da outra mídia ligados a este, com
  `reason` já escrito para o detalhe. Num filme ou série, mostre como "Para ouvir depois"; num álbum, "Para ver depois".
  O `kind` pode ser `soundtrack`, `composer`, `same_person`, `biopic`, `documentary`, `artist` ou `weak`.
- Os dados vêm do MusicBrainz (CC0) e do ListenBrainz. O crédito "Dados de álbuns: MusicBrainz" é recomendado, e não
  exigido.

## Fluxo principal (Diagrama de Atividades)

1. Login → se `onboarded == false`, onboarding: gêneros (`GET /media/genres`), épocas e criadores (`GET /media/facets`), títulos (`GET /media` ou, sem escolhas, `GET /media/trending`) → `PUT /me/preferences`.
2. Feed: `GET /recommendations`. Mostre `reason` em cada card. `strategy == "trending"` indica *cold start*. Para mais sugestões (botão "Ver mais sugestões"), peça de novo com `exclude`; lista vazia indica que acabou. Quando metade de um card ficar 1 segundo na tela, avise em `POST /recommendations/impressions`, antes de enviar a reação a ele.
3. Botões do card → `POST /recommendations/{id}/feedback` e remova o card da tela.
   Itens registrados, descartados ou na watchlist não voltam ao feed.

## Funções do fim da entrega

O que entrou em 25 e 26/11, com o fluxo e as regras que o Swagger não mostra bem. Os campos de cada rota estão no
Swagger.

- **Episódios e faixas (RFF24):** `GET /media/{id}/seasons/{n}/episodes` lista a temporada, e `GET /media/{id}/tracks`, as
  faixas do disco. Para marcar, `PUT /media/{id}/seasons/{n}/episodes/{e}` ou `PUT /media/{id}/tracks/{disco}/{faixa}`,
  com `{rating?, note?, seen?}`; `seen: false` desmarca e apaga nota e anotação. A anotação só a própria pessoa vê. O
  primeiro episódio marcado põe a série no diário como "assistindo"; a faixa não mexe no diário, e o álbum entra pelo
  "Já ouvi" (`POST /diary`). `POST /media/{id}/seasons/{n}/seen` marca a temporada inteira. A lista de faixas vem do
  MusicBrainz na hora e fica na memória da API: sem rede, vem vazia, e a tela avisa. Cada episódio e cada faixa tem a
  própria página (`GET` com o número), com o de antes e o de depois.
- **Continuar assistindo e ouvindo:** `GET /me/watching` traz as séries em andamento, com o próximo episódio, e
  `GET /me/listening`, os discos com faixas ouvidas que ainda não têm "Já ouvi".
- **Favoritos do perfil:** `PUT /me/favorites` `{media_ids}`, até 5, na ordem. Só valem títulos do próprio diário (senão,
  422). No perfil, vêm em `pinned`.
- **Top 10:** `GET /media/top` (`type`, `limit` até 20) → `{days, items: [{media, count, average}]}`. Conta os registros
  dos últimos 7 dias; se a semana teve poucos, usa 30, e `days` diz qual. Contas simuladas não entram.
- **Mixes:** `GET /recommendations/mixes` → `[{title, subtitle, items}]`, um por gênero que a pessoa mais ouve e um com as
  trilhas do que ela viu. Cada disco entra em um mix só, e mix com menos de 3 discos não aparece.
- **Trailer:** `GET /media/{id}/trailer` → `{key, name, language, url, embed_url}`, do YouTube, em português quando há.
  Dá 404 quando não há trailer e para álbuns: nesse caso, esconda o botão.
- **Bilhetinho (indicar para quem você segue):** `POST /media/{id}/suggest` `{to: [ids], note?}`, de 1 a 10 pessoas, com
  recado de até 280 caracteres → `{sent}`. Só vale para quem a pessoa segue (senão, 400). Quem já registrou o título não
  recebe, e indicar de novo para a mesma pessoa só troca o recado. `GET /me/suggestions` lista as recebidas, sem o que já
  está no diário, com `in_watchlist`.
- **Bora juntos? (convite para ver ou ouvir junto):** `POST /media/{id}/invite` `{to, day?, note?}` → 201. Só vale para
  quem a pessoa segue (senão, 400), e um dia anterior a ontem dá 422. Chamar de novo a mesma pessoa para o mesmo título
  troca o dia e o recado e volta a esperar a resposta. `PUT /invites/{id}` `{answer: "accepted"|"declined"}` só vale para
  quem recebeu: topar põe o título no Quero ver e avisa quem chamou. `GET /me/invites` traz os recebidos esperando
  resposta, os combinados (`mine` diz quem chamou) e os enviados que esperam; os recusados e os que passaram há mais de
  14 dias saem.
- **O que rolou (notificações):** `GET /me/notifications` → `{unread, items}`. `kind` é `seguiu`, `curtiu`, `comentou`,
  `indicou`, `convidou`, `aceitou` ou `registrou`. Curtida e comentário são na resenha da pessoa; `registrou` avisa que
  alguém que ela segue registrou um título do Quero ver dela. Ninguém recebe aviso do que fez, e o mesmo aviso não se
  repete enquanto não for lido. Não há envio em tempo real: a interface pede a lista de minuto em minuto, com a página
  aberta. Ao abrir um aviso, `POST /me/notifications/{id}/read`; para limpar todos, `POST /me/notifications/read`.
- **Foto de perfil:** `PUT /me/avatar` `{image}`, uma data URL em JPEG, PNG ou WebP, de até 300 KB, já reduzida pela tela.
  `GET /users/avatars` traz o código da foto de cada pessoa que dá para ver (a tela pede uma vez e guarda), e a imagem
  fica em `/users/{id}/avatar/{código}`, sem login, porque o navegador não manda o token numa imagem.
- **Spoiler:** resenha com `spoiler: true` vem com o texto; a tela esconde e mostra "Mostrar mesmo assim". Duas denúncias
  de spoiler (`POST /community/{id}/report`) já marcam a resenha assim, até a moderação decidir.
