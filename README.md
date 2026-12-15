# Simulador LABSEP

Bancada virtual do Laboratório de Sistemas de Energia Elétrica (ENE0073) da
Universidade de Brasília. O programa reproduz a bancada EQUACIONAL usada nas
aulas, com fotografias dos aparelhos reais, e permite montar os circuitos dos
Experimentos 1 a 9 ligando cada cabo de um borne a outro. As leituras dos
instrumentos são calculadas a partir do circuito que foi efetivamente montado.

![Figura 2 do Experimento 4 (carga em delta desequilibrada) montada e energizada](img/bancada.png)

<p align="center">
  <a href="https://github.com/juanmarco1999/Labsep_bancadavirtual_releases/releases/latest/download/SimuladorLABSEP_setup.exe">
    <img src="img/botao-download.svg" alt="Baixar o Simulador LABSEP para Windows" width="580">
  </a>
  <br>
  <sub>Também disponível em <a href="../../releases/latest">versão portátil</a>, sem instalação ·
  <a href="https://simuladorlabsep.juanmarcosilva.com">página do projeto</a></sub>
</p>

## Visão geral

| | |
|---|---|
| Disciplina | ENE0073, Laboratório de Sistemas de Energia Elétrica |
| Conteúdo | Experimentos 1 a 9 (Blocos 1 a 4) |
| Montagens dos roteiros | 51 figuras das apostilas, reproduzidas borne a borne |
| Tabelas dos roteiros | 70, com conferência célula a célula |
| Cálculo | análise nodal do circuito montado, em regime senoidal, incluindo a carga dos instrumentos e o modelo térmico das lâmpadas |
| Verificação | 3.158 testes automáticos; dois verificadores independentes (1.579 e 359 conferências, sem falha); comparação com medições feitas na bancada real |
| Plataforma | Windows 64 bits, instalação na pasta do usuário, uso offline |

## Objetivo

A prova prática do Labsep é feita na bancada, com tempo limitado e o roteiro
impresso. O simulador permite ensaiar antes da aula: identificar os aparelhos,
decidir onde cada instrumento entra, montar o circuito da figura e conferir se
as leituras fazem sentido. Ele não substitui a bancada; serve de preparação
para ela.

## Roteiro de avaliação (cerca de dez minutos)

1. Instale com o `SimuladorLABSEP_setup.exe` da [última versão](../../releases/latest)
   e abra o programa pelo atalho «Simulador LABSEP».
2. Na aba **Bancada**, escolha uma figura no seletor de montagens (por exemplo,
   «Exp 4 · Fig 2») e clique em «Ligar bancada». Os instrumentos passam a
   indicar os valores daquela montagem.
3. Pressione **F9** para abrir a apostila do experimento ao lado da mesa e
   compare o desenho com a montagem.
4. Pressione **F8** para abrir o passo a passo, que monta outra figura cabo por
   cabo.
5. Retire um cabo ou mude um borne de lugar e use *Ferramentas → Analisar
   montagem* (Ctrl+D). O laudo indica o defeito, onde ele está e como corrigir.
6. Na aba **Experimentos**, escolha uma figura e clique em «Começar na
   bancada». A mesa recebe os aparelhos da figura sem nenhum cabo; monte e
   clique em «Conferir».
7. Na aba **Tabelas**, abra uma tabela do roteiro e confira os valores. Na aba
   **Prova**, sorteie uma prova e corrija as questões.

A tecla **F1** lista todos os atalhos e gestos da mesa. Um aparelho que não
está na mesa é trazido pelo botão direito sobre uma área vazia, em «Pôr na
mesa».

## Funcionalidades

### Montagem

Os cabos são ligados arrastando de um borne a outro, e um plugue pode ser
empilhado na traseira de outro, como na bancada real. A cor do cabo, a
potência de cada lâmpada e a posição de cada chave são escolhidas pelo aluno.
Ao passar o mouse sobre um borne, todos os pontos do mesmo nó elétrico ficam
destacados. A montagem é salva automaticamente e pode ser gravada em arquivo
`.labsep`.

