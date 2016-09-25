
# 1	Engenharia de Requisitos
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
