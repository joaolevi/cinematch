# Tastory: contexto para o Claude Code

Protótipo acadêmico (UFAL, Gerência de Projeto 2026.2): API de diário de filmes, séries e álbuns + recomendador
híbrido, com integração real ao TMDB e álbuns do MusicBrainz. Contrato da API: o Swagger (`/docs` e `docs/tecnico/openapi.json`), com o guia de uso em `docs/tecnico/API.md`; pitch em `docs/gestao/pitch-tastory.pdf`;
`docs/gestao/PLANO.md` é histórico. Para tarefas maiores, use o agente `.claude/agents/tastory-expert.md`.

A interface fica em `frontend/`, sob responsabilidade da Lara. Mudanças nela precisam respeitar o contrato
da API, que é o Swagger. O estado atual é a versão final, apresentada em 26/11/2026 (release em 01/12/2026, tag
`entrega-final`). O MVP de 10/11/2026 (`docs/gestao/MVP.md`) é histórico. O que foi feito e o que ficou de fora estão em
`docs/requisitos/incrementos.md`, e os requisitos, em `docs/requisitos/`. O índice da documentação é `docs/README.md`.

## Comandos

- Atalhos: `make` lista todos, inclusive `make test`, `make openapi` e os de produção
- Subir a API: `./dev.sh` (http://localhost:8000/docs) · recriar banco: `./dev.sh --reset`
- Subir tudo com PostgreSQL: `docker compose up --build` (interface em http://localhost:5173)
- Testes: `.venv/bin/pip install -r backend/requirements-dev.txt`, uma vez, e depois
  `cd backend && ../.venv/bin/python -m pytest -q`
  (`-m "not integration"` = offline; `-m integration` = TMDB real, precisa da chave no `.env`)
- Interface: `cd frontend && npm test` e `npm run build` (o CI roda os dois; `make test` roda API e interface)
- Recriar banco: `cd backend && ../.venv/bin/python -m scripts.seed`
- Mudou `models.py`? Crie a migração: `make migration MSG="o que mudou"` (veja "Mudanças no banco" no CONTRIBUTING.md)
- Mudou rotas/schemas? Regere `docs/tecnico/openapi.json`:
  `cd backend && TASTORY_AUTO_SEED=false ../.venv/bin/python -c "import json; from app.main import app; json.dump(app.openapi(), open('../docs/tecnico/openapi.json','w'), ensure_ascii=False, indent=2)"`

## Regras

- Escopo: protótipo. Priorize funcionar e ser fácil de explicar, não perfeição.
- Versão final entregue. O que ficou de fora (como o grafo de conteúdo, RNFF12) está como "Não iniciado" no plano de
  incrementos. Pedido fora do plano: avise e sugira registrá-lo lá.
- As tarefas sobem para a branch `homol`; a `main` só recebe a versão aprovada pelo QA.
- **Segredos:** a chave do TMDB fica só no `.env` (gitignored). Nunca a escreva em código, testes,
  commits, issues ou logs. O repositório é público.
- Textos, docs e mensagens de commit em português.
- Toda rota nova ganha teste em `backend/tests/`. Mantenha os testes verdes.
