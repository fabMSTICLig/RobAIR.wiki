
# Création des pièces

## Découpe laser

| Objets                   | Quantité | Type          | Fichier  |
|--------------------------|----------|---------------|----------|
| base                     | 2        | medium  5 mm  | [base.svg](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/base.svg)| 
| étage boitier électro    | 4        | medium  5 mm  | [base.svg](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/base.svg)| 
| fixation cou-servo       | 1        | medium  5 mm  | [cou.svg](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/cou.svg)| 
| base cou-tête            | 1        | medium  5 mm  | [cou.svg](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/cou.svg)| 
| arceau tête              | 2        | medium  5 mm  | [cou.svg](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/cou.svg)| 
| porteur tablette fond    | 1        | plexi 5 mm    | [holder tablette 2](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/holder%20tablette2.svg)|
| porteur tablette milieu  | 1        | plexi 5 mm    | [holder tablette 2](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/holder%20tablette2.svg)|
| porteur tablette bras    | 2        | plexi 5 mm    | [holder tablette 2](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/holder%20tablette2.svg)|

## Impression 3D

| Objets                   | Quantité | Fichier  |
|--------------------------|----------|----------|
| porteur tablette bras    | 2        | [holderarm.stl](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/holderarm.stl)|
| porteur tablette base | 1        | [base_tablette_hoder.stl](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/base_tablette_hoder.stl)| 
| goupille tête servo | 1        | [servomount.stl](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/servomount.stl)| 
| goupille tête | 1        | [goupilletete.stl](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/goupilletete.stl)| 

### Porte tablette base

## PCB

### Impression carte connecteurs buste.

### Soudage carte connecteurs buste.

### Soudage shield proto arduino.

[[images/assprotoardui1.JPG]]

1. Soudez l'ensemble des connecteurs permettant la connexion à la carte arduino mega, sauf les pins A16 à A55.

[[images/assprotoardui2.JPG]]

2. Soudez les connecteurs femelles : Digital 0 à 7 et 14 à 21, GND (haut gauche et bas droite), 5V+GND (bas gauche)
3. Placez les 5 résistances

[[images/assprotoardui3.JPG]]

4. Repliez les pattes des résistances afin de les connecter d'une part au GND, de l'autre à la première rangée de connecteurs femelles.

[[images/assprotoardui4.JPG]]

5. Connectez la première rangée de connecteurs femelles au pins AN0-AN3 (fils jaunes)
6. Connectez la seconde rangée de connecteurs femelles au 5V (fil rouge)
7. Connectez la résistance isolée d'une part à la pin D2 et de l'autre au GND

## Thermoformage

# Assemblage

## Étape 1 : Préparation des pots

[[images/potsensemble.JPG]]

Prenez les 2 pots et les pièces en bois.

[[images/buste1.JPG]]

Placez la pièce du cou sur le pot du buste et percez les 4 trous avec un foret de 4 mm

[[images/buste2.JPG]]

Placez les 4 vis dans pièces sans les visser, puis à l'aide de la dremel détourer le trou du servo et celui du passe câble.

[[images/buste3.JPG]]

Résultat après détourage.

[[images/buste4.JPG]]

Utilisez une équerre et un fil de plombs afin de faire une marque en bas du pot alignée sur l'emplacement du servo.

[[images/buste5.JPG]]

Placez le guide en alignant la marque à une extrémité d'une encoche.

[[images/buste6.JPG]]

Détourez ensuite les 4 encoches.

[[images/potbas1.JPG]]

Placez le guide de sur le pot du bas.

[[images/potbas2.JPG]]

Percez les 4 trous avec un foret 3.5mm.

[[images/potbas3.JPG]]

Visez 4 boulons M4 à tête plate, en les laissant dépasser d'un centimètre environ.

[[images/potbas4.JPG]]

Faite deux marques alignées aux vis du haut.

[[images/potbas5.JPG]]

Placez une des plaques de la base aligné aux marques

[[images/potbas6.JPG]]

Percez les 4 trous des vis de fixation avec un foret 5mm.

[[images/potbas7.JPG]]

Repassez la perceuse en inclinant la perceuse vers l'intérieur.

[[images/potbas8.JPG]]

Détourez au niveau des marques afin de laisser la place pour les visses des roues de support.

[[images/potbas9.JPG]]

Installez les boulons de fixation.

## Étape 2 : Assemblage base moteurs

## Étape 3 : Assemblage boîtier électronique

| Matériel               | Quantité | Type                        |
|------------------------|----------|-----------------------------|
| tige filetée M3 150 mm | 4        |                             | 


| Côté 1    | Tension | Couleur    | Longueur | Section |Côté 2   |
|-----------|---------|------------|----------|---------|---------|
| MD49      | 24      | Rouge      | 80       | 1.5     | Relais  |
| Alim      | 24      | Rouge      | 130      | 1.5     | Relais  |
| MD49      | 24      | Noir       | 110      | 1.5     | Alim    |
| Alim      | 5       | Rouge+Noir | 200      | 0.2     | Relais  |
| Alim      | 5       | Noir       | 200      | 0.2     | Arduino |
| Relais    | 5 ttl   | Jaune      | 150      | 0.2     | Arduino |


## Étape 4 : Assemblage tête

| Matériel              | Quantité | Type                        |
|-----------------------|----------|-----------------------------|
| tige filté m4 250 mm  | 4        |                             | 
| écrou M4              | 8        |   |
| écrou M4 indésserable | 4        |   |
| clips 4mm             | 12       |   |

Dimensions plexi matrice led : 235x50mm marge 10mm => 255x70mm


[[images/tete1.JPG]]
[[images/tete2.JPG]]
[[images/tete3.JPG]]
[[images/tete4.JPG]]
[[images/tete5.JPG]]
[[images/tete6.JPG]]
[[images/tete7.JPG]]
[[images/tete8.JPG]]
[[images/tete9.JPG]]
[[images/tete10.JPG]]

## Étape 6 : Assemblage porte tablette

## Étape 7 : Installation capteurs

## Étape 8 : Câblages

| Côté 1    | Connecteur | Tension | Couleur    | Longueur | Section | Connecteur    |Côté 2       |
|-----------|------------|---------|------------|----------|---------|---------------|-------------|
| Arduino   | 2.56 mâle  | 24      | Nappe      | 1400     | 8* 0.2  | 2.56 femelle  | Carte haute |
| Alim      | 5.08 mâle  | 5       | Rouge+Noir | 1400     | 1.5     | 5.08 mâle     | Carte haute |
| Alim      | 5.08 mâle  | 24      | Rouge+Noir | 340      | 1.5     | cosses femelles | Batterie    |
| Alim      | 5.08 mâle  | 24      | Rouge      | 360      | 1.5     | cosse ronde R | Chargeur +  |
| Alim      | 5.08 mâle  | 24      | Noir       | 210      | 1.5     | cosse ronde B | Chargeur -  |
| Batterie  | cosse femelle | 24   | Rouge      | 210      | 1.5     | cosse femelle | Batterie    |
| Alim SW   | 5.08 mâle  | 24      | Rouge*2    | 180      | 1.5     | cosse femelle | Switch      |


