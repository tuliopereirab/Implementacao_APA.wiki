# Lista de Comandos:

## Ajuda:

`./Viajante -h`

`./Viajante --help`
 
## Gerador:

`./Viajante -g <número_de_vértices> <nome_arquivo_destino>`

`./Viajante --gerar <número_de_vértices> <nome_arquivo_destino>`

## Solucionar problema:

`./Viajante -s <opção_de_solução> <nome_arquivo_gerado>`

`./Viajante --soluciona <opção_de_solução> <nome_arquivo_gerado>`

---------------------------------------------------
### Número de vértices:
Valor inteiro que indica o número de vértices que serão gerados. Pensando em uma matriz, este valor indica o valor de `i` e `j`. Pensando em um mapa que o _Caixeiro Viajante_ terá que passar, indica o número de cidades.

Os valores atribuídos para a `matriz[i][j]` indicam a distância entre a cidade `i` e a cidade `j`. Sempre que `i = j`, o valor `matriz[i][j] = 0`.
Como, supõe-se que só exista uma estrada entre duas cidades, definiu-se a igualdade `matriz[i][j] = matriz[j][i]`. 

---------------------------------------------------
### Nome do arquivo destino:
É uma _string_, sem espaços ou caracteres especiais, que será o nome do arquivo que receberá os valores da matriz. 

---------------------------------------------------
### Opção de solução:
A opção de solução indica qual algoritmo será utilizado para encontrar o melhor caminho (menor distância) que permita ao _Caixeiro Viajante_ passar por todas as cidades pelo menos uma vez. Ele também não pode passar em uma cidade mais de uma vez. 
Os algoritmos disponíveis são:

* Força Bruta: utiliza-se `-b` para solucionar com ele.
* Algoritmo Guloso: utiliza-se `-g` para solucionar com ele.
* Algoritmo Dinâmico: utiliza-se `-d` para solucionar com ele.

---------------------------------------------------
### Nome do arquivo gerado:
Deve ser a mesma _string_ digitada no final da chamada do gerador. 
Como o padrão de leitura segue um formato específico, é recomendável que o arquivo utilizado tenha sido gerado pelo gerador próprio do programa. Caso contrário, ele deverá ter exatamente o mesmo formado de uma matriz com:

* Cada valor de uma linha separado por **um** espaço e
* Cada linha separada por uma quebra de linha ("`\n`").