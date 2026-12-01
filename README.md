# Tastory 📔

> **A história do seu gosto**: diário de filmes, séries e música com um recomendador híbrido que explica cada sugestão.
> Protótipo acadêmico da disciplina **Gerência de Projeto, 2026.2** (UFAL). **Versão final apresentada em 26/11/2026**;
> o MVP foi entregue em 10/11/2026.

Plataformas de diário (como o Letterboxd) guardam tudo o que você assiste, mas não usam esse acervo para sugerir o
próximo título. Netflix e Spotify recomendam, mas só dentro do próprio catálogo e sem dizer por quê. E cada mídia mora
num aplicativo diferente. O Tastory junta as três coisas: **um diário** de filmes, séries e discos, **um recomendador**
que mistura as características dos títulos com o gosto de quem curte coisas parecidas, e **pontes entre as mídias**,
para o filme levar ao disco e o disco a outro.

Este repositório tem a **API** (FastAPI), com integração real com o **TMDB** e o **MusicBrainz**, e a **interface**
(React) em [`frontend/`](frontend). O contrato entre as duas é o Swagger (`/docs` e
[`openapi.json`](docs/tecnico/openapi.json)), com o guia de uso em [`docs/tecnico/API.md`](docs/tecnico/API.md). Toda a
documentação, de gestão, requisitos e técnica, começa em [`docs/README.md`](docs/README.md).

```bash
./demo.sh --reset    # recria o banco com os dados de exemplo e sobe a API e a interface → http://localhost:5173
```

