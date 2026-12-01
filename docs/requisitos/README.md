# Requisitos do Tastory

> **Versão 8, 01/12/2026.** Base: pitch (DCU, DA e EAP), [`PLANO.md`](../gestao/PLANO.md), issues do GitHub e o código atual.
> Quando estes documentos divergirem do `PLANO.md`, valem estes documentos.

A versão final foi apresentada em 26/11/2026, e a release saiu em 01/12/2026. O estado final está na seção "Futuros"
dos funcionais e dos não funcionais, no [plano de incrementos](incrementos.md) e no que entrou
[além do plano](funcionais.md#além-do-plano). As tabelas do MVP ficam como registro da entrega de 10/11/2026, que está
em [MVP.md](../gestao/MVP.md), com notas onde a versão final mudou algo. Os responsáveis e critérios de aceite por
pacote da EAP estão em [ENTREGAS.md](../gestao/ENTREGAS.md).

O pitch é a linha de base original. Estes requisitos foram consolidados em 05/11/2026 a partir dele e do produto
já construído, por isso cada um registra a sua situação: a do MVP nas tabelas do MVP e a da versão final nos futuros.

## Categorias

| Arquivo | Conteúdo |
|---|---|
| [funcionais.md](funcionais.md) | 27 requisitos funcionais do MVP (RF01 a RF26), por pacote do DCU, com rastreabilidade, 32 futuros (RFF01 a RFF32) e o que entrou além do plano |
| [nao-funcionais.md](nao-funcionais.md) | 21 requisitos não funcionais do MVP, gerais e de deploy, com a forma de verificar, e 12 futuros (RNFF01 a RNFF12) |
| [regras-de-negocio.md](regras-de-negocio.md) | 26 regras de negócio, com rastreabilidade |
| [incrementos.md](incrementos.md) | O plano: os requisitos futuros e os experimentos por incremento, com a situação na versão final, esforço e notas |

## Legendas

**Situação**

- **Atende:** implementado e coberto por teste automatizado, salvo nota em contrário.
- **Parcial:** implementado, mas depende de uma regra que hoje não é cumprida.
- **Não atende:** o comportamento atual contraria a regra.

No plano de incrementos, a situação é **Feito**, **Parcial**, **Em andamento**, **Avaliado** (medido e sem mudança) ou
**Não iniciado**.

**MVP**

- **Deve:** obrigatório em 10/11.
- **Deveria:** entra se houver tempo.
