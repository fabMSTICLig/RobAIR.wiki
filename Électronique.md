#Pinout Arduino

|Pin | Connexion      |
|----|----------------|
|5   | Relais md49    |
|3   | Yeux           |
|4   | Servo tête     |
|2   | ARU            |
|A0  | Bumper Avant   |
|A1  | Bumper Arrière |
|A2  | Toucher droit  |
|A3  | Toucher gauche |
|18  | Tx MD49        |
|19  | Rx MD49        |

#Alimentation

|Fonction     | Tension | Intensité |
|-------------|---------|-----------|
| Arduino     | 5       | 0.5+0.5   |
| Camera USB  | 5       | 0.2       |
| Servo       | 5       | 1.5       |
| Matrice LED | 5       | 3         |
| Wifi        | 5       | 1         |
| Audio       | 5       | 1         |
| Tablette    | 19      | 3         |
| Ampli Audio | 12      | 0.5       |
| Moteur      | 24      | 10        |

## Schéma général
[[images/schema_elec.PNG]]


## PCB

### Carte Alimentation
[[images/carte_alim.JPG]]

### Impression carte connecteurs buste.

### Soudage carte connecteurs buste.
[[images/carte_distrib.JPG]]
[[images/carte_distrib1.JPG]]
[[images/carte_distrib2.JPG]]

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
