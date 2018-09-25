
***
# Artigo
O trabalho intitulado "Jellyfish: networking data centers, randomly" [1], apresenta um novo tipo de topologia para datacenters, denominado "Jellyfish". Publicado em 2011, a proposta tem como intenção resolver o problema da expansão incremental da rede, ou seja, da adição de novos servidores e aumento da capacidade do data center de modo incremental.

Os experimentos, que visam comprovar a eficiência do Jellyfish, ocorrem por muitas vezes em comparação a Topologia Fat-tree. Esta topologia apresenta um formato de "árvore", no qual os "galhos" representam os links físicos entre os dispositivos. Ao contrário de uma árvore regular, a Fat-tree apresenta maior número de links próximo ao topo, comparado aos encontrados abaixo na hierarquia. 

Ao propor o Jellyfish, os autores tentam resolver o problema da expansão incremental da rede, isto é, da adição de novos servidores e capacidade de rede. As arquiteturas referenciadas no trabalho, incluso o Fat-tree, não suportam tal problema. A adição de servidores nestas topologias exigem a substituição de um grande número de dispositivos de rede e novas ligações, ou seja, mudança da estrutura de cabeamento a um grande custo.

## Jellyfish
Possui como abordagem a construção de um grafo aleatório na camada de switch Top of Rack (ToR) no qual cada switch possui um conjunto de portas utilizadas para interligação de switches e conexão aos servidores. A flexibilidade desta topologia vem como resultado da introdução da aleatoriedade, ou seja, não há exigência de que uma estrutura deva ser mantida. Adicionalmente, espera-se que apresente maior largura de banda. Isto ocorre pois em um grafo aleatório, o comprimento médio do caminho entre os servidores é menor do que em uma topologia Fat-tree. Além disso, o menor caminho entre os dispositivos mais distantes (diâmetro) é o mesmo ou menor do que as topologias testadas no artigo. Distâncias menores elevam a taxa de transferência.

Para obter as propriedades de desempenho desejadas, o Jellyfish utiliza um procedimento que produz grafos aleatórios "suficientemente uniformes". Para isto, adota-se o seguinte procedimento:
 - Um par aleatório de switches com portas livres é escolhido e são conectados por meio de um link, isto é repetido até que não restem links a serem adicionados;
 - A expansão incremental, por meio da adição de um novo switch com duas ou mais portas livres (p1,p2), pode ser feita por meio da remoção de um link aleatório entre switches (x,y), e adição dos links (p1,x) e (p2,y).

# Reprodução
No capítulo 5 do artigo, o Jellyfish é avaliado em termos de roteamento e controle de congestionamento. A seguir são discutidas as etapas para reprodução de uma pequena parte do artigo, mais especificamente a Figura 9 e Tabela 1.

## Reprodução da Figura 9
O Jellyfish é modelado por meio da construção de um grafo regular (cada vértice possui o mesmo número de adjacências). Após a criação do grafo, são utilizados dois protocolos que fornecem decisões sobre o roteamento:
 - Equal-cost multi-path routing (ECMP): O processo de encaminhamento para um único destino pode ocorrer sobre múltiplos "melhores caminhos", porém, depende da existência destes múltiplos "melhores caminhos". Seu algoritmo seleciona para cada par de vértices (switches) o melhor (ou melhores, se houver caminhos de mesmo "melhor custo") entre eles.
 - K-shortest paths (KSP): Para cada par de vértices (switches) são selecionado k caminhos (de menor custo) entre eles.

Para exemplificar seu uso, veja o exemplo a seguir. Tem-se aqui uma simulação aleatória da topologia Jellyfish com apenas 5 switches representados pelos números de 0 à 4. Entre parênteses estão os pares de switches, a seguir os caminhos entre eles.

Caminhos utilizando ECMP:
* ('0', '3'): ['0', u'4', '3']
* ('2', '3'): ['2', u'1', '3']
* ('0', '2'): ['0', '2']
* ('1', '3'): ['1', '3']
* ('0', '4'): ['0', '4']
* ('1', '4'): ['1', u'3', '4']
* ('3', '4'): ['3', '4']
* ('0', '1'): ['0', u'2', '1']
* ('1', '2'): ['1', '2']
* ('2', '4'): ['2', u'0', '4']

Caminhos utilizando KSP = 2:
* ('0', '3'): ['0', u'4', '3'], ['0', u'2', u'1', u'3']
* ('2', '3'): ['2', u'1', '3'], ['2', u'0', u'4', u'3']
* ('0', '2'): ['0', u'2'], ['0', u'4', u'3', u'1', u'2']
* ('1', '3'): ['1', u'3'], ['1', u'2', u'0', u'4', u'3']
* ('0', '4'): ['0', u'4'], ['0', u'2', u'1', u'3', u'4']
* ('1', '4'): ['1', u'3', '4'], ['1', u'2', u'0', u'4']
* ('3', '4'): ['3', u'4'], ['3', u'1', u'2', u'0', u'4']
* ('0', '1'): ['0', u'2', '1'], ['0', u'4', u'3', u'1']]
* ('1', '2'): ['1', u'2'], ['1', u'3', u'4', u'0', u'2']
* ('2', '4'): ['2', u'0', '4'], ['2', u'1', u'3', u'4']

Note que para o ECMP apenas um único "melhor caminho" foi selecionado para cada par de switches. Isto implica na inexistência de outros "melhores caminhos", isto é, de caminhos de mesmo custo considerados "melhores". Em uma topologia com um maior número de switches, mais de um "melhor caminho" deverá aparecer em múltiplos pares de switch utilizando o ECMP, entretanto, a diversidade de caminhos ainda será inferior do que se ao utilizar o KSP. Isto é o que a Figura 9 do artigo indica. Esta figura é reproduzida abaixo. Para tal reprodução, são considerados 230 switches com no máximo 10 links com outros switches.

![Diversidade de caminhos](https://github.com/fabioengel/TP1/blob/master/Figura%209_plot.png)

O ECMP não produz diversidade de caminhos suficiente para o Jellyfish, pois, para utilizar toda capacidade da topologia é necessário o uso também de caminhos mais longos. O resultado obtido corresponde ao apresentado em [1].

### Implementação
Para a reprodução foi utilizado o pacote para python NetworkX (https://networkx.github.io/). Como apresentado pelos autores do pacote, NetworkX pode ser utilizado para criação, manipulação e estudo de estruturas e funções complexas de rede. As rotas utilizadas pelos protocolos ECMP e KSP são calculadas a partir deste pacote, por meio das funções all_shortest_paths e shortest_simple_paths, respectivamente.
Após a contagem dos links, utilizou-se o framework matplotlib.pyplot para o plot do gráfico.

Para execução utilize:
* sudo python fig9.py

## Reprodução da Tabela 1
A utilização de roteamento por multicaminhos possui entre os benefícios, o aumento da largura de banda utilizada. Ou seja, utiliza de maneira mais eficiente os recursos físicos, especificamente a largura de banda da rede. Considerando as duas topologias apresentadas até então, [1] compara na Tabela 1 do artigo a taxa de transferência média como porcentagem da taxa de transmissão das interfaces de rede dos servidores, sob diferentes esquemas de balanceamento de carga.

A tabela abaixo mostra os resultados obtidos a partir da simulação realizada. Diferente da TAB 1 de [1], a simulação não considerou o MPTCP (Multipath TCP) devido as dificuldades de seu uso. Os resultados divergiram aos apresentados em [1]. Acredita-se que com a utilização de poucos dispositivos, limitando os tamanhos das topologias, fez com que o Jellyfish não se beneficiasse de sua principal vantagem sobre o Fat-tree, o qual é a obtenção do comprimento médio do caminho entre os servidores menor do que em uma topologia Fat-tree. Conforme é possível observar na Tabela 1, a topologia Fat-tree apresenta desempenho equiparável sobre o uso da largura de banda quando considera-se apenas um único fluxo e Jellyfish utilizando ECMP. Ao utilizar 8 fluxos, ambas topologias conseguem atingir, ou estar muito próximo, a sua totalidade.

![Reprodução parcial da Tabela 1](https://github.com/fabioengel/TP1/blob/master/tab1fig.png)
TAB: Reprodução parcial da Tabela 1

### Parâmetros utilizados
Testes utilizando um grande número de dispositivos falharam em sua utilização, principalmente ao utilizar a topologia Fat-tree. Foi preciso reduzir a quantidade de dispositivos. Para a topologia fat-tree adotou-se "pod" igual a 4, como mostra a topologia abaixo:
![Figura adaptada de: https://www.cs.cornell.edu/courses/cs5413/2014fa/lectures/08-fattree.pdf](https://github.com/fabioengel/TP1/blob/master/fatTopology.png)

O mesmo número de switches utilizados pela topologia Fat-tree (20) foram utilizados na simulação da Topologia Jellyfish. As figuras abaixo mostram exemplos retirados a partir dos dados obtido no mininet, utilizando o site http://demo.spear.narmox.com/app/?apiurl=demo#!/mininet, o qual reproduz a topologia.

![Reprodução Topologia Fat-tree](https://github.com/fabioengel/TP1/blob/master/Fat-tree.png)
FIG: Reprodução Topologia Fat-tree com pod = 4.

![Reprodução Topologia Jellyfish](https://github.com/fabioengel/TP1/blob/master/jellyfish.png)
FIG: Reprodução Topologia Jellyfish. Organização feita para demonstração, uma vez que a organização dos hosts é aleatória, respeitando o limite de links utilizados.

Cada "Edge Switch" (conecta os hosts) na topologia Fat-tree conecta dois hosts, totalizando 16 ao todo. Já a topologia Jellyfish conecta um host a cada switch utilizado e 3 outros switches.

Para as simulação de uso da largura de banda, utilizou-se um número aproximado de conexão aleatórias entre hosts que simularam em modo cliente e servidor. Para o Fat-tree foram 8 hosts ativos (44% do total de hosts) e para a topologia Jellyfish 10 hosts (50%).

A ferramenta escolhida para testar a largura de banda foi o iperf. Iperf é amplamente utilizado para testes do tipo. Os pares cliente-servidor são iniciados em sequência, com os cliente enviando pacotes por um período de 10 segundos. Ao final são contabilizados o montante enviado de acordo com a topologia e o algoritmo de controle de congestionamento. O resultado encontra-se na tabela exibida anteriormente.

### Passos para reprodução
Softwares/Linguagens utilizados:
* Python 2.7: Linguagem de programação de alto nível, interpretada, de script, imperativa, orientada a objetos, funcional, de tipagem dinâmica e forte.
* Mininet: Software para criação de redes virtuais, rodando sobre o kernel real.
* Pox: Software de plataforma de rede escrito em python. Teve início como um controlador OpenFlow, porém, hoje adiciona outras funcionalidades, podendo ser útil na construção de softwares de rede em geral.
* Ripl: Livraria utilizada para criação códigos de data center, como controladores de rede OpenFlow, simuladores ou topologias do Mininet.
* RiplPox: Controlador de data centers escrito sobre Ripl.

Livrarias:
* graphviz: software para visualização de grafos (opcional)
* networkx: Pacote para criação, manipulação e estudo de estruturas dinâmicas. Utilizado para criação de grafos.
* netaddress: Possibilita criar, manipular e operar endereços de rede IP.

As instruções para instalação do mininet podem ser obtidas em: http://mininet.org/download/. Python 2.7 pode ser obtido em https://www.python.org/download/releases/2.7.2/. Pox, Ripl e RiplPox estão disponíveis neste repositório. Para instalação das livrarias recomenda-se:
* sudo apt-get install python-dev graphviz libgraphviz-dev pkg-config
* sudo pip install pygraphviz networkx netaddress

Para utilizar os scripts, execute o script Install.sh com privilégios de administrador:
* sudo ./Install.sh

A seguir, inicie o script tab1.py também com privilégios de administrador:
* sudo python tab1.py

As instruções para o uso são apresentadas pelo script. São oferecidas as opções de simulação das Topologias Jellyfish e Fat-tree. Param ambas são instanciados scripts que utilizam a ferramenta iperf para geração de tráfego. Conforme dito anteriormente, instruções são fornecidas pelo script, bem como localização de resultados.

### Dificuldades Encontradas
Considerando a falta de experiência com SDNs (Software Defined Networking), foi utilizada uma parcela considerável de tempo no teste de controladores para utilização no trabalho. A sessão de perguntas frequentes do mininet indica que para a utilização de topologias que possuem loops, ou seja, o caso deste trabalho, somente os controladores ONOS e Opendaylight possuem garantia de funcionamento. O Opendaylight possui ótimas funcionalidades, como visualização da topologia, porém, não foram encontradas implementações para o controladores trabalharem com os protocolos ECMP e KSP. Também não foram encontrados para o controlador ONOS e Ryu, este último também testado. 

No github são encontrados muitos trabalhos que utilizam o controlador RiplPox. Entretanto, datam de um período em torno à 4 ou 5 anos. O Software não recebeu novas atualizações, e pode conter incompatibilidade que delimitam seu funcionamento. O exemplo base fornecido pelo mesmo não funciona. A construção deste trabalho deu-se a partir destes dois repositórios:
1. https://github.com/pranav93y/mininet-topology-simulation/tree/master/lib
1. https://github.com/lechengfan/cs244-assignment2 

No primeiro, têm-se a construção do grafo da topologia Jellyfish e construção da Figura 9. Do segundo repositório, foram utilizadas as livrarias para o uso de controlador utilizando o protocolo ECMP para a topologia Fat-tree, uma vez que, o controlador do RiplPox não funcionou nos testes. 

# Referência
[1] Ankit Singla, Chi-Yao Hong, Lucian Popa, and P. Brighten Godfrey. 2011. Jellyfish: networking data centers, randomly. In Proceedings of the 3rd USENIX conference on Hot topics in cloud computing (HotCloud'11). USENIX Association, Berkeley, CA, USA, 12-12. 
