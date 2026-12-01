# Teste com pessoas (homologação)

> **Versão 3, 01/12/2026.** Responsável: Antonio (QA). Roteiro para a beta do incremento 3 ([plano](../requisitos/incrementos.md)).

O teste interno do MVP, previsto para 09/11 com as 6 pessoas da equipe (decisão D4), **não aconteceu**. A homologação
com pessoas passou para a beta do incremento 3, depois da LGPD (RNFF08) e da página "Como recomendamos" (RFF17), e
**também não aconteceu** até a entrega final, em 26/11/2026. Não há, portanto, resultado de teste com pessoas de fora da
equipe. A evidência de qualidade do recomendador são os testes offline com o MovieLens (EXP01 e EXP04): NDCG@20 de 0,149
no híbrido com o MovieLens 32M ([avaliação](../tecnico/AVALIACAO.md#evidências)). O roteiro abaixo fica pronto para quando
o teste for feito. Com poucas pessoas, o resultado será ilustrativo (decisão D15).

## Antes do teste

- [ ] Concluir os roteiros do QA na versão que vai para o teste.
- [ ] Confirmar no endereço do teste que o sistema abre e que o Painel está zerado.
- [ ] Apagar as contas de teste em **Administração → Usuários → Apagar conta** (ou como no [DEPLOY](../tecnico/DEPLOY.md#apagar-uma-conta)), para elas não entrarem na medição.
- [ ] Fazer o [backup](../tecnico/DEPLOY.md#5-fazer-backup) e criar a tag `homologacao-AAAA-MM-DD` na versão testada, como no [CONTRIBUTING](../../CONTRIBUTING.md#branches-e-versões).

### Acessibilidade

Auditoria de 25/11/2026, na `homol` com o banco de demonstração, nos temas claro e escuro:

- **Automática:** o [axe](https://github.com/dequelabs/axe-core) 4.10, com as regras WCAG 2.1 A e AA e as boas práticas, em 20 telas: as de quem não entrou (apresentação, login e privacidade) e todas as do menu, mais título, perfil, retrospectiva, onboarding e o Para você depois de um pedido em português. Achou quatro problemas, todos corrigidos: login sem título de nível 1, apresentação e privacidade com conteúdo fora das regiões da página, e os seletores de clima e de ocasião do Para você sem o contorno de foco. Depois da correção, zero violações.
- **Teclado:** 60 Tabs no Para você, todos com o foco visível e na ordem da tela.
- **Tela estreita:** a 320 px de largura, nenhuma das telas principais rola para o lado.
- **Falta:** o teste com leitor de tela (NVDA ou VoiceOver), que precisa de uma pessoa usando. O axe confere nomes e papéis dos elementos, mas não a experiência de ouvir a tela.

Se o sistema não estiver publicado, faça o teste em uma só máquina, com o [plano B](../tecnico/DEPLOY.md#plano-b), porque as métricas ficam
em um único banco.

## O que cada pessoa faz

Use uma conta nova e comum. As contas de admin não entram na medição. Leva cerca de 10 minutos.

Os dados ficam no servidor do Vinicius (RNF10). Use uma senha que você não usa em nenhum outro lugar. O que você marcar
como Já vi fica visível para quem tem conta, na página Comunidade.

1. Abra o endereço, leia a apresentação, clique em **Começar o meu diário**, crie a conta e responda às perguntas iniciais.
2. Em **Para você**, reaja a pelo menos 10 sugestões, do jeito que faria de verdade: **Quero ver**, **Já vi** ou o **✕** no canto
   do pôster, que é o **Não me interesso**.
3. Pelo botão **+ Registrar**, no topo, registre um título que você viu recentemente, com nota e uma resenha curta.
4. Busque um filme ou uma série de que você gosta e abra os detalhes.
5. Volte ao **Para você** e veja se as sugestões mudaram. Depois, abra o **Diário** e a aba **Em números**.
6. Abra a Comunidade e veja os registros das outras pessoas.
7. Responda às perguntas abaixo, no canal combinado para o teste.

## Perguntas

1. As sugestões combinaram com o seu gosto? (1 a 5)
2. Algo deu erro ou confundiu você? O quê?
3. O que você mudaria?

## Depois do teste

Registre numa issue do teste:

- data, número de participantes e forma do teste (endereço publicado ou uma máquina);
- print do Painel, com a taxa total e por grupo;
- resumo das respostas e os problemas encontrados, com o link do cartão de cada um.

Na análise da taxa de aceitação, um título só conta como exibido quando pelo menos metade do card fica 1 segundo na
tela, e o feed só traz mais sugestões quando a pessoa clica em **Ver mais sugestões**. A comparação entre os grupos usa
só as sugestões personalizadas, sem as "Em alta".

## Análise (Bárbara)

O teste A/B acabou na entrega final (D29): desde 26/11/2026, todo mundo recebe o híbrido. O `ab_group` ficou no banco
como histórico, então a comparação por grupo só vale para os dados de até 26/11.

O painel da administração mostra a taxa de todo mundo, a das sugestões personalizadas e a **satisfação**: das
sugestões aceitas que depois ganharam nota, quantas ficaram com 3,5 ou mais. A aceitação mede interesse; a satisfação,
se a pessoa gostou. No painel, uma reação só conta se vier até 7 dias depois de a sugestão aparecer. A consulta abaixo
é para análises por fora do painel e não aplica essa janela, por isso os números podem sair um pouco maiores.

```sql
-- Aceitação e satisfação por grupo, só com sugestões personalizadas e pessoas reais
with pessoas as (
  select id, ab_group from users
  where role = 'user' and not is_synthetic and email <> 'demo@tastory.dev'
),
exibidas as (
  select distinct e.user_id, e.media_id, p.ab_group
  from rec_events e join pessoas p on p.id = e.user_id
  where e.action = 'shown' and e.strategy <> 'trending'
),
aceitas as (
  select distinct user_id, media_id from rec_events where action in ('want', 'seen')
)
select
  x.ab_group as grupo,
  count(distinct x.user_id) as pessoas,
  count(*) as exibidas,
  count(a.user_id) as aceitas,
  round(100.0 * count(a.user_id) / nullif(count(*), 0), 1) as aceitacao_pct,
  count(d.rating) as aceitas_com_nota,
  round(avg(d.rating)::numeric, 2) as nota_media,
  round(100.0 * count(*) filter (where d.rating >= 3.5) / nullif(count(d.rating), 0), 1) as satisfacao_pct
from exibidas x
left join aceitas a on a.user_id = x.user_id and a.media_id = x.media_id
left join diary_entries d on d.user_id = x.user_id and d.media_id = x.media_id and a.user_id is not null
group by x.ab_group
order by x.ab_group;
```

No servidor:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.production exec -T db psql -U tastory tastory < analise.sql
```

| Grupo | Pessoas | Exibidas | Aceitas | Aceitação | Aceitas com nota | Nota média | Satisfação |
|---|---|---|---|---|---|---|---|
| A (híbrido) | | | | | | | |
| B (só conteúdo) | | | | | | | |

Com 6 pessoas, os números são ilustrativos (D15): apresente-os como prova de que a medição funciona, ao lado do teste com o
MovieLens. A satisfação terá poucos casos, porque a nota é opcional; ela entra como próximo passo (RFF04).

Para um erro que atrapalha a demonstração, crie um cartão com a etiqueta `Bug` no Trello e avise a equipe no mesmo dia.
