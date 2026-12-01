# Guia para o deploy

> **Versão 4, 01/12/2026.** Revisão para a versão final: o servidor nas entregas e depois delas, todos os atalhos de carga do `Makefile` e o banco na migração 0010. Responsável: Vinicius. Parte do [MVP](../gestao/MVP.md). Os requisitos estão em [nao-funcionais.md](../requisitos/nao-funcionais.md) (RNF11 a RNF19).

Nas duas entregas, o MVP em 10/11/2026 e a versão final em 26/11/2026, o sistema estava publicado no servidor do
Vinicius, sem custo (decisão D12), com o arquivo `docker-compose.prod.yml`. O servidor é de uma pessoa da equipe e pode
não estar mais no ar depois da entrega. Para ver o sistema a qualquer momento, rode-o localmente, como no
[README](../../README.md#-como-rodar-local) ou no [plano B](#plano-b). Este guia fica para quem quiser publicar de novo.

Os comandos abaixo têm atalhos no `Makefile` (`make help` lista todos): `make prod-up`, `make prod-logs`,
`make prod-seed CONFIRMAR=sim`, `make prod-vitrine`, `make prod-movielens DATA=/caminho/ml-32m`,
`make prod-series-parecidas`, `make prod-albuns`, `make prod-cinebiografias`, `make prod-duracoes`,
`make prod-servicos` e `make backup`.

## 1. Configurar

```bash
cp .env.production.example .env.production   # preencha todos os campos
docker compose -f docker-compose.prod.yml --env-file .env.production up --build -d
```

O sistema não sobe sem essas variáveis e, em produção, recusa o segredo e as senhas públicas do repositório. As portas
ficam acessíveis só dentro do servidor, e o `.env.production` não vai para o git.

Use uma [chave própria do TMDB](https://www.themoviedb.org/settings/api), que é gratuita. Envie a senha de admin só para a Sophia e o
Antonio, em mensagem privada.

Durante os testes, publique a branch `homol`. Na entrega, depois que ela subir para a `main`, publique a `main` e repita
o teste do fluxo completo.

## 2. Fazer a carga inicial

Rode uma única vez:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.production exec api python -m scripts.seed --no-sim --no-synthetic --tmdb --sem-vitrine
```

**Esse comando apaga todas as tabelas**, então nunca o execute com usuários reais no banco. O `--no-sim` deixa o painel de
métricas vazio, e o `--no-synthetic` e o `--sem-vitrine` evitam contas simuladas e de exemplo, para só aparecerem notas e resenhas de pessoas reais. Para uma apresentação, `make prod-vitrine` preenche a conta demo e cria as pessoas de exemplo, sem apagar nada. Em teste, a carga levou cerca de 2 minutos e gerou cerca de 3.950 títulos, quase todos com pôster.

## 3. Carregar as recomendações de filmes

É o que mais melhora as sugestões (D14): sem ele, o grupo A usa peso 0,5 no conteúdo e fica abaixo de recomendar só os
mais populares ([avaliação](AVALIACAO.md#resultado-do-exp01)). O [MovieLens 32M](https://grouplens.org/datasets/movielens/32m/)
fica fora do repositório. Rode depois da carga inicial, porque a importação liga os filmes do MovieLens aos do catálogo
pelo ID do TMDB; se o catálogo for recarregado, importe de novo:

```bash
# 1. Baixar e descompactar no servidor
cd ~ && curl -LO https://files.grouplens.org/datasets/movielens/ml-32m.zip && unzip ml-32m.zip

# 2. Importar, a partir da pasta do repositório (no teste: 31 s e 71.835 vizinhos para 1.438 filmes)
make prod-movielens DATA=$HOME/ml-32m

# 3. Séries parecidas pela rota de recomendações do TMDB (RNFF06): traz até 60 séries novas, então rode depois os
#    serviços e as durações delas
make prod-series-parecidas
make prod-duracoes && make prod-servicos

# 4. Ligar: desde 25/11, TASTORY_USE_EXTERNAL_NEIGHBORS já vem true no docker-compose.prod.yml. Se o .env.production
#    tiver a linha com false, de antes de 01/12, troque para true. Depois, suba de novo
make prod-up
```

Sem vizinhos carregados, a opção ligada não quebra nada: o recomendador volta ao colaborativo das pessoas do Tastory.

Para conferir, as duas coisas precisam ser verdade: a contagem bem maior que zero e a opção `=true`.

```bash
docker compose -f docker-compose.prod.yml --env-file .env.production exec db psql -U tastory -d tastory -c "select count(*) from item_neighbors;"
docker compose -f docker-compose.prod.yml --env-file .env.production exec api env | grep TASTORY_USE_EXTERNAL_NEIGHBORS
```

A licença não permite uso comercial sem permissão.

## 4. Abrir o acesso externo

Use o [Tailscale Funnel](https://tailscale.com/docs/features/tailscale-funnel), que dá HTTPS sem abrir portas no roteador e
sem comprar domínio. No servidor, com o Funnel habilitado na conta:

```bash
tailscale funnel --bg --https=443 localhost:8080    # interface
tailscale funnel --bg --https=8443 localhost:8000   # API
tailscale funnel status
```

Depois, preencha `TASTORY_PUBLIC_URL` e `TASTORY_API_URL` com os endereços gerados e rode o `up --build -d` de novo.
O `TASTORY_PUBLIC_URL` também entra na prévia do link, a imagem que aparece ao mandar o endereço no WhatsApp. O
Funnel tem limite de banda, e a Tailscale recomenda não expor dados sensíveis, por isso aceite e-mail fictício nos
testes com pessoas (RNF10).

## 5. Fazer backup

Antes de um teste com pessoas, de uma apresentação ou de atualizar a versão publicada:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.production exec -T db pg_dump -U tastory tastory > backup-$(date +%F).sql
```

Para restaurar, deixe só o banco no ar. **O `down -v` apaga o banco atual.** Com a API no ar, ela cria as tabelas vazias
antes, e a restauração fica incompleta: em teste, voltaram os títulos e as contas, mas o diário e os eventos sumiram.

```bash
docker compose -f docker-compose.prod.yml --env-file .env.production down -v
docker compose -f docker-compose.prod.yml --env-file .env.production up -d --wait db
docker compose -f docker-compose.prod.yml --env-file .env.production exec -T db psql -q -U tastory tastory < backup.sql
docker compose -f docker-compose.prod.yml --env-file .env.production up -d
```

## Atualizar o sistema publicado

Para publicar uma nova versão, rode `git pull` e `make prod-up`. Os dados continuam no banco, desde que você não use `down -v`
nem `make prod-seed`.

O banco muda por migrações (D25). Ao subir, a API aplica sozinha as que faltam, sem apagar dados. Antes de publicar uma
versão que traz migração nova (um arquivo novo em `backend/migrations/versions/`), faça o backup:

```bash
make backup
git pull
make prod-up
make prod-logs   # procure "Banco atualizado: versão 0001 -> 0002"
```

**Na primeira publicação com migrações**, o banco do servidor, criado antes delas, é adotado na versão `0001`. O log mostra
"Banco criado antes das migrações: adotado na versão 0001". Se o banco não conferir com o do MVP, a API não sobe, e o log
lista o que está diferente. Nesse caso, nada no banco foi alterado: chame a Sophia antes de mexer.

**Álbuns (RFF01).** O banco publicado já tem dados, então o seed não roda de novo. Depois de publicar a versão com os
álbuns, carregue o catálogo de demonstração uma vez, a partir do retrato que está no repositório (não consulta a
internet; rodar de novo só atualiza):

```bash
make prod-albuns
```

**Cinebiografias (RFF26).** Os filmes e os discos da lista `backend/data/cinebiografias.csv`, como "Elis" e "Elis &
Tom", entram com um comando (uns 2 minutos, porque o MusicBrainz pede uma consulta por segundo). As pontes entre eles
são refeitas sozinhas quando a API sobe:

```bash
make prod-cinebiografias
```

Os filmes trazidos ainda não têm onde assistir: depois, rode `make prod-servicos`.

**Duração, idioma e climas (RFF20, RFF26, RNFF09).** Os climas são calculados sozinhos quando a API sobe. A duração,
o idioma original e o país dos filmes e das séries vêm do TMDB e precisam ser buscados uma vez (uma consulta por
título, uns 2 minutos), para o filtro "Até 2h" e as pontes de idioma funcionarem:

```bash
make prod-duracoes
```

O mesmo comando busca as temporadas das séries (RFF24), para o "Estou assistindo" e os episódios, e a imagem larga
de cada filme e série, para o topo da página do título.

**Aviso do Quero ver (RFF29).** O aviso de que um título guardado chegou a um serviço da pessoa depende de atualizar onde
assistir. Rode `make prod-servicos` uma vez por semana, por exemplo com o `cron` do servidor
(`0 6 * * 1 cd /caminho/do/repositorio && make prod-servicos`). A primeira atualização de cada título não gera aviso, porque
não dá para saber quando ele chegou.

**Onde assistir (RFF21).** O "Só nos meus serviços" e a Sessão pipoca usam onde cada filme e série está, que também
vem do TMDB, com dados da JustWatch. Busque uma vez depois de publicar (uma consulta por título, uns 2 minutos); rodar
de novo atualiza o que tiver mais de 7 dias:

```bash
make prod-servicos
```

Para ver em que versão o banco está:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.production exec api python -m alembic current
```

Na versão final, o banco está na `0010`.

Se uma migração der errado, restaure o backup da seção 5 e publique a versão anterior. Nunca use `make prod-seed` para
resolver erro de banco, porque ele apaga as contas e o histórico.

## Antes de apresentar

- Confirme se o processador do servidor é x86 ou ARM. As imagens são construídas no próprio servidor.
- Acesse a URL antes de começar. Queda de energia ou de internet derruba o sistema.
- Se o deploy falhar, siga o plano B abaixo.

## Apagar uma conta

Use para as contas de teste antes de um teste com pessoas e para quem pedir a exclusão. O diário, as listas e os eventos da pessoa saem junto.

O jeito mais simples é pela interface: entre como admin e use **Administração → Usuários → Apagar conta**. Contas de administração não saem por ali. Pelo servidor:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.production exec -T db psql -U tastory tastory -c "delete from users where email = 'pessoa@teste.com'"
```

## Plano B

Se a URL pública falhar, ou se o servidor não estiver mais no ar, o sistema roda em uma máquina local, com o mesmo
banco. Prepare tudo antes, enquanto há internet.

**1. Gere uma cópia do banco.** No servidor, use o comando de backup da seção 5. Sem servidor, faça a carga das seções 2 e 3 em
qualquer máquina com a chave do TMDB. O arquivo tem e-mails e senhas criptografadas, então não o envie para o git nem para grupos.

**2. Prepare a máquina da demonstração, que é o notebook da Sophia.** Precisa de internet só nesta etapa, para baixar as imagens:

```bash
git clone https://github.com/joaolevi/cinematch.git && cd cinematch
git checkout entrega-final    # a versão final; a homol é a versão em teste
docker compose build
docker compose pull db
```

**3. Restaure o banco antes de subir a API.** Se a API subir antes, ela cria dados de exemplo no banco vazio:

```bash
docker compose up -d --wait db
docker compose exec -T db psql -q -U tastory tastory < backup.sql
```

**4. Suba o sistema**, sem a chave do TMDB, que não é usada no feed:

```bash
TASTORY_USE_EXTERNAL_NEIGHBORS=true docker compose up -d
```

A interface fica em http://localhost:5173. As senhas são as do banco copiado.

**Sem internet:** tudo funciona, menos a importação pelo TMDB. Os pôsteres não carregam, e a interface mostra um pôster gerado com
o título.

Testado em 06/11/2026: restaurar e subir levou 5 s, com a imagem já construída. Cadastro, onboarding, feed, Quero ver e painel
funcionaram sem a chave do TMDB e com as imagens bloqueadas no navegador. Também funcionou com o Wi-Fi desligado, no
notebook da Sophia.
