#Création des pièces
##Découpe laser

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
##Impression 3D

| Objets                   | Quantité | Fichier  |
|--------------------------|----------|----------|
| porteur tablette bras    | 2        | [holderarm.stl](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/holderarm.stl)|
| porteur tablette base | 1        | [base_tablette_hoder.stl](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/base_tablette_hoder.stl)| 
| goupille tête servo | 1        | [servomount.stl](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/servomount.stl)| 
| goupille tête | 1        | [goupilletete.stl](https://github.com/FabmsticLig/RobAIR/blob/master/docs/meca/goupilletete.stl)| 
###Porte tablette base
##PCB
###Impression carte connecteurs buste.
###Soudage carte connecteurs buste.
###Soudage shield proto arduino.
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

##Thermoformage

#Assemblage
##Étape 1 : Préparation des pots
##Étape 2 : Assemblage base moteurs
##Étape 3 : Assemblage boîtier électronique

| Matériel              | Quantité | Type                        |
|-----------------------|----------|-----------------------------|
| tige filté m3 150 mm  | 4        |                             | 


| Câbles                   | Longueur | Type                        |
|--------------------------|----------|-----------------------------|
| MD49-Relai Rouge         | 80       | section 1.5 mm              | 
| Alim-Relai Rouge         | 130      | section 1.5 mm              | 
| MD49-Alim Rouge          | 110      | section 1.5 mm              | 
| MD49-Alim Noir           | 110      | section 1.5 mm              | 
| Alim-Relai 5V Rouge+Noir | 200      | section 0.2 mm              | 
| Alim-Arduino 5V Noir     | 200      | section 0.2 mm              | 


##Étape 4 : Assemblage tête

| Matériel              | Quantité | Type                        |
|-----------------------|----------|-----------------------------|
| tige filté m4 250 mm  | 4        |                             | 

##Étape 6 : Assemblage porte tablette
##Étape 7 : Installation capteurs
##Étape 8 : Câblages
| Câbles                | Longueur | Type                        |
|-----------------------|----------|-----------------------------|
| Data buste            | 1400     | gaine 8 câbles              | 
| Alimentation 5V Buste | 1400     | section 1.5 mm              | 
| Alim Batterie Rouge   | 340      | section 1.5 mm              | 
| Alim Batterie Noir    | 340      | section 1.5 mm              | 
| Charge Batterie Rouge | 360      | section 1.5 mm              | 
| Charge Batterie Noir  | 210      | section 1.5 mm              | 



