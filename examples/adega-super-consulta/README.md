# Super consulta com filtros no Adega

**Caso real** do aplicativo Adega, conduzido pelo Arquiteto da Fábrica Agêntica V2. A skill passou por três rodadas com o Elienaldo antes de qualquer código. A rodada 3 é a versão final dos quadros.

## Entrada

> Super consulta no Adega com múltiplos filtros e formas de pesquisa: por nome, por destilaria, por engarrafadora (com ordenação e filtro por engarrafadora), ABV maior que 50%, bourbons da adega e uísques NAS (sem idade declarada). ANTES de propor ou implementar qualquer coisa, pesquisar no próprio Adega as funcionalidades existentes de consulta, agrupamentos, filtros e sugestões adicionais que possam entrar nessa super consulta, além do que o humano citou. Usar a skill de cenários visuais para o humano se sentir dentro da solução projetada antes de qualquer linha de código ou protótipo, validando se é o que ele espera do Adega.

## Resultado

A versão final tem sete quadros, sempre com a mesma pessoa, suas garrafas e o laptop. A research ficou fechada.

| Quadro | O que acontece |
| --- | --- |
| 1 · Hoje | A lista é longa e a pesquisa só olha o nome. |
| 2 · Hoje | A garrafa está na mão e a tela não a mostra: a busca pela destilaria deixa o Estoque vazio. |
| 3 · Decidido | As três pilhas entram (garrafas, doses e desejos). O que não estava na mesa continua de fora. |
| 4 · Decidido | A foto é a do rótulo e a palavra diz o que é: Garrafa, Dose e Desejo usam o mesmo card, ordenados por engarrafadora. |
| 5 · Regra fechada | As duas sem número são NAS, e "12 anos" conta como 12. |
| 6 · Decidido | "Doses de Springbank" só traz as doses. "Tudo da engarrafadora Signatory Vintage" traz os três tipos dessa engarrafadora. |
| 7 · Validação | Olhe a fila e diga onde ela mente: perguntas finais sobre a idade 12 e "Doses de 12". |

Legenda da página: faixa contínua no tom de tijolo é o que o Adega faz hoje, faixa contínua verde é decisão fechada, e o suéter ferrugem é sempre a mesma pessoa.

## Entrega visual

[pagina-final.html](pagina-final.html) é a página final, autocontida, com todas as imagens embutidas. Baixe o arquivo e abra no navegador para ver os quadros como o Elienaldo viu.
