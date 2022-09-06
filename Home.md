# Projeto 01

## Grupo:

* Caio Sampaio Oliveira, TIA 32195621;
* Guilherme Picoli Rodrigues, TIA 32147317;
* Leonardo Henrique de Oliveira Matos, TIA 32139561.

## Descrição:

Uma das possíveis abordagens para solução do problema da concorrência é a utilização de semáforos. Na solução teórica para o problema da exclusão mútua utilizando semáforos, um processo precisa avisar o outro que a operação de up ou down foi realizada e qual o valor do semáforo no momento. A “troca” de informações é realizada através da comunicação inter processos (IPC). Para introduzir o conceito analisamos um dos problemas mais famosos na área de Sistemas Operacionais: o jantar dos filósofos.

Cada filósofo possui um prato cheio de spaghetti à sua frente. Além disso, um garfo é posicionado entre cada par adjacente de filósofos (portanto, cada filósofo tem exatamente um garfo à sua esquerda e exatamente um garfo à sua direita).

![filosofos](https://user-images.githubusercontent.com/39320152/188671377-e9c9cdf2-123e-4fc7-8760-f68d99210b23.jpg)

Cada filósofo pode estar ou pensando ou comendo. Para comer são necessários dois garfos: direito e esquerdo. Se ele pega um dos garfos e o outro não está disponível, devolve-o à mesa e continua pensando até que consiga pegar os dois garfos de uma só vez. Quando conseguir pegar os dois garfos o filósofo come e logo depois devolve ambos os garfos à mesa.

Levando em consideração o problema computacional proposto, responda á seguinte questão:

    1. Implemente uma possível solução para o problema do jantar dos filósofos;

    2. Explique, em cada trecho do seu programa, como é resolvido o problema da comunicação inter processos (IPC).
