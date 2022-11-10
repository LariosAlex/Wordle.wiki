Welcome to the WordleAPU wiki!

Pagina Principal

![index](https://user-images.githubusercontent.com/96046002/201097956-a3d2a905-386d-496d-98ba-cf88dd3b47cc.jpg)

[index.txt](https://github.com/LariosAlex/WordleAPU/files/9980856/index.txt)

Pagina Joc

![joc](https://user-images.githubusercontent.com/96046002/201098096-8dcb8c43-2dbe-486a-b852-4ec5c0e0e842.jpg)

[paguina_joc.txt](https://github.com/LariosAlex/WordleAPU/files/9980859/paguina_joc.txt)

Pagina Win

![win](https://user-images.githubusercontent.com/96046002/201098162-570f9be1-c8f9-4f7d-94ee-81394d395fc6.jpg)

[win.txt](https://github.com/LariosAlex/WordleAPU/files/9980862/win.txt)

Pagina Lose

![lose](https://user-images.githubusercontent.com/96046002/201098201-f005d2f7-607c-4859-bd08-d8f7654943a0.jpg)

[lose.txt](https://github.com/LariosAlex/WordleAPU/files/9980864/lose.txt)

Pagina Ranking

![rank](https://user-images.githubusercontent.com/96046002/201098290-ca6b9788-50f1-4353-81e0-20798156b2b2.jpg)

[rank.txt](https://github.com/LariosAlex/WordleAPU/files/9980866/rank.txt)

Boto Reset

![reset](https://user-images.githubusercontent.com/96046002/201098392-2e135cd9-4ed4-425d-a2ab-0919e417b568.jpg)

[reset.txt](https://github.com/LariosAlex/WordleAPU/files/9980871/reset.txt)

Paleta de colors:

![paleta](https://user-images.githubusercontent.com/96046002/197999621-af0b2b9e-68a5-4b24-8c7b-1fa75c327631.png)

https://coolors.co/3f3f37-d6d6b1-494331-878472-de541e

Look & Feel:

![image](https://user-images.githubusercontent.com/73888203/195878590-caddcb9b-bacb-45b9-978e-a06dc4632b1e.png)


Diagrama de Flux

![Diagrama de Flujo Worddle](https://user-images.githubusercontent.com/95907360/195871570-81cbf04b-1e81-4ec1-b830-12b198ca3677.jpg)

[urlDiagramaDeFlujoWordle.txt](https://github.com/LariosAlex/WordleAPU/files/9787278/urlDiagramaDeFlujoWordle.txt)

Format paguines

![flux](https://user-images.githubusercontent.com/96046002/201098487-a39ebda2-919c-4ecb-a1e0-69bed41ecb47.jpg)

[flux.txt](https://github.com/LariosAlex/WordleAPU/files/9980876/flux.txt)

Sistema de punts:

El sistema de punt funciona de tal forma que bonifica el fet d'encertar més lletres als primers intents que al final, a més quant fas menys temps. Si perds la partida, rebras 0 punts.
Així funcionària:

    puntuació + 

    Fila 1 => Numero_Lletres_Encertades * 1 * 100

    Fila 2 => Numero_Lletres_Encertades * 0,8 * 100

    Fila 3 => Numero_Lletres_Encertades* 0,6 * 100

    Fila 4 => Numero_Lletres_Encertades* 0,4 * 100

    Fila 5 => Numero_Lletres_Encertades* 0,2 * 100

    Fila 6 => Numero_Lletres_Encertades* 0,1 * 100

A tot això se li sumaria la següent fórmula respecte al temps:

    puntuació + 

    500 - minuts * 60 + segons

Si al final d'això dona negativa, la puntuació per temps passarà a ser de 0.

