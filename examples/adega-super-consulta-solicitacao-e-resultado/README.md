# Adega: Super consulta com filtros

Caso real do aplicativo Adega, conduzido pelo Arquiteto da Fábrica Agêntica V2. As rodadas 1 e 2 foram mostradas ao Elienaldo antes de qualquer código. A rodada 3 está em andamento.

## Entrada do teste

Pedido do Elienaldo em 26/11/2026, por voz, registrado pelo Arquiteto. No registro original aparece "Dega", que depois foi corrigido para Adega.

> Super consulta no sistema Dega com múltiplos filtros e formas de pesquisa: por nome, por destilaria, por engarrafadora (com ordenação e filtro por engarrafadora), ABV maior que 50%, bourbons da adega e uísques NAS (sem idade declarada). ANTES de propor ou implementar qualquer coisa, pesquisar no próprio sistema Dega as funcionalidades existentes de consulta, agrupamentos, filtros e sugestões adicionais que possam entrar nessa super consulta, além do que o humano citou. Usar a skill de cenários visuais para o humano se sentir dentro da solução projetada antes de qualquer linha de código ou protótipo, validando se é o que ele espera do sistema Dega.

## Resultado ilustrado

A skill gerou uma página com quadros ilustrados, sempre com a mesma pessoa, suas garrafas e o laptop. As imagens ficam em [adega-super-consulta-rodada-1](../adega-super-consulta-rodada-1/README.md), sem cópia duplicada aqui.

### Rodada 1

![Pessoa de suéter ferrugem percorre com o dedo uma lista de papel muito longa, com prateleiras de garrafas atrás.](../adega-super-consulta-rodada-1/01-quadro-hoje-lista.jpg)

![A mesma pessoa segura uma garrafa e olha um laptop com a tela vazia, prateleiras de garrafas ao fundo.](../adega-super-consulta-rodada-1/02-quadro-hoje-vazio.jpg)

![A mesma pessoa olha um desenho de garrafa, com garrafas, frascos pequenos e cartões separados na mesa.](../adega-super-consulta-rodada-1/03-quadro-hipotese-pilhas.jpg)

![A mesma pessoa segura duas garrafas. Uma tem etiqueta em branco no gargalo. A outra tem um rabisco ilegível.](../adega-super-consulta-rodada-1/05-quadro-lacuna-idade.jpg)

| Quadro | O que acontece |
| --- | --- |
| 1 · Hoje | A lista do Estoque é longa. |
| 2 · Hoje | A busca pela destilaria volta vazia, porque a busca atual só olha o nome. |
| 3 · Hipótese | Só garrafas, ou garrafa, dose e desejo na mesma fila. |
| 4 · Lacuna | Garrafas NAS: uma com a idade vazia e outra com um texto que não é número. |

### Rodada 2

![A mesma pessoa lê um papel em branco. Na mesa há só frascos pequenos. As garrafas ficaram na estante.](../adega-super-consulta-rodada-1/06-quadro-frase-doses.jpg)

| Quadro | O que acontece |
| --- | --- |
| 5 · Hipótese | A frase livre "Doses de Springbank" traz só os frascos. |

### Rodada 3

Em andamento.

## Onde estão os arquivos de origem

Repositório Elienaldo/Adega, branch `feat/20261126-super-consulta-dega-cenarios-visuais`, pasta `.specs/features/feat-super-consulta-dega-cenarios-visuais/research/cenarios/`. A rodada 2 entrou no commit `71bb6a1`.