A apostila de cada experimento acompanha o programa e pode ser aberta ao lado
da mesa (F9).

![Apostila do Experimento 3 aberta ao lado da montagem da Figura 1](img/apostila.png)

### Montagens dos roteiros e passo a passo

O seletor contém as 51 figuras das apostilas: cargas em série e em paralelo,
correção do fator de potência, estrela e delta (equilibradas, desequilibradas,
com e sem neutro), transformador monofásico, autotransformador, banco
trifásico, linha de transmissão e componentes simétricas. Cada montagem segue o
desenho da apostila, inclusive a cor dos cabos e a posição dos instrumentos.

O passo a passo (F8) monta qualquer uma dessas figuras cabo por cabo, com
velocidade ajustável e avanço manual.

![Passo a passo montando a Figura 2 do Experimento 2 (R, L e C em paralelo)](img/passo-a-passo.png)

### Instrumentos

Os aparelhos são os do laboratório, modelados a partir dos manuais:

- multímetro Minipa ET-1505, com as faixas, a resolução e a exatidão do
  fabricante, fusível de 500 mA no borne VΩmA e indicação de polaridade em CC;
- wattímetros analógicos ENGRO MOD.71, com comutador, multiplicador e ponteiro
  no batente quando a potência medida é negativa;
- wattímetro digital Instrutherm WD-960, voltímetro analógico ENGRO MOD. 70,
  transformador TELTRAN, reostato ELETELE e osciloscópio Instrutherm OD-265.

![Figura 5 do Experimento 5 (regulação) com o WD-960, o transformador TELTRAN e o reostato ELETELE](img/transformadores.png)

O osciloscópio mede a defasagem entre primário e secundário nos grupos de
ligação do Experimento 7.

![Osciloscópio OD-265 no banco estrela-delta do Experimento 7](img/osciloscopio.png)

### Exercícios com as figuras

A aba **Experimentos** transforma cada uma das 51 figuras em um exercício. Ao
começar, a bancada fica desligada e recebe apenas os aparelhos da figura, sem
cabos. O cartão ao lado mostra o desenho recortado da apostila. Ao conferir, o
programa compara a ligação montada com a da figura (quais bornes estão no mesmo
nó elétrico) e lista o que falta e o que sobra.

![Aba Experimentos com a lista das figuras e o desenho da apostila](img/experimentos.png)

### Tabelas do relatório

As 70 tabelas dos roteiros estão disponíveis com as fórmulas usadas, dicas,
conferência por célula, linha ou tabela inteira, e exportação em CSV, Markdown
ou PDF. A lista de tabelas pode ser recolhida para deixar só o preenchimento.

![Tabela guiada com o formulário e a conferência](img/tabela.png)

### Análise da montagem

*Ferramentas → Analisar montagem* percorre o circuito, indica com qual figura
da apostila a montagem se parece e lista cada defeito com a gravidade, o local
(com o nome que aparece na mesa) e a forma de corrigir. Há 63 tipos de defeito
catalogados.

![Laudo da análise com o defeito descrito em cartão](img/analise.png)

### Prova

A aba **Prova** sorteia provas práticas no formato da avaliação da disciplina e
corrige cada questão com nota, a partir do estado elétrico da bancada. Também
há um conjunto de questões teóricas sobre estrela e delta e um treino de
diagnóstico, em que um defeito é escondido na montagem para ser encontrado com
medições. O simulado cronometrado aplica o desconto por atraso.

![Aba Prova com uma questão aberta](img/prova.png)

## Conteúdo coberto

| Bloco | Experimentos |
|---|---|
| 1 | 1. Cargas em série · 2. Paralelo e fator de potência |
| 2 | 3. Carga em estrela · 4. Carga em delta |
| 3 | 5. Transformador monofásico · 6. Paralelismo e autotransformador · 7. Banco trifásico |
| 4 | 8. Linha de transmissão · 9. Componentes simétricas |

A apostila da linha de transmissão traz «Experimento 9» no cabeçalho. No
programa ela aparece como Experimento 8, que é a sua posição no bloco.

## Modelo de cálculo e validação

Cada leitura é obtida resolvendo o circuito montado por análise nodal em
fasores. Ao trocar uma lâmpada, abrir uma chave ou mudar a tensão de uma fonte,
o circuito é resolvido novamente. A lâmpada tem modelo térmico, de modo que a
resistência do filamento depende da tensão aplicada. Os instrumentos entram no
circuito como carga: a bobina de tensão do wattímetro e a impedância de entrada
do voltímetro alteram, ainda que pouco, as correntes medidas.

A validação foi feita em três frentes:

- 3.158 testes automáticos cobrindo o cálculo, as montagens, as tabelas, a
  análise de defeitos e a interface;
- dois verificadores escritos à parte, que refazem as contas por outro caminho
  e comparam com o programa: 1.579 conferências nos Experimentos 1 a 7 e 359
  nos Experimentos 8 e 9, todas sem divergência;
- comparação com medições feitas na bancada do laboratório nos Experimentos 1,
  3, 4 e 5.

Onde a apostila não fornece um valor, como alguns parâmetros do transformador,
o programa usa uma estimativa. Esses valores estão identificados e podem ser
alterados em *Ferramentas → Ajustes da bancada*.

## Limitações

O simulador não reproduz mau contato, plugue frouxo, variação da rede durante a
aula nem o tempo real de montagem. Os parâmetros a vazio e de curto-circuito do
transformador ainda são estimados, e a pinagem do reostato depende de uma
confirmação na bancada. Não é material oficial da UnB nem do departamento.
Erros podem ser relatados em [issues](../../issues), descrevendo o que foi
feito e o que se esperava.

## Instalação

Na página de [versões](../../releases/latest) há dois arquivos:

| Arquivo | Uso |
|---|---|
| `SimuladorLABSEP_setup.exe` | instala o programa, cria o atalho e associa os arquivos `.labsep` |
| `SimuladorLABSEP-X.Y.Z-portatil.zip` | executa sem instalar: basta descompactar e abrir o `.exe` |

A instalação é feita na pasta do usuário, sem permissão de administrador.
Instalar uma versão nova sobre a anterior preserva os ajustes, as montagens
salvas e o progresso dos exercícios.

O programa não depende de internet. A única função que usa a rede é a consulta
de versões novas, feita no máximo uma vez por dia e que pode ser desligada.
Antes de instalar uma atualização, o programa confere o SHA-256 do arquivo
baixado com o `SHA256.txt` publicado; se não coincidir, o arquivo é apagado.

Para conferir um download manualmente, no PowerShell:

```powershell
Get-FileHash .\SimuladorLABSEP_setup.exe -Algorithm SHA256
```

O resultado deve ser igual ao valor da linha correspondente no `SHA256.txt`.

## Autoria

Desenvolvido por **Juan Marco Bernardos Souza e Silva**
([@juanmarco1999](https://github.com/juanmarco1999)), aluno de Engenharia
Elétrica da Universidade de Brasília, para uso acadêmico.

Este repositório distribui o programa: instalador, versão portátil e resumos
SHA-256 de cada versão. O código-fonte é mantido em repositório privado.

<p align="center">
  <a href="https://github.com/juanmarco1999/Labsep_bancadavirtual_releases/releases/latest/download/SimuladorLABSEP_setup.exe">
    <img src="img/botao-download.svg" alt="Baixar o Simulador LABSEP para Windows" width="580">
  </a>
  <br>
  <sub>Também disponível em <a href="../../releases/latest">versão portátil</a>, sem instalação ·
  <a href="https://simuladorlabsep.juanmarcosilva.com">página do projeto</a></sub>
</p>
