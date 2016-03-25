### Descrição
Essa ferramenta impede que os jogadores corram acima do normal ou se teleportem pelo mundo do servidor.

### Regulagem
* A ferramenta funciona basicamente verificando a velocidade média real de um jogador e conferindo-a com a velocidade média máxima que um jogador consegue se deslocar e para isso é necessário definir a velocidade média máxima de um jogador.
* Para impedir o jogador de se teleportar pelo mundo do servidor, sempre que um jogador muda de lugar no mapa (mesmo que por teleporte legítimo) ele pode acabar verificando se o lugar de onde ele saiu e o lugar para onde ele foi possuem um bloco emissor e um bloco receptor respectivamente. Em outras palavras se um jogador pode se teleportar para um lugar, aquele lugar deve ter um bloco especial que autorize o teleporte. O mesmo para o lugar de onde o jogador foi teleportado. Os blocos de _tp livre_ funcionam como emissores e receptores.

### Advertências
* Uma das deficiências desse método é que ele impede o jogador de se deslocar rápido mesmo com carrinhos ou qualquer coisa que permita isso de forma legitima, então nesses casos essa ferramenta deve ser desativada.
* É importante verificar se o tempo de verificação não esta muito baixo pois quanto menor esse tempo, mais processamento é despendido do servidor.