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

- [Remarcação de consulta pelo celular](examples/remarcacao-consulta/README.md) — caso fictício com o relato, a pergunta de descoberta, a comparação visual e as mudanças feitas após o primeiro teste.
- [Acompanhar um pedido sem confirmação](examples/entradas.md) — exemplo de entrada curta que pede investigação antes dos quadros.
- [Retomar o envio de um comprovante](examples/entradas.md#retomar-o-envio-de-um-comprovante) — exemplo de relato mais detalhado e do que ainda precisa ser esclarecido.
- [Adega: Super consulta, rodada 1](examples/adega-super-consulta-rodada-1/README.md) — caso real com as sete imagens da página de cenários, numeradas de 1 a 7 na ordem em que aparecem.
- [Adega: Super consulta, solicitação e resultado](examples/adega-super-consulta-solicitacao-e-resultado/README.md) — caso real com o pedido em cima e o resultado da skill embaixo: rodada 1 com quatro quadros, rodada 2 com a frase livre "Doses de Springbank" e rodada 3 em andamento.

## Estrutura do projeto

- [cenarios-visuais/](cenarios-visuais/) — instruções da skill e guia de entrega visual.
- [examples/](examples/) — demonstração ilustrada e exemplos de entrada.
- [docs/](docs/) — proposta inicial e pesquisa de referências.

## Origem da proposta

A ideia nasceu da leitura de *The Product-Minded Engineer*, de Drew Hoskins, do qual vem a estrutura de personagem e simulação. O projeto aplica essa estrutura à descoberta com usuários que precisam reconhecer a própria situação antes de avaliar uma proposta. [Anotações iniciais, pesquisa de referências e proposta da primeira versão](docs/cenarios-de-usuario.md)
