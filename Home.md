Bienvenu sur le wiki de Rob-AIR !

RobAIR est un robot de téléprésence qui permet à une personne distante d'interagir à l'aide d'une application de visio-conférence et une interface de pilotage.

Les prérequis pour utliser Robait sont :
* un robair fonctionnel (matériel et logiciel)
* une connection http/https disponible entre le pilote et le robot
* un ordinateur avec un navigateur web (chrome de préférence) côté pilote

# Prise en main du robot

## Démarrer le robot

Pour démarrer le robot il suffit de pousser l'interrupteur de l'alimentation générale.

Une fois la base et l'electronique du robot sous-tension. Vous pouvez connecter la tablette et la connecter par USB au reste du système.

Respectez toujours cet ordre :
1/ Alimentation du Robot
2/ Alimentation de la tablette
3/ Connexion des deux avec le câble USB.

ATTENTION : si vous connectez le robot après la tablette, vous n'êtes pas à l'abris que le robot se déplace de façon inattendue.

Une fois la tablette allumée, vous pouvez démarrer le serveur d'application de robair qui permettra le piltage et l'application de visio-conférence.

Pour cela vous disposer des commandes :

* robair start : lance l'ensemble des noeuds ROS et des serveurs d'application
* robair stop : permet d'arrêter l'ensemble des noeuds

## Se connecter à réseau

Robair est un robot téléopérer. Cela suppose qu'il existe une connexion Internet entre le pilote et le robot. Nous allons décrire brièvement des architectures de base pour utiliser le robot. 

Il est important de noter que RobAIR utilise des ports spécifiques pour la vision conférence : configuration réseau (https://github.com/fabMSTICLig/RobAIR/wiki/Configuration-réseau)

### réseau local ad-hoc avec un routeur 



### réseau sur Internet


## L'interface de pilotage

### côté pilote client

Le Certificat


### côté robot



### Problèmes et solutions connus

* Si le robot se met à bouger tout seul :
** vous avez sans doute lancer la commande robair start avant d’avoir brancher le câble du HUB USB ; appuyez sur le bouton d’arrêt
d’urgence ; entrez la commande robair stop ; puis entrez à nouveau la commande robair start
* Si le robot ne bouge pas quand on le pilote depuis le client
** plusieurs possibilités :
- soit le robot est déchargé, dans ce cas vous devriez le voir dans l’interface client (icône en haut à droite) => mettez le robot à charger (cf : Recharger la batterie de Robair)
- soit la carte Arduino est tout simplement débranchée => vérifiez les branchements (cf : Vue d’ensemble de Robair)
- soit la commande robair start a été lancée trop vite (la tablette n’a pas eu le temps de détecter les Arduinos) (dans ce cas, un message
« Aucune carte Arduino détectée » a dû apparaître dans le terminal au moment du lancement) ; utilisez la commande robair restart
- soit le certificat de sécurité du client n’a pas été importé correctement (dans ce cas, vous devez avoir un message d’alerte de sécurité dans
votre navigateur) : le supprimer de la liste des certificats s’il y est et le réinstaller (voir $ Interface client)
- soit l’un des deux ordinateurs n’est pas à la bonne heure (dans ce cas, vous devez avoir un message d’alerte de sécurité dans votre
navigateur), se connecter à un réseau internet et forcer la mise à jour de l’heure (Commandes pour ubuntu : sudo apt-get install ntp ntpdate)
- soit le code de la Arduino a été modifié par erreur => rechargez le code de la Arduino en entrant dans le terminal la commande robair reload
* Si l’interface client se lance, mais reste vide
** vérifiez que l’ordinateur utilisé possède bien une webcam
* Si le son du robot siffle et devient de plus en plus aigu, c’est parce que le son boucle entre les haut-parleurs et les micros.
** si possible, réduisez le volume du haut-parleur et/ou des micros
** pour l’interface client, utilisez un casque
* Si le robot dérape, c’est que les roues n’adhèrent pas assez :
** réduisez la vitesse et vérifier le serrage des roues


## Vue d'ensemble du code

Architecture du dossier Robair :

###.git : Contient les fichiers git qui permettent de gérer les différentes versions du code et son évolution. 

###arduino : Contient le code de la Arduino (.ino) et les librairies C++ associées, en particulier :
librairies/robair/Robair.cpp
librairies/robair/Robair.h 

###catkin_ws : Contient les fichiers du serveur ROS, en particulier le script de lancement des nœuds ROS :
* src/robairmain/launch/robair.launch

* configs : Fichier de configuration.

* data : Autres données de configuration (adresses des Arduinos mises à jour automatiquement)

* docs : Début de documentation.

* interface : Contient le code de l’interface Web. En particulier :
** dossier view : interfaces du client et du robot (html)
** dossier javascript : interfaces du client et du robot (javascript)

** Scripts : Fichiers d’installation et de lancement. En particulier :
robair

** signalmaster : Contient la librairie de connexion entre l’interface Web et le serveur ROS.

** simulator : Simulateur de Robair. (à voir avec Bastien Scher)

** ssl : Certificats de sécurité

