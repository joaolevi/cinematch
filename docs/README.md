# Documentação do Tastory

> **Versão 2, 01/12/2026.** A versão final foi apresentada em 26/11/2026, e a release saiu em 01/12/2026. O MVP,
> entregue em 10/11/2026, fica como histórico. Esta pasta tem três partes: gestão do projeto, requisitos e
> documentação técnica.

## Por onde começar

- **Para entender o projeto:** o [plano de incrementos](requisitos/incrementos.md), com o que foi feito e o que ficou
  de fora, a [arquitetura](tecnico/ARQUITETURA.md) e a [avaliação do recomendador](tecnico/AVALIACAO.md).
- **Para desenvolver:** a [arquitetura](tecnico/ARQUITETURA.md), o [guia da API](tecnico/API.md) e o
  [CONTRIBUTING](../CONTRIBUTING.md).
- **Para publicar ou apresentar:** o [guia de deploy](tecnico/DEPLOY.md), com o plano B.
- **Histórico:** o [registro do MVP](gestao/MVP.md) e o [plano original](gestao/PLANO.md).

## Gestão do projeto (`gestao/`)

| Documento | Conteúdo |
|---|---|
| [MVP.md](gestao/MVP.md) | Registro do MVP de 10/11/2026, mantido como histórico: escopo, resultado, critérios de pronto, decisões, controle de mudanças e riscos |
| [ENTREGAS.md](gestao/ENTREGAS.md) | Equipe, RACI e critérios de aceite de cada pacote da EAP, com a situação na entrega |
| [HOMOLOGACAO.md](gestao/HOMOLOGACAO.md) | Roteiro de teste com pessoas (o teste não aconteceu), a auditoria de acessibilidade e a consulta da análise |
| [PLANO.md](gestao/PLANO.md) | Plano original de 05/11/2026, mantido como histórico |
| [pitch-tastory.pdf](gestao/pitch-tastory.pdf) | Pitch: DCU, DA, EAP, RACI e estágios do PRINCE2 |

## Requisitos (`requisitos/`)

| Documento | Conteúdo |
|---|---|
| [README.md](requisitos/README.md) | Como os requisitos estão organizados e as legendas |
| [funcionais.md](requisitos/funcionais.md) | Funcionais do MVP (RF01 a RF26), com rastreabilidade, e os futuros (RFF01 a RFF32) |
| [nao-funcionais.md](requisitos/nao-funcionais.md) | Não funcionais do MVP (RNF01 a RNF21) e os futuros (RNFF01 a RNFF12) |
| [regras-de-negocio.md](requisitos/regras-de-negocio.md) | Regras de negócio (RN01 a RN26), com rastreabilidade |
| [incrementos.md](requisitos/incrementos.md) | O plano: requisitos futuros e experimentos por incremento, com situação, esforço e notas |

## Documentação técnica (`tecnico/`)

| Documento | Conteúdo |
|---|---|
| [ARQUITETURA.md](tecnico/ARQUITETURA.md) | Decisões técnicas, o modelo de recomendação depois do MVP e as pontes entre mídias |
| [AVALIACAO.md](tecnico/AVALIACAO.md) | Experimentos (EXP01 a EXP04), evidências de carga e de qualidade e fontes de dados avaliadas |
| [DEPLOY.md](tecnico/DEPLOY.md) | Como publicar, carregar o MovieLens, fazer backup e o plano B |
| [API.md](tecnico/API.md) | Guia de uso da API: autenticação, fluxo das telas e regras. O contrato é o Swagger (D26) |
| [openapi.json](tecnico/openapi.json) | O contrato da API (o mesmo do Swagger), gerado pelo `make openapi` |