> **Para avaliar:** nas entregas (10/11 e 26/11/2026), o sistema estava publicado no servidor da equipe, que pode não
> estar mais no ar. Ele roda inteiro no seu computador: com Python 3.12+ e Node.js 22, `./demo.sh --reset` sobe tudo
> em http://localhost:5173, já com dados de exemplo (ou, com Docker, `docker compose up --build`). Entre com
> `demo@tastory.dev` / `demo123`, ou com `admin@tastory.dev` / `admin123` para a administração. Não precisa da chave do
> TMDB: sem ela, os filmes e as séries aparecem com um pôster gerado, e o resto funciona igual. Detalhes em
> [Como rodar](#-como-rodar-local).

![Início do Tastory](frontend/screenshots/inicio.png)

| Para você | Página do título |
|---|---|
| ![Para você, com o Pede aí, a Sessão pipoca e o Gosto em dupla](frontend/screenshots/para-voce.png) | ![Princesa Mononoke, com o bilhetinho de quem indicou](frontend/screenshots/titulo.png) |
| **Perfil de outra pessoa** | **Comunidade** |
| ![Perfil do Davi, com os favoritos e o "Vocês combinam"](frontend/screenshots/perfil.png) | ![Comunidade, com as resenhas e as pessoas](frontend/screenshots/comunidade.png) |

A interface tem uma base escura e limpa, inspirada no Letterboxd, dentro de uma moldura de caderno (o cabeçalho e as
margens pautados); papel, polaroide e post-it ficam nos pontos de destaque. O guia está em
[`frontend/README.md`](frontend/README.md#identidade-visual).

---

## ✨ O que dá para fazer

**Registrar.** Diário de filmes, séries e discos, com nota de 0,5 a 5 estrelas ou só "Já vi", resenha com aviso de
spoiler, séries por temporada e por episódio (com onde você parou), faixas dos discos, listas, Quero ver e cinco
favoritos no perfil. Quem já usa o Letterboxd traz o histórico pelo arquivo que exporta de lá.

**Descobrir.** O **Para você** sugere filmes, séries e discos, sempre com o motivo, e dá para dizer "não por esse
motivo". As funções com nome próprio:

| Função | O que faz |
|---|---|
| **Pede aí** | Você escreve "algo leve para a Sessão da Tarde" ou monta com peças, e o pedido vira filtros. É um dicionário de 125 expressões, sem IA |
| **Sessão pipoca** | O que cabe agora, pela hora do dia (de 1h a 2h30), e está nos serviços que você assina |
| **Dobradinha** | Um filme ou série para ver e um disco para ouvir depois, ligados pela trilha, pelo compositor, pela cinebiografia ou pelo clima |
| **Gosto em dupla** | "Vocês combinam 71%" com outra pessoa, e sugestões que agradam aos dois |
| **Meu gosto em uma frase** | "Sou do time da MPB dos anos 70", e a retrospectiva do mês e do ano num cartão para mandar |

E também: modo descoberta ("Um pouco além" e "Fora da sua bolha"), busca por clima e por década, onde assistir ou
ouvir cada título, Quero ver ordenado pelo que combina agora, continuar assistindo, Top 10 da semana, mixes de música,
trailer e o tema do mês com desafio e selo.

**Compartilhar.** Seguir pessoas, perfil com a história do gosto, Comunidade com resenhas, curtidas e comentários, e:

| Função | O que faz |
|---|---|
| **Bilhetinho** | Indica um título para quem você segue, com um recado num post-it |
| **Bora juntos?** | Chama alguém para ver ou ouvir junto, num dia combinado, e depois vira lembrança |
| **O que rolou** | O sino, com quem seguiu, curtiu, comentou, deixou um bilhetinho ou chamou você |

**Controlar o próprio gosto.** Escolher quem vê os seus registros, ver e corrigir o que o Tastory aprendeu sobre você,
ler "Como recomendamos", exportar os seus dados e apagar a conta.

**Administrar.** Catálogo (inclusive importar do TMDB), moderação de resenhas e comentários, contas e o painel com a
taxa de aceitação e a satisfação.

A lista completa, com a situação de cada requisito, está em [`docs/requisitos/`](docs/requisitos/README.md).

---

## 🚀 Como rodar (local)

Pré-requisitos: **Python 3.12+** e, para a interface, **Node.js 22**.

```bash
git clone https://github.com/joaolevi/cinematch.git
cd cinematch
cp .env.example .env     # opcional: coloque sua chave do TMDB em TASTORY_TMDB_API_KEY
./demo.sh                # instala as dependências e sobe a API (:8000/docs) e a interface (:5173)
./demo.sh --reset        # o mesmo, mas recria o banco com os dados de exemplo
./dev.sh                 # só a API
```

> No Ubuntu/WSL, se der erro ao criar o venv: `sudo apt install python3-venv`.

**Windows / manual:**

```bash
python -m venv .venv
.venv\Scripts\activate            # Linux/macOS: source .venv/bin/activate
pip install -r backend/requirements-dev.txt
cd backend
uvicorn app.main:app --reload
```

Na primeira execução, o banco SQLite (`backend/tastory.db`) é criado e preenchido com o catálogo de demonstração. Para
recriar do zero: `cd backend && python -m scripts.seed`. O banco muda por migrações (`backend/migrations/`): veja
"Mudanças no banco" no [CONTRIBUTING](CONTRIBUTING.md#mudanças-no-banco).

O seed também monta a **vitrine** (`backend/app/vitrine.py`), para ver o sistema com dados: a conta demo ganha diário
com filmes, séries e discos, Quero ver, uma lista, os cinco favoritos, nota nos episódios de Dark, o desafio do mês pela
metade, um bilhetinho e um convite; e cinco pessoas de exemplo (`@vitrine.tastory.dev`, com a senha da demo) entram com
resenhas, curtidas e comentários na Comunidade. As datas são relativas ao dia em que o seed roda. Para preencher um
banco que já existe, sem apagar nada: `make vitrine`. Para recriar sem ela: `python -m scripts.seed --sem-vitrine`. As
pessoas de exemplo ficam fora das métricas de pessoas reais.

### Atalhos com make

No Linux, no macOS ou no WSL, `make` lista os atalhos do projeto. Os principais são `make demo`, `make up`,
`make down`, `make test`, `make seed`, `make vitrine` e `make openapi`. No Windows sem WSL, use os comandos desta seção.

### Com Docker

Sobe a API, a interface e o PostgreSQL com um comando. Pré-requisito: Docker.

```bash
docker compose up --build    # API em :8000 e interface em :5173
docker compose down          # para tudo e mantém os dados
docker compose down -v       # para tudo e apaga o banco
```

Se o `.env` tiver `TASTORY_TMDB_API_KEY`, o Docker usa essa chave. A publicação usa o `docker-compose.prod.yml`, como no
[guia de deploy](docs/tecnico/DEPLOY.md).

### Contas de demonstração

Essas senhas valem só para uso local. Em produção, elas são recusadas (veja [DEPLOY.md](docs/tecnico/DEPLOY.md)).

| Perfil | E-mail | Senha |
|---|---|---|
| Administrador | `admin@tastory.dev` | `admin123` |
| Conta demo, com a vitrine | `demo@tastory.dev` | `demo123` |
| Pessoas de exemplo da vitrine | `marina@vitrine.tastory.dev`, `davi@…`, `bia@…`, `tomas@…`, `julia@…` | `demo123` |
| 30 usuários sintéticos (personas de gosto) | `terror.1@seed.tastory.dev` … `comedia.5@seed.tastory.dev` | `senha123` |

---

## 🎞️ Catálogo e fontes

- **Demonstração (offline):** `backend/data/seed_catalog.json` (153 filmes e séries) e `mock_external_catalog.json`
  (45 extras). Funciona sem internet e sem chave.
- **Discos:** `backend/data/albums_catalog.json`, um retrato de 207 discos do **MusicBrainz**, com capas do Cover Art
  Archive. `make albuns` refaz o retrato.
- **TMDB (real):** com `TASTORY_TMDB_API_KEY` no `.env`, `python -m scripts.seed --tmdb` traz os filmes e séries
  populares no Brasil, com pôster, sinopse em português, criadores e palavras-chave. O admin também busca e importa
  títulos pela interface. Um título que já existe é atualizado, em vez de duplicado.
- **Dados complementares do TMDB:** durações (`make duracoes`), onde assistir, com dados da JustWatch
  (`make servicos`), cinebiografias (`make cinebiografias`) e séries parecidas (`make series-parecidas`).
- **MovieLens 32M:** opcional, importado uma vez para calcular os vizinhos dos filmes
  (`TASTORY_USE_EXTERNAL_NEIGHBORS=true`). Veja o [guia de deploy](docs/tecnico/DEPLOY.md).

Os créditos ao TMDB, à JustWatch e ao MusicBrainz aparecem no rodapé e na página Sobre.

### Como obter a chave do TMDB

É grátis para uso não comercial, desde que o TMDB seja creditado, e a interface já mostra esse crédito.

1. Crie uma conta em [themoviedb.org](https://www.themoviedb.org/signup) e confirme o e-mail.
2. No computador, abra [Configurações > API](https://www.themoviedb.org/settings/api), solicite a chave e aceite os termos.
3. Copie o **API Read Access Token**, o código longo que começa com `eyJ`. A API Key também funciona.
4. Rode `cp .env.example .env` e preencha `TASTORY_TMDB_API_KEY=` no `.env`.
5. Para confirmar, rode `cd backend && python -m pytest -q -m integration`.

> 🔐 A chave do TMDB fica **só no `.env`**, que está no `.gitignore`. Nunca a coloque no código.

---

## 🧠 Como funciona o recomendador

Implementado em [`backend/app/services/recommender.py`](backend/app/services/recommender.py) (filmes e séries) e
[`backend/app/services/bridges.py`](backend/app/services/bridges.py) (discos e pontes entre mídias):

1. **Sinais da pessoa:** cada registro vira um peso. Nota 5 vale `+1`, nota 2,5 vale `0` (a fórmula é
   `(nota − 2,5)/2,5`), Já vi sem nota `+0,6`, título marcado no onboarding `+0,8`, Quero ver e listas `+0,5`,
   Não me interesso `−0,7`. Gêneros, épocas e criadores escolhidos no onboarding entram com `+1`.
2. **Sem sinais → em alta:** popularidade do catálogo e títulos mais registrados no Tastory.
3. **Com sinais → duas notas por título:**
   - **Conteúdo:** cada título vira um vetor TF‑IDF de gêneros (com peso dobrado), palavras-chave, criadores, década
     e tipo. O perfil é a soma dos vetores do que a pessoa registrou, cada um com o seu peso, e a nota é o cosseno.
   - **Colaborativa (item a item):** "quem curtiu X também curtiu Y". Nos filmes, os vizinhos vêm das notas do
     MovieLens 32M; nas séries, das recomendações do TMDB; sem essas fontes, das pessoas do próprio Tastory.
4. **Mistura:** `α·conteúdo + (1−α)·colaborativo + 0,1·popularidade`. Com as fontes de fora, o α cai até `0,2` nos
   filmes e `0,5` nas séries, conforme quanto do que a pessoa curtiu a fonte conhece. Sem elas, o α é `0,8` para quem
   tem pouco histórico e `0,5` depois.
5. **Filtra e varia:** tira o que a pessoa já registrou, guardou ou descartou; cada repetição do mesmo gênero no
   topo perde força. O modo descoberta puxa para títulos menos famosos e gêneros que a pessoa consome menos.
6. **Discos:** entram no Para você no 3º, 7º, 11º lugar…, por três caminhos: **pontes fortes** com o que a pessoa
   curtiu (trilha, compositor, quem atua e canta, cinebiografia, documentário), **pontes fracas** (clima, gênero,
   década, país e idioma, só duas juntas) e **música pela música** (TF‑IDF sobre os gêneros do MusicBrainz).
7. **Explica:** a razão mais forte vira o motivo que aparece no card.

**Evidência:** no teste offline com o MovieLens (os últimos filmes de cada pessoa escondidos), o híbrido chegou a
NDCG@20 de 0,149, cerca do dobro de só sugerir os populares. Os números e como repetir estão em
[AVALIACAO.md](docs/tecnico/AVALIACAO.md).

**Taxa de aceitação** = (Quero ver + Já vi) ÷ sugestões que apareceram na tela, contando só o que acontece até 7 dias
depois. O teste A/B terminou na entrega final (decisão D29): todo mundo recebe o híbrido.

---

## ✅ Testes

```bash
make test                                  # API e interface
cd backend
pip install -r requirements-dev.txt        # o dev.sh instala só o necessário para rodar a API
python -m pytest -q                        # todos (340); sem a chave, os 13 de integração são pulados
python -m pytest -q -m "not integration"   # só os offline (327), como no CI
python -m pytest -q -m integration         # só a integração real com o TMDB (13, precisa da chave)
cd ../frontend && npm test                 # interface (11, Vitest e Testing Library)
```

O CI roda em todo PR: os testes da API, os testes e o build da interface e o build do Docker.

---

## 🏗️ Estrutura

```text
cinematch/
├── backend/
│   ├── app/            # main, models, schemas, auth, crud, seed, vitrine, routers/ e services/ (recomendador, pontes, TMDB, MusicBrainz...)
│   ├── data/           # catálogos, discos, cinebiografias, tema do mês e avatares da vitrine
│   ├── migrations/     # migrações do banco (Alembic)
│   ├── scripts/        # seed, cargas de dados e avaliação do recomendador (EXP01, EXP04)
│   └── tests/          # pytest (+ integration/ com o TMDB real)
├── frontend/           # interface (React, TypeScript e Tailwind), com as capturas em screenshots/
├── docs/               # índice em docs/README.md: gestao/, requisitos/ e tecnico/
├── demo.sh             # sobe a API e a interface
├── dev.sh              # sobe só a API
├── docker-compose.yml  # API, interface e PostgreSQL (docker-compose.prod.yml é o da publicação)
├── Makefile            # atalhos (make lista todos)
└── .claude/agents/     # agente do Claude Code especialista no projeto
```

## 🤝 Como contribuir

Veja [CONTRIBUTING.md](CONTRIBUTING.md). Resumo: crie uma branch a partir da `homol`, faça commits pequenos, abra um
Pull Request para a `homol` e espere o CI ficar verde. A `main` só recebe a versão aprovada pelo QA.

## 🗺️ A versão final e o que ficou para depois

Depois do MVP, o projeto seguiu o [plano de incrementos](docs/requisitos/incrementos.md): base e medição, discos como
terceira mídia, social e controle, clima e momento, e pontes entre mídias. Dos 48 itens do plano, 36 foram feitos, 3
em parte e 1 está em andamento, em 39 Pull Requests. Ficaram para depois:

- recuperar a senha e verificar o e-mail, e registrar o mesmo título mais de uma vez;
- o grafo de gosto para as três mídias, os pesos aprendidos com as aceitações e o motivo reescrito por IA (EXP02);
- rotinas em segundo plano, para o feed continuar rápido com um catálogo bem maior;
- o teste com pessoas de fora da equipe, que não aconteceu: a evidência de qualidade são os testes offline.

## 👥 Equipe

Antônio Carlos Freitas Lopes · Bárbara Rocha de Albuquerque · João Levi Gomes de Lima ·
Karla Sophia Santana da Cruz · Lara Nogueira da Costa Ayres · Vinicius Cortez

Licença [MIT](LICENSE).
