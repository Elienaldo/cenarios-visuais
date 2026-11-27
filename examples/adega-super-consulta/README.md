# Super consulta com filtros no Adega

**Caso real** do aplicativo Adega, conduzido pelo Arquiteto da Fábrica Agêntica V2. A skill passou por três rodadas com o Elienaldo antes de qualquer código. A rodada 3 é a versão final dos quadros.

## Entrada

> Super consulta no Adega com múltiplos filtros e formas de pesquisa: por nome, por destilaria, por engarrafadora (com ordenação e filtro por engarrafadora), ABV maior que 50%, bourbons da adega e uísques NAS (sem idade declarada). ANTES de propor ou implementar qualquer coisa, pesquisar no próprio Adega as funcionalidades existentes de consulta, agrupamentos, filtros e sugestões adicionais que possam entrar nessa super consulta, além do que o humano citou. Usar a skill de cenários visuais para o humano se sentir dentro da solução projetada antes de qualquer linha de código ou protótipo, validando se é o que ele espera do Adega.

## Resultado ilustrado

A skill gerou uma página com quadros ilustrados, sempre com a mesma pessoa, suas garrafas e o laptop.

### Rodada 1

![Pessoa de suéter ferrugem percorre com o dedo uma lista de papel muito longa, com prateleiras de garrafas atrás.](01-quadro-hoje-lista.jpg)

![A mesma pessoa segura uma garrafa e olha um laptop com a tela vazia, prateleiras de garrafas ao fundo.](02-quadro-hoje-vazio.jpg)

![A mesma pessoa olha um desenho de garrafa, com garrafas, frascos pequenos e cartões separados na mesa.](03-quadro-hipotese-pilhas.jpg)

![A mesma pessoa segura duas garrafas. Uma tem etiqueta em branco no gargalo. A outra tem um rabisco ilegível.](04-quadro-lacuna-idade.jpg)

| Quadro | O que acontece |
| --- | --- |
| 1 · Hoje | A lista do Estoque é longa. |
| 2 · Hoje | A busca pela destilaria volta vazia, porque a busca atual só olha o nome. |
| 3 · Hipótese | Só garrafas, ou garrafa, dose e desejo na mesma fila. |
| 4 · Lacuna | Garrafas NAS: uma com a idade vazia e outra com um texto que não é número. |

### Rodada 2

![A mesma pessoa lê um papel em branco. Na mesa há só frascos pequenos. As garrafas ficaram na estante.](05-quadro-frase-doses.jpg)

| Quadro | O que acontece |
| --- | --- |
| 5 · Hipótese | A frase livre "Doses de Springbank" traz só os frascos. |

### Rodada 3

Versão final da página, com a research fechada. Ela tem sete quadros e usa as seis imagens desta pasta. O quadro 4 é feito com cards em HTML e não é imagem; ele aparece na captura da página inteira, no fim desta seção.

![Três cards iguais, com as palavras Garrafa, Dose e Desejo, e um quarto card apagado de outra engarrafadora.](06-quadro-t-signatory.svg)

| Quadro | O que acontece |
| --- | --- |
| 1 · Hoje | A lista é longa e a pesquisa só olha o nome. Imagem 1. |
| 2 · Hoje | A garrafa está na mão e a tela não a mostra: a busca pela destilaria deixa o Estoque vazio. Imagem 2. |
| 3 · Decidido | As três pilhas entram (garrafas, doses e desejos). O que não estava na mesa continua de fora. Imagem 3. |
| 4 · Decidido | A foto é a do rótulo e a palavra diz o que é: Garrafa, Dose e Desejo usam o mesmo card, ordenados por engarrafadora. Cards em HTML. |
| 5 · Regra fechada | As duas sem número são NAS, e "12 anos" conta como 12. Imagem 4. |
| 6 · Decidido | "Doses de Springbank" só traz as doses. "Tudo da engarrafadora Signatory Vintage" traz os três tipos dessa engarrafadora. Imagens 5 e 6. |
| 7 · Validação | Olhe a fila e diga onde ela mente: perguntas finais sobre a idade 12 e "Doses de 12". |

Legenda da página: faixa contínua no tom de tijolo é o que o Adega faz hoje, faixa contínua verde é decisão fechada, e o suéter ferrugem é sempre a mesma pessoa.

![Captura da página inteira da rodada 3, com os sete quadros em ordem.](pagina-completa-rodada-3.png)
