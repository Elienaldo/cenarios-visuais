# Cenários Visuais

**Ilustre o fluxo, encontre lacunas e valide a experiência antes do código.**

Cenários Visuais é uma skill que ajuda profissionais de produto e engenharia a transformar um relato em uma experiência que o usuário final consegue percorrer e corrigir. Ela é usada na descoberta, quando ainda dá para repensar o fluxo sem investir na implementação.

![Seis quadros ilustrados. No fluxo atual, a paciente é interrompida e precisa ligar para saber qual horário vale. Na proposta, ela vê o horário confirmado ao voltar, escolhe outra opção se necessário e recebe a confirmação da troca.](examples/remarcacao-consulta/storyboard.png)

[Ver o caso completo da remarcação](examples/remarcacao-consulta/README.md).

## Início rápido

### Instalar com `npx`

Com Node.js 22.20 ou superior, execute na pasta do projeto e selecione o agente no instalador.

```sh
npx skills add Elienaldo/cenarios-visuais --skill cenarios-visuais
```

A instalação vale para o projeto atual. Adicione `--global` para usar a skill em vários projetos. [Documentação da CLI `skills`](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

### Instalar manualmente

Baixe ou clone este repositório e instale a pasta [cenarios-visuais](cenarios-visuais/) inteira conforme as instruções do agente. Mantenha o `SKILL.md` e o guia visual juntos. Se o agente não oferecer instalação de skills, forneça os dois arquivos como contexto.

### Usar a skill

Peça ao agente para usar a skill e descreva o que você quer investigar.

```text
Use a skill cenarios-visuais. Quero entender por que uma paciente precisou ligar para a clínica depois de tentar remarcar uma consulta pelo celular.
```

## Quando usar

Use na descoberta quando ainda houver algo a decidir ou validar sobre o que a pessoa precisa, entende ou consegue fazer. Por exemplo, se o envio de um anexo falhar, a pessoa deve tentar de novo antes de concluir ou pode escolher salvar sem ele? Um cenário curto permite mostrar as duas opções e testar se ela entende as consequências.

Dispense para um defeito reproduzível com resultado esperado claro. Por exemplo, se uma imagem anexada some ao reabrir um registro salvo, basta corrigir e verificar se a imagem continua disponível. Se houver também uma decisão em aberto sobre o fluxo, use a skill apenas nesse trecho.

## Como funciona

1. Aceita uma frase, um relato longo ou notas de pesquisa. Pergunta uma coisa por vez quando uma informação ausente muda a história.
2. Reconstrói o percurso atual pela perspectiva da pessoa, da necessidade imediata até o desfecho, incluindo o que ela faz fora do produto.
3. Procura passos implícitos, interrupções e outros pontos de falha. Traduz as lacunas em condições de usabilidade que a equipe pode verificar.
4. Apresenta quadros com legendas curtas e compara o antes com a proposta quando os dois são conhecidos. Quando uma decisão muda o percurso, mostra a consequência.
5. Prepara perguntas para a conversa com o usuário. Identifica o que vem de relato, o que é hipótese e o que ainda precisa de validação.

## Exemplos

### 1. Super consulta com filtros no Adega (caso real)

O Adega é o aplicativo de coleção de whisky do Elienaldo. A feature passou pela skill antes de qualquer código, conduzida pelo Arquiteto da Fábrica Agêntica V2, em três rodadas de quadros com o Elienaldo até a versão final.

**Solicitação**

> Super consulta no Adega com múltiplos filtros e formas de pesquisa: por nome, por destilaria, por engarrafadora (com ordenação e filtro por engarrafadora), ABV maior que 50%, bourbons da adega e uísques NAS (sem idade declarada). ANTES de propor ou implementar qualquer coisa, pesquisar no próprio Adega as funcionalidades existentes de consulta, agrupamentos, filtros e sugestões adicionais que possam entrar nessa super consulta, além do que o humano citou. Usar a skill de cenários visuais para o humano se sentir dentro da solução projetada antes de qualquer linha de código ou protótipo, validando se é o que ele espera do Adega.

**Resultado final da skill**

A página final é um HTML autocontido, com as imagens embutidas: [pagina-final.html](examples/adega-super-consulta/pagina-final.html). O GitHub mostra o código do arquivo, então baixe e abra no navegador. A captura abaixo é dessa página.

<a href="examples/adega-super-consulta/pagina-final.html"><img src="examples/adega-super-consulta/pagina-completa-rodada-3.png" width="100%" alt="Captura da página final da super consulta, com os sete quadros em ordem."></a>

[Ver o caso completo do Adega](examples/adega-super-consulta/README.md).

### 2. Remarcação de consulta pelo celular (caso fictício)

[Remarcação de consulta pelo celular](examples/remarcacao-consulta/README.md), com o relato, a pergunta de descoberta, a comparação visual e as mudanças feitas após o primeiro teste.

## Estrutura do projeto

- [cenarios-visuais/](cenarios-visuais/) — instruções da skill e guia de entrega visual.
- [examples/](examples/) — demonstração ilustrada e exemplos de entrada.
- [docs/](docs/) — proposta inicial e pesquisa de referências.

## Origem da proposta

A ideia nasceu da leitura de *The Product-Minded Engineer*, de Drew Hoskins, do qual vem a estrutura de personagem e simulação. O projeto aplica essa estrutura à descoberta com usuários que precisam reconhecer a própria situação antes de avaliar uma proposta. [Anotações iniciais, pesquisa de referências e proposta da primeira versão](docs/cenarios-de-usuario.md)
