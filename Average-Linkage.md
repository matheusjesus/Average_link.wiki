# Sobre
Este é um classificador de clusters, desenvolvido com o método average link na linguagem C.

## Como usar
Primeiramente, não se esqueça de compilar com a flag -lm para utilizar a biblioteca math.

Ao iniciar o programa, ele pedirá kmin, kmax e o nome de um arquivo.

kmin e kmax são números inteiros, eles delimitam o número de clusters procurados.
Por exemplo, kmin = 3 e kmax = 6: O programa fará a fusão de clusters até que sobrem apenas 6 clusters, e salvará o resultado em um Resultado_nome_arquivo_6.clu. O programa fará o mesmo quando o número de clusters for 5, 4 e 3. Quando o programa encontrar 3 clusters, ele pausará a execução.

O nome do arquivo necessitar ser inserido com a extensão (.txt, .in, etc)

Após, o programa oferecerá opção para salvar os elementos agrupados por cluster em arquivos extras. Note que a saída principal são arquivos com os nomes dos elementos e a qual cluster eles pertencem, na mesma ordem em que estavam no arquivo de entrada. Os arquivos desta opção exibem os elementos organizados por ordem de cluster.
Estes arquivos terão nome Cluster_numK_nomearquivoentrada.txt

## Arquivos entrada
Os arquivos entrada devem conter a seguinte estrutura:

Primeira linha: "**RÓTULOS**\t**NOME_COORDENADA_1**\t...\t**NOME_COORDENADA_N**\n"

Demais linhas: "**NOME_AMOSTRA**\t**NUMERO_COORDENADA_1**\t...\t**NUMERO_COORDENADA_N**\n"

Note que \t no arquivo corresponderá a um caractere de TAB.

Você pode visualizar exemplos de arquivos de entrada nos arquivos .txt do repositório.

## Arquivos saída
Ao final do programa, ele criará arquivos correspondente ao intervalo de K inseridos.

Nestes arquivos estarão os nomes das amostras (na mesma ordem em que estavam no arquivo entrada) e em seguida o ID do cluster ao qual ele foi classificado.

Note que o ID dos clusters começa do número 0.

## Liberdade de uso
Este código foi feito por mim para a disciplina de Inteligência Artificial do curso de Ciência da Computação da UFSCar Sorocaba.

O uso deste código é livre, em especial com referência ao criador :)