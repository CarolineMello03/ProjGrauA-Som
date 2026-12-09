# Projeto do grau A - Som

A opção de trabalho escolhida foi a opção A: **Movimentação / Transformação de Objetos:** Comportamento de agentes, trajetórias com easing, velocidades, disparos, escalas ou partículas sincronizadas com a batida.

---

## Quantas bandas foram usadas?
O espectro de som foi dividido em 8 bandas, porém apenas as 4 primeiras foram utilizadas - eram as com mais variação durante a música. Após dividir o espectro, as bandas foram suavizadas para deixar os movimentos mais fluidos.

## Onde as bandas foram utilizadas?
As duas primeiras bandas ditam a posição do inimigo (é calculado um incremento baseado na banda e adicionado à posição do inimigo), a primeira banda altera a posição no eixo x e a segunda no eixo y. As terceira e quarta bandas são utilizadas para escala do inimigo, a terceira altera escala no eixo x e a quarta no eixo y. As variações nessas bandas são mais fáceis de reconhecer e prever mudanças no comportamento do inimigo.

Além disso, as cores das bordas e do inimigo são alteradas com base nas 3 primeiras bandas. Elas ditam os canais RGB das bordas e a cor negativa das bordas é aplicada no inimigo.

## Como controlar o jogador?
O jogador é controlado pelas setas do teclado. Ele tem uma aceleração que incrementa ao apertar uma seta e decrementa ao soltar, deixando os controles mais fluidos e, ao mesmo tempo, mais difíceis.

## O que acontece ao colidir com o inimigo?
Ao colidir com o inimigo, a cena é reiniciada e o inimigo é spawnado em uma posição aleatória da cena.
