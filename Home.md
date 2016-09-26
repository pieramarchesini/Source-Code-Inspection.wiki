# Ticket Machine - Inspeção Prof. Calebe de Paula Bianchini

1. [Engenharia de Requisitos](#engReq)
2. [Projeto Orientado a Objetos](#projOO)
3. [Inspeção](#inspec)
4. [Referências](#ref)

# <a name="engReq">Engenharia de Requisitos</a>
As estações de trem frequentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta  para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.

## 1.1	Catálogo dos Atores
<table>
<tr><th>Ator</th><th>Descrição</th></tr>
<tr><td>Cliente</td><td>Usuário da máquina de vender bilhetes.</td></tr>
</table>

## 1.2	Diagrama dos Casos de Uso
<p align="center">[[https://github.com/PieraMarchesini/Source-Code-Inspection/blob/master/ImagensWiki/casoDeUso.png|alt=Caso de Uso]]</p>

## 1.3	Especificação dos Casos de Uso

### 1.3.1 CSU01 – Inserir dinheiro
<table>
<tr><th>Identificador</th><td>CSU01</td></tr>
<tr><th>Nome</th><td>Inserir dinheiro</td></tr>
<tr><th>Atores</th><td>Cliente</td></tr>
<tr><th>Sumário</th><td>Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.</td></tr>
<tr><th>Complexidade</th><td>Médio</td></tr>
<tr><th>Regras de Negócio</th><td>N/D</td></tr>
<tr><th>Pré-condições</th><td>N/D</td></tr>
<tr><th>Pós-condição</th><td>O valor inserido é adicionado ao saldo total disponível.</td></tr>
<tr><th>Pontos de Inclusão</th><td>N/D</td></tr>
<tr><th>Pontos de Extensão</th><td>N/D</td></tr>
</table>

<table>
<tr><th colspan="2">Fluxo Principal</th></tr>
<tr><th>Ações do Ator</th><th>Ações do Sistema</th></tr>
<tr><td>1. O Cliente insere uma nota de papel-moeda.</td><td>2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.</td></tr>
<tr><td></td><td>3. O Sistema valida a nota de papel-moeda inserida.</td></tr>
<tr><td></td><td>4. O Sistema adiciona o valor ao saldo disponível.</td></tr>
<tr><td></td><td>5. O Sistema informa que a nota de papel-moeda foi aceita.</td></tr>
<tr><td></td><td>6. O sistema informa o saldo atual. Caso de Uso é encerrado.</td></tr>
</table>

<table>
<tr><th colspan="2">Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.</th></tr>
<tr><th>Ações do Ator</th><th>Ações do Sistema</th></tr>
<tr><td></td><td>1. O Sistema devolve a nota de papel-moeda.</td></tr>
<tr><td></td><td>2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida.</td></tr>
<tr><td>3. O Cliente retira a nota de papel-moeda.</td><td></td></tr>
<tr><td></td><td>4. Volta ao passo 6 do Fluxo Principal.</td></tr>
</table>

### 1.3.2 CSU02 – Solicitar bilhete
<table>
<tr><th>Identificador</th><td>CSU02</td></tr>
<tr><th>Nome</th><td>Solicitar bilhete</td></tr>
<tr><th>Atores</th><td>Cliente</td></tr>
<tr><th>Sumário</th><td>Um único bilhete de transporte é impresso.</td></tr>
<tr><th>Complexidade</th><td>Fácil</td></tr>
<tr><th>Regras de Negócio</th><td>N/D</td></tr>
<tr><th>Pré-condições</th><td>N/D</td></tr>
<tr><th>Pós-condição</th><td>Um bilhete é impresso e seu valor é debitado do saldo disponível.</td></tr>
<tr><th>Pontos de Inclusão</th><td>N/D</td></tr>
<tr><th>Pontos de Extensão</th><td>N/D</td></tr>
</table>

<table>
<tr><th colspan="2">Fluxo Principal</th></tr>
<tr><th>Ações do Ator</th><th>Ações do Sistema</th></tr>
<tr><td>1. O Cliente solicita impressão do bilhete de transporte.</td><td></td></tr>
<tr><td></td><td>2. O Sistema verifica o saldo e emite o bilhete.</td></tr>
<tr><td></td><td>3. O sistema informa o saldo atual. Caso de Uso é encerrado.</td></tr>
</table>

<table>
<tr><th colspan="2">Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.</th></tr>
<tr><th>Ações do Ator</th><th>Ações do Sistema</th></tr>
<tr><td></td><td>1. O Sistema informa que o saldo é insuficiente.</td></tr>
<tr><td></td><td>2. Volta ao passo 3 do Fluxo Principal.</td></tr>
</table>

### 1.3.3 CSU03 – Solicitar troco
<table>
<tr><th>Identificador</th><td>CSU03</td></tr>
<tr><th>Nome</th><td>Solicitar troco</td></tr>
<tr><th>Atores</th><td>Cliente</td></tr>
<tr><th>Sumário</th><td>O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda, caso não tenha o troco em papel moeda, não há como o troco ser devolvido.</td></tr>
<tr><th>Complexidade</th><td>Fácil</td></tr>
<tr><th>Regras de Negócio</th><td>N/D</td></tr>
<tr><th>Pré-condições</th><td>N/D</td></tr>
<tr><th>Pós-condição</th><td>O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado.</td></tr>
<tr><th>Pontos de Inclusão</th><td>N/D</td></tr>
<tr><th>Pontos de Extensão</th><td>N/D</td></tr>
</table>

<table>
<tr><th colspan="2">Fluxo Principal</th></tr>
<tr><th>Ações do Ator</th><th>Ações do Sistema</th></tr>
<tr><td></td><td>1. Caso tenha saldo após o Cliente comprar o bilhete, o Sistema avisa que há troco disponível para ser solicitado</td></tr>
<tr><td>2. O Cliente solicita devolução do saldo restante como troco.</td><td></td></tr>
<tr><td></td><td>3. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda, caso não possa ser devolvido em papel-moeda, esta quantia não poderá ser devolvida.</td></tr>
<tr><td></td><td>4. O Sistema zera o valor do saldo.</td></tr>
<tr><td></td><td>5. O sistema informa o saldo atual. Caso de Uso é encerrado.</td></tr>
</table>

## 1.4 Protótipos

### 1.4.1 Tela principal
<p align="center">[[https://github.com/PieraMarchesini/Source-Code-Inspection/blob/master/ImagensWiki/telaPrincipal.png|alt=Tela Principal]]</p>

# <a name="projOO">Projeto Orientado a Objetos</a>

## 2.1	Diagrama de Classes Principal
<p align="center">[[https://github.com/PieraMarchesini/Source-Code-Inspection/blob/master/ImagensWiki/diagramaDeClasses.png|alt=Diagrama de Classes]]</p>

## 2.2	Diagrama de Classes de interação
<p align="center">[[https://github.com/PieraMarchesini/Source-Code-Inspection/blob/master/ImagensWiki/diagramaInteracao.png|alt=Diagrama de Classes de Interação]]</p>

## 2.3	Diagrama de Sequência – Inserir dinheiro
<p align="center">[[https://github.com/PieraMarchesini/Source-Code-Inspection/blob/master/ImagensWiki/diagramaDeSequenciaInserirDinheiro.png|alt=Diagrama de Sequência Inserir Dinheiro]]</p>

## 2.4	Diagrama de Sequência – Solicitar bilhete
<p align="center">[[https://github.com/PieraMarchesini/Source-Code-Inspection/blob/master/ImagensWiki/diagramaDeSequenciaSolicitarBilhete.png|alt=Diagrama de Sequência Solicitar Bilhete]]</p>

## 2.5	Diagrama de Sequência – Solicitar troco
<p align="center">[[https://github.com/PieraMarchesini/Source-Code-Inspection/blob/master/ImagensWiki/diagramaDeSequenciaSolicitarTroco.png|alt=Diagrama de Sequência Solicitar Troco]]</p>

É importante salientar que estes diagramas representam apenas o fluxo principal dos casos de uso.

# <a name="inspec">Inspeção</a>
Crie um relatório com o resultado da inspeção deste documento. Liste os defeitos e apresente onde foram encontrados. Classifique os defeitos por categoria (veja tabela abaixo) e quanto à severidade (baixa/média/alta).

<table>
<caption>Tabela 1. Defeitos de requisitos [Shull 1998].</caption>
<tr><th>Tipos de Defeito</th><th>Descrição</th></tr>
<tr><td>Omissão</td><td>Deve-se à omissão ou negligência de alguma informação necessária ao desenvolvimento do software.</td></tr>
<tr><td>Ambiguidade</td><td>Ocorre quando uma determinada informação não é bem definida, permitindo assim uma interpretação subjetiva, que pode levar a múltiplas interpretações.</td></tr>
<tr><td>Fato incorreto</td><td>Informações dos artefatos do sistema que são contraditórias com o conhecimento que se tem do domínio da aplicação.</td></tr>
<tr><td>Inconsistência</td><td>Ocorre quando duas ou mais informações são contraditórias entre si.</td></tr>
<tr><td>Informação estranha</td><td>Informação desnecessária incluída nos requisitos do software que esta sendo desenvolvido.</td></tr>
</table>

<table>
<caption>Tabela 2. Defeitos de código [Jones 2009].</caption>
<tr><th>Tipos de Defeito</th><th>Descrição</th></tr>
<tr><td>Comissão</td><td>Ocorre quando existe algum segmento de código que foi implementado incorretamente, i.e., cuja implementação é diferente do que foi especificado.</td></tr>
<tr><td>Inicialização</td><td>Ocorre quando se tenta acessar uma variável que não foi inicializada.</td></tr>
<tr><td>Desempenho</td><td>Algumas rotinas executam comandos ou laços (loops) desnecessários.</td></tr>
<tr><td>Controle</td><td>Ocorre quando um comando de desvio condicional é usado de forma incorreta.</td></tr>
<tr><td>Excesso</td><td>Existem trechos de código irrelevantes e desnecessários.</td></tr>
<tr><td>Dados</td><td>Ocorre quando uma estrutura de dados é manipulada de forma incorreta (por exemplo, quando se tenta acessar um índice inexistente de um vetor/matriz).</td></tr>
</table>

# <a name="ref">Referências</a>
Pötter, H.; Schots, M. , 2011. InspectorX: Um Jogo para o Aprendizado em Inspeção de Software. Anais do FEES11 - Fórum de Educação em Engenharia de Software, São Paulo-SP, Brasil.
Jones, C., 2009. Software Engineering Best Practices, McGraw-Hill Inc., New York, USA.
Shull, F., 1998. Developing Techniques for Using Software Documents: A Series of Empirical Studies, Ph.D. Thesis, University of Maryland, College Park.