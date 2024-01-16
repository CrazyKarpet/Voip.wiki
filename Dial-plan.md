![image](https://github.com/CrazyKarpet/Voip/assets/70370923/e0f210e8-6904-4136-a291-cf3ae7ef9309)


Comme nous l’avons vu, nous pouvons spécifier un numéro bien précis.

```
exten => 199,1,Answer()
```
 

Ou bien, nous pouvons spécifier un pattern.

Le but ici est de prendre en compte plusieurs numéros.

 

Tout d’abord, un pattern doit commencer par un « _ ».





Ensuite, nous pouvons utiliser les caractères suivants :

    « X » : correspond aux chiffres de 0 à 9
    « Z » : correspond aux nombres de 1 à 9
    « N » : correspond aux nombres de 2 à 9
    « . » : correspond à un ou plusieurs chiffres
    « ! » : correspond à zéro ou plusieurs chiffres

 

Nous pouvons aussi utiliser les crochets.

[1-5] correspond aux nombre de 1 à 5.

[123] correspond aux nombres 1, 2 ou 3.

 

Voici à présent quelques exemples :
```
exten => _[123].[7-9],1,Answer()
```

Cette extension englobe tous les numéros commençant par 1, 2 ou 3, et qui finissent par 7, 8 ou 9.

 
```
exten => _0XXXXXXXXX,1, Answer()
```

Cette extension correspond à tous les numéros à 10 chiffres, qui commencent par 0.

 
```
exten => _1[0-8]X,1,Answer()
```

Cette extension englobe tous les numéros de 100 à 189. Ainsi nous pouvons garder les 10 derniers numéros comme numéros spéciaux (Voicemail, Conférence, etc…).




![image](https://github.com/CrazyKarpet/Voip/assets/47849716/92f15a27-14f3-4b38-8517-6d8863e4ad37)