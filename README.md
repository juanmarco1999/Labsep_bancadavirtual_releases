# Simulador LABSEP

A bancada do **Laboratório de Sistemas de Energia Elétrica (ENE0073)** na sua
máquina: os mesmos equipamentos, os mesmos bornes, os mesmos instrumentos — e
os cabos você pluga um a um, como faz na aula. Cobre os **Experimentos 1 a 9**.

![A Figura 2 do Experimento 4 — delta desequilibrado, energizado —, com os três amperímetros de linha um embaixo do outro, como a apostila desenha](img/bancada.png)

**[⬇ Baixar a última versão](../../releases/latest)** · Windows 64 bits · não
pede administrador · funciona sem internet ·
[página do simulador](https://simuladorlabsep.juanmarcosilva.com)

**Novo na 1.30:** a aba **Experimentos** — cada uma das 51 figuras dos
roteiros vira um exercício: a bancada recebe os aparelhos da figura, sem cabo,
você monta como está na apostila (a figura aparece ao lado) e o programa
confere a ligação e diz o que falta. Também: botão direito no vazio da mesa
para **pôr um aparelho** da prateleira, a janela **cabendo num notebook de
1366 px**, barras de rolagem visíveis, menu **Ajuda** com todos os atalhos
(F1), painel lateral em abas, prova em duas colunas e o multímetro ET-1505
desenhado em vetor, nítido em qualquer zoom.
[O que mudou](../../releases/tag/v1.30.0).

## Em resumo

| | |
|---|---|
| **O que é** | um laboratório virtual da disciplina ENE0073: a bancada do Labsep com os aparelhos reais (fotos), montada cabo a cabo |
| **O que cobre** | os **Experimentos 1 a 9** (Blocos 1 a 4): cargas monofásicas, estrela, delta, transformador, autotransformador, banco trifásico, linha de transmissão e componentes simétricas |
| **Fidelidade** | **51 montagens** que reproduzem as figuras das apostilas borne a borne, com a cor do desenho; as **70 tabelas** dos roteiros; os instrumentos com as faixas, a resolução e a exatidão dos manuais |
| **De onde vêm os números** | da análise nodal do circuito montado, em fasores, com a carga dos instrumentos e o modelo térmico das lâmpadas — nada é tabelado |
| **Para aprender** | as **51 figuras como exercício** (montar do zero e conferir), laudo de erros com o conserto, passo a passo, apostila ao lado, prova prática sorteada com nota |
| **Como foi conferido** | **3.156 testes automáticos**; dois verificadores independentes refazem as contas dos Exp 1 a 7 (**1.579 conferências**) e dos Exp 8 e 9 (**359**), sem falha; as leituras foram comparadas com medições feitas na bancada real |
| **Onde roda** | Windows 64 bits, sem administrador e sem internet |

---

## Para professores e monitores: um roteiro de dez minutos

1. Instale com o `SimuladorLABSEP_setup.exe` da [última versão](../../releases/latest)
   (não pede administrador) e abra pelo atalho «Simulador LABSEP».
2. Na aba **Bancada**, escolha uma figura no seletor — por exemplo
   «Exp 4 · Fig 2 — delta desequilibrado (1/2/3)» — e ligue a bancada: os
   instrumentos marcam o que a montagem da apostila marcaria.
3. Aperte **F9** para abrir a apostila do experimento ao lado e compare o
   desenho com a mesa.
4. Aperte **F8**, escolha outra figura e veja o **passo a passo** montá-la cabo
   por cabo.
5. Tire um cabo ou troque um borne de lugar e use **Ferramentas → Analisar
   montagem** (Ctrl+D): o laudo diz o que está errado, onde e como consertar.
6. Na aba **Experimentos**, escolha uma figura e aperte «Começar na bancada»:
   a mesa recebe os aparelhos, sem cabo; monte e aperte «Conferir».
7. Na aba **Tabelas**, confira uma tabela do roteiro célula a célula; na aba
   **Prova**, sorteie uma prova prática e veja a correção com nota.

**F1** mostra todos os atalhos e gestos da mesa. Um aparelho que não está na
mesa vem pelo botão direito no vazio dela → «Pôr na mesa».

Os valores saem da análise do circuito montado, com a carga dos instrumentos e
o modelo térmico das lâmpadas — não de tabelas prontas. Onde a apostila não dá
um número (os parâmetros do transformador, por exemplo), o programa usa uma
estimativa declarada e editável em *Ferramentas → Ajustes da bancada*.
Correções e sugestões são bem-vindas em [issues](../../issues).

## Por que isso existe

A prova prática é numa bancada só, com o tempo contado e o roteiro na mão.
Quem chega sem ter montado antes gasta metade da aula descobrindo onde vai o
amperímetro — e a outra metade desconfiando do número que leu. Aqui dá para
errar à vontade, na véspera, de madrugada, quantas vezes precisar.

Foi feito por um aluno da disciplina, para a turma da disciplina.

## O que dá para fazer

**Montar olhando a apostila.** *Exibir → Apostila ao lado* (F9) abre o PDF do
experimento num painel ao lado da mesa: o circuito de um lado, os cabos do
outro. As apostilas dos Experimentos 1 a 9 vêm dentro do programa.

![A apostila do Experimento 3 aberta ao lado da montagem da Figura 1](img/apostila.png)

**Montar.** Arraste de um borne a outro para ligar um cabo. Empilhe plugues na
traseira de outro plugue, que é como se faz um nó de três na bancada de
verdade. Escolha a cor do fio, a potência de cada lâmpada, a posição de cada
chave. O que não pode ser ligado não liga, e o que pode dá o que daria na
mesa. Passe o mouse num borne e tudo o que está no mesmo nó elétrico acende
junto. A montagem se salva sozinha a cada mudança, e ao abrir o programa
oferece continuar de onde parou; Desfazer e Refazer ficam sempre à vista.

**Ver como se monta.** O **passo a passo** (F8) escolhe uma figura e a monta
cabo por cabo, com velocidade ajustável, pausa e passo manual — o último passo
é a montagem pronta. Um Ctrl+Z desfaz tudo de uma vez.

![O passo a passo montando a Figura 2 do Experimento 2, R ∥ L ∥ C](img/passo-a-passo.png)

**Ou partir da figura pronta.** São **51 montagens** dos roteiros no seletor,
armadas cabo por cabo como o desenho manda — estrela, delta, equilibrado,
desequilibrado, neutro aterrado, correção de fator de potência, os
transformadores, a linha de transmissão e as componentes simétricas. Cada
instrumento fica no borne e no lugar em que a figura o põe, e nenhum cabo
passa por cima de visor, mostrador, bocal ou de outro aparelho.

![A Figura 5 do Experimento 5 — regulação —, com o wattímetro digital WD-960, o transformador TELTRAN e o reostato ELETELE da bancada](img/transformadores.png)

**Medir.** Os multímetros são o **Minipa ET-1505** da bancada, com as faixas
da proposta técnica do fabricante: a leitura sai com a resolução da faixa
(6000 contagens), mostra `OL` quando estoura e tem a incerteza declarada; o
visor é desenhado segmento a segmento, acende todos eles por um instante ao
sair do OFF, congela com HOLD e acende a luz de fundo quando se segura o
botão. O borne VΩmA tem o fusível de 500 mA do aparelho. O wattímetro digital
**Instrutherm WD-960** mostra a potência ativa no visor grande e, no pequeno,
o fator de potência, a tensão ou a corrente. Os wattímetros ENGRO MOD.71 têm o ponteiro, o comutador e o
multiplicador — inclusive o ponteiro parado no batente quando a potência é
negativa. A chave manda no que o visor mostra: em V⎓ numa bancada CA ele marca
zero, e em CC a ponta trocada lê negativo. O voltímetro analógico ENGRO
MOD. 70 tem ponteiro com inércia, e é nele que se vê o golpe indutivo. O
osciloscópio é o Instrutherm OD-265 do laboratório, com a medida de fase dos
grupos de ligação do Experimento 7.

![O OD-265 no banco Y-Δ do Experimento 7, com a AT no CH1 e a BT no CH2](img/osciloscopio.png)

A tensão da rede do laboratório nem sempre é 220 V: em *Ajustes* dá para
dizer quanto ela está, e o teto das fontes acompanha.

**Descobrir onde o instrumento entra.** Botão direito num cabo e o programa diz
qual corrente passa ali com o nome da coluna da tabela — *a corrente de linha
da fase V*, *a corrente de fase do ramo UV*, *a corrente de neutro* —, e põe o
amperímetro em série, mostrando o gesto inteiro. Voltímetro é pelo borne, e
entra em paralelo sem desfazer nada.

**Preencher as tabelas do relatório.** As **70 tabelas** dos roteiros estão no
programa, com as fórmulas, dica, conferência célula a célula, valor revelado
quando você desistir e exportação em CSV, Markdown ou PDF.

![As tabelas guiadas, com o formulário e a conferência](img/tabela.png)

**Saber o que está errado antes de valer nota.** *Ferramentas → Analisar
montagem* (Ctrl+D) percorre o circuito, diz qual figura da apostila a mesa
lembra e o que falta para ficar igual, e lista cada defeito num cartão: a
gravidade, **onde** está com o nome que se lê na mesa, **como consertar** e
por quê — são **63 achados** catalogados, em ordem de conserto.

![O laudo: o que você montou, o que falta para ficar como a figura e o defeito em cartão](img/analise.png)

**Montar cada figura do roteiro, do zero.** A aba *Experimentos* lista as
**51 figuras** dos Experimentos 1 a 9. Escolhida uma, o cartão mostra a figura
recortada da apostila e o que vai para a mesa; «Começar na bancada» limpa a
mesa, desliga a bancada e põe ali os aparelhos da figura, sem cabo, com as
lâmpadas fora dos bocais. Você monta como o desenho manda e aperta
«Conferir»: a comparação é pela **ligação** — que borne está no mesmo nó de
qual —, não pela posição dos aparelhos, e o resultado diz o que falta e o que
sobra com o nome que se lê na mesa. O progresso marca cada figura feita, e as
que foram feitas com o passo a passo ficam anotadas.

![A aba Experimentos: a lista das figuras e o cartão com a figura da apostila](img/experimentos.png)

**Treinar do jeito difícil.** A aba *Prova* sorteia uma prova prática e corrige
com nota, questão a questão, dizendo qual borne ficou ligado errado; o tipo
*Teoria* traz dez questões de estrela e delta, de conta ou de escolha, com a
resolução depois de corrigir; o *treino de diagnóstico* esconde um defeito na
montagem e pede que você o encontre medindo.

![A aba Prova](img/prova.png)

## O que ele cobre

| Bloco | Experimentos |
|---|---|
| 1 | 1 · cargas em série · 2 · paralelo e fator de potência |
| 2 | 3 · carga em estrela · 4 · carga em delta |
| 3 | 5, 6 e 7 · transformador monofásico, autotransformador e banco trifásico |
| 4 | 8 · linha de transmissão · 9 · componentes simétricas |

O PDF da linha de transmissão diz «Experimento 9» no cabeçalho; no programa
ela é o 8, a ordem do bloco.

## De onde vêm os números

De uma análise do circuito, não de uma tabela. Cada leitura sai da solução da
malha por análise nodal em fasores — troque uma lâmpada, uma chave ou a tensão
da fonte e a conta é refeita. A lâmpada tem modelo térmico, então a resistência
dela muda com a tensão, e é por isso que três lâmpadas em série não dão um
terço do brilho.

Os instrumentos entram no circuito como carga de verdade — a bobina de tensão
do wattímetro puxa 220 µA, o voltímetro tem 10 MΩ —, e é por isso que a
corrente de linha não é exatamente √3 vezes a de fase.

## Baixar e instalar

Vá em **[Releases](../../releases/latest)** e pegue um dos dois:

| arquivo | para quê |
|---|---|
| `SimuladorLABSEP_setup.exe` | instala, cria o atalho e abre os arquivos `.labsep` |
| `SimuladorLABSEP-X.Y.Z-portatil.zip` | roda sem instalar — descompacte e abra o `.exe` |

A instalação é na pasta do usuário: **não pede administrador** e não mexe no
sistema. Instalar por cima de uma versão anterior preserva ajustes, montagens
salvas, calibração e o progresso das figuras. Montagens `.juan` de versões
anteriores continuam abrindo.

O programa **não precisa de internet** para nada do que faz — a única coisa que
usa rede é a procura por versão nova, e ela pode ser desligada.

## Ele avisa quando sai versão nova

O simulador pergunta aqui, sozinho, no máximo uma vez por dia, e mostra o que
mudou antes de baixar qualquer coisa. Você decide: baixar, deixar para depois,
pular aquela versão ou desligar o aviso de vez. Também dá para perguntar na
hora, em **Ajuda → Procurar atualizações…**

Antes de instalar o que baixou, ele **confere o SHA-256** do arquivo contra o
`SHA256.txt` publicado na versão. O que não bate é apagado e nada é executado.

## Conferir o download você mesmo

Cada versão traz um `SHA256.txt`. No PowerShell:

```powershell
Get-FileHash .\SimuladorLABSEP_setup.exe -Algorithm SHA256
```

O valor tem de ser igual ao da linha correspondente do arquivo.

## O que ele não é

Não substitui a bancada nem a leitura do roteiro impresso: a mesa real tem
contato ruim, plugue solto, professor perguntando e o relógio andando, e nada
disso cabe numa tela. O simulador serve para você chegar à aula sabendo o que
vai fazer.

Também **não é material oficial** da UnB nem do departamento. É trabalho de
aluno, e pode conter erro — se achar um, abra uma [issue](../../issues)
dizendo o que você fez e o que esperava. Isso ajuda a turma toda.

## Autoria

Criado por **Juan Marco Bernardos Souza e Silva**
([@juanmarco1999](https://github.com/juanmarco1999)), aluno de Engenharia
Elétrica da UnB. Uso acadêmico.

Este repositório existe só para distribuir o programa — aqui ficam o
instalador, a versão portátil e os resumos SHA-256 de cada versão. O
código-fonte é privado.
