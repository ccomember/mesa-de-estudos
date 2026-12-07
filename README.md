# Mesa de Estudos

Comandos prontos para estudar a sua carteira de ações no **ChatGPT** ou no **Claude**. É de graça, sem cadastro, e funciona na sua própria conta.

**Página com botão de copiar:** https://ccomember.github.io/mesa-de-estudos/

## Como usar (3 passos)
1. Copie o texto do arquivo [`configuracao-completa.txt`](configuracao-completa.txt).
2. Abra uma **conversa nova** no ChatGPT ou no Claude e cole como primeira mensagem. Ele responde "Mesa pronta".
3. Use os comandos. Ex.: mande o print da carteira (com os valores escondidos) e escreva `/raiox`.

Quer deixar fixo? No ChatGPT: **Configurações → Personalização → Instruções personalizadas** e cole o [`configuracao-curta.txt`](configuracao-curta.txt). Ou crie um **Projeto** (ChatGPT ou Claude) e cole a configuração completa nas instruções dele.

**Dicas**
- No ChatGPT, digitar "/" pode abrir um menu: digite o comando inteiro com espaço depois e, se o menu abrir, aperte Esc.
- Antes de mandar o print, corte nome, CPF, número da conta e saldo.
- No Claude, os comandos visuais saem como tabela ou quadro (ele não gera foto).

## Comandos

### Do vídeo
| Comando | O que faz | Exemplo |
|---|---|---|
| `/raiox` | Mostra o peso de cada setor e onde você está concentrado demais. | `Mande o print da carteira (valores escondidos) e escreva /raiox` |
| `/precomedio` | Mostra o prêmio baixando o seu preço médio mês a mês. | `/precomedio PETR4 300 32,50 0,50` |
| `/explica12` | Explica como se você tivesse 12 anos e te testa com 3 perguntas. | `/explica12 venda coberta` |
| `/flashcards` | 8 flashcards para estudar no celular, com quiz. | `/flashcards opções` |

### Visuais
| Comando | O que faz | Exemplo |
|---|---|---|
| `/mapamental` | Mapa mental do tema. | `/mapamental opções` |
| `/fluxograma` | Fluxograma passo a passo. | `/fluxograma venda coberta até o vencimento` |
| `/quadrinhos` | História em quadrinhos de 6 quadros. | `/quadrinhos o que é exercício` |
| `/infografico` | Infográfico de uma página. | `/infografico venda de PUT` |

### Simulações
| Comando | O que faz | Exemplo |
|---|---|---|
| `/cenarios` | Resultado no vencimento se a ação cai, fica parada ou sobe. | `/cenarios (ele pergunta os dados da operação)` |
| `/vendacoberta` | Prêmio, retorno, preço efetivo e ponto de equilíbrio. | `/vendacoberta VALE3 100 60 62 1,20 18/12` |
| `/vendaput` | Dinheiro reservado, preço efetivo de compra e cenários. | `/vendaput BBAS3 500 21,50 22 0,60 18/12` |
| `/cdi` | Prêmio em % ao mês comparado com o CDI. | `/cdi 0,80 40 21` |
| `/renda` | Quanto de carteira para uma renda por mês, com as premissas à vista. | `/renda 3000` |
| `/queda` | Quanto a carteira cai se o mercado ou o maior setor cair. | `/queda 20%` |
| `/rolagem` | Como rolar uma opção, com números. | `/rolagem` |
| `/exercicio` | O que acontece no exercício, passo a passo. | `/exercicio` |
| `/dividendos` | Dividend yield médio da sua carteira. | `/dividendos` |

### Entender
| Comando | O que faz | Exemplo |
|---|---|---|
| `/glossario` | 15 termos com exemplo em reais. | `/glossario opções` |
| `/callxput` | Tabela comparando CALL e PUT. | `/callxput` |
| `/grade` | Lê a grade de opções que você colar. | `/grade (cole os dados da grade)` |
| `/gregas` | Delta, theta e vega em linguagem simples. | `/gregas` |
| `/volatilidade` | Quando uma opção está cara ou barata. | `/volatilidade` |
| `/noticia` | O que uma notícia muda para quem tem ações e opções. | `/noticia (cole a notícia)` |
| `/balanco` | Os 5 números que importam num resultado. | `/balanco ITUB4` |
| `/empresa` | Roteiro de estudo de uma empresa. | `/empresa WEGE3` |

### Rotina e disciplina
| Comando | O que faz | Exemplo |
|---|---|---|
| `/plano30` | Plano de estudo de 30 dias, 15 minutos por dia. | `/plano30` |
| `/diario` | Modelo de diário de operações. | `/diario` |
| `/checklist` | 10 itens antes de abrir uma operação. | `/checklist` |
| `/erros` | Os 10 erros mais caros de quem começa. | `/erros` |
| `/vencimento` | Quando vencem as opções e o que olhar na semana. | `/vencimento` |
| `/revisao` | Revisão semanal guiada da carteira. | `/revisao` |
| `/quiz` | 10 perguntas, uma por vez, com correção. | `/quiz venda coberta` |
| `/perguntas` | 5 perguntas para levar para a aula ao vivo. | `/perguntas` |
| `/resumo` | Resume a conversa em 5 aprendizados. | `/resumo` |
| `/continuar` | Volta ao quiz que ficou pela metade. | `/continuar` |

---
Iggo Malcher · Capital com Opções. Conteúdo educativo: os comandos servem para estudar e entender a própria carteira, não são recomendação de compra ou venda. Investir em ações e opções envolve risco de perda. Confira as contas: a IA pode errar.
