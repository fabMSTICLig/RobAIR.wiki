# Développer de nouvelles fonctionnalités pour RobAIR

## Pré-requis:
* avoir un système Ubuntu installé, 
* avoir ROS kinetic installé (http://wiki.ros.org/kinetic/Installation/Ubuntu),
* avoir Arduino IDE installé,
* avoir vim installé,
* avoir une carte arduino avec le programme RobAIR installé connecté à la tablette sur le port USB (si problème d’accès, changer les droits chmod 777 /dev/ttyACM0)

Nous proposons une installation automatique du système Ubuntu, ROS Kinetic, Arduino IDE et l’ensemble du code de RobAIR au lien suivant (lien)

## Architecture de RobAIR
[[images/architecture.png]]

## Ajouter une nouvelle fonctionnalité en ROS
Objectif de ce tutoriel est de permettre la création de nouvelles fonctions à RobAIR en s'appuyant sur les nodes ROS et les Topics existants. 

Pour cette exemple, nous voulons que RobAIR joue un son lorsqu’il heurte un obstacle.
Nous aurons donc besoin de créer un package qui associera une collision à la lecture d’une piste audio.

### Ajout du son 
Installation du player audio sound_play :
http://wiki.ros.org/sound_play

``` bash
sudo apt-get install ros-kinetic-audio-common
```
Test du node sound_play dans un nouveau terminal

``` bash
rosrun sound_play soundplay_node.py
```

Vérification des 3 différentes fonctions en ligne de commande
Jouer des sons de l'environnement : 

``` bash
rosrun sound_play playbuiltin.py 2
``` 

Jouer de la synthèse vocale:

``` bash
rosrun sound_play say.py "hello world"
``` 

Jouer un fichier audio
``` bash
rosrun sound_play play.py /home/absolute/path/to/sound.wav
```

### Les topics
Avant d’aller plus loin, nous devons identifier les topics (“sujets”) et le type des messages que nous allons utiliser pour notre nouvelle fonction. Un noeud peut émettre et/ou recevoir des messages sur une topic donnée.

Lancer RobAIR :

``` bash
robair start
```

Lister les topics disponibles :
``` bash
rostopic list
```

Nous utiliserons les topics :

/bumper_front
``` bash  
rostopic info /bumper_front
```
  
Emet un booléen vrai lorsque le capteur de collision est activé sur l’avant du robot.
vérification du bon fonctionnement :
``` bash
rostopic echo /bumper_front
```

/robotsound
``` bash
rostopic info /robotsound
```

Permet de configurer le démarrage d’un son ou de la synthèse vocale
vérification du bon fonctionnement :

Synthèse vocale
``` bash
rostopic pub /robotsound sound_play/SoundRequest " {sound: -3, command: 1, volume: 1.0, arg :’hello’, arg2: ‘voice_kal_diphone’} "
```
Pensez à utiliser l'auto complétion de pour accéder plus rapidement au package et découvrir les paramètres lorsque vous ne les connaissaient pas encore.

Lecture audio
``` bash
rostopic pub /robotsound sound_play/SoundRequest " {sound: -2, command: 1, volume:1.0, arg:’/home/robair/RobAIR/interface/media/sound.wav, arg2:’’} "
```

/cmdmotors
``` bash
rostopic info /cmdmotors
```

Permet de déplacer le robot en agissant sur la vitesse des moteurs : gauche (speedL) et droite (speedR), pour avancer (127) et pour reculer (-127)

Stop

``` bash
rostopic pub /cmdmotors robairmain/MotorsCmd « speedL: 0 
speedR: 0 »
```

Avancer

``` bash
rostopic pub /cmdmotors robairmain/MotorsCmd « speedL: 50 
speedR: 50 »
```

Reculer 
``` bash
rostopic pub /cmdmotors robairmain/MotorsCmd « speedL: -50 
speedR: -50 »
```

### Exercices :
faire déplacer le robot,
jouer des sons, synthèse vocale,
écouter des collisions
Créer un nouveau package en python 
Se positionner dans le répertoire src de /catkin_ws
``` bash
cd ~/RobAIR/catkin_ws/src
```

Générer un nouveau package (détail : http://wiki.ros.org/ROS/Tutorials/CreatingPackage)
Nous ajoutons en paramètre de cette fonction :
1/ le nom du package 
2/ la liste des packages dont il dépend
``` bash
catkin_create_pkg sound_robot rospy std_msgs robairmain
```

Se positionner dans le répertoire src de /catkin_ws
``` bash
cd sound_robot 
```

Comme nous allons utiliser python nous pouvons remplacer le répertoire /src par /scripts
mv src scripts

Créer un fichier python avec robot_sound.py
Pour plus de détails : http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29

vim robot_sound.py
``` bash
_________________________________________________________________
#!/usr/bin/env python

import rospy
import time
from std_msgs.msg import Bool
from robairmain.msg import MotorsCmd
from sound_play.msg import SoundRequest

def bumper_callback(data):
    	if data.data == True:
            	rospy.logout("Boum")
            	pub2 = rospy.Publisher('robotsound',SoundRequest,queue_size=10)
            	msg2 = SoundRequest()
            	msg2.sound = -2
            	msg2.command = 1
            	msg2.volume = 1.0
            	msg2.arg='/home/robair/RobAIR/catkin_ws/src/dance_robot/sound_poc.wav'
            	msg2.arg2=''
            	pub2.publish(msg2)

def hurt():
    	pub = rospy.Publisher('cmdmotors',MotorsCmd,queue_size=10)
    	rospy.init_node('dance',anonymous=True)
    	msg = MotorsCmd()
    	msg.speedL = 100
    	msg.speedR = 20
    	pub.publish(msg)
    	time.sleep(1)

    	rospy.Subscriber('bumper_front',Bool,bumper_callback)
    	rospy.spin()

if __name__ == '__main__':
   try:
  	hurt()
   except rospy.ROSInterruptException:
  	pass
```
___________________________________________________________________________
rendre exécutable le fichier python:
``` bash
sudo chmod +x dance.py
```

Compiler et installer le nouveau package:
``` bash
cd home/robair/RobAIR/catkin_ws/
catkin_make
catkin_make install 
```

Ajouter une commande sur le site web

Dans ce scénario, nous allons ajouter un bouton qui jouera un bruit de klaxon lorsqu’il est activé.

Ajout du bouton dans l’interface du pilote, éditer le fichier:
``` bash 
vim /RobAIR/interface/views/client/index.html
```

Ajouter dans le tableau une nouvelle ligne :
``` bash
<tr>
	<td>
		<button type="button" class="btw btn-default" id="sound">
			<span class="glyphicon glyphicon-bullhorn"></span>
		</button>
	</td>
</tr>
```

Pour voir le détail sur le glyphicon : https://www.w3schools.com/bootstrap/bootstrap_ref_comp_glyphs.asp

Nous créons un répertoire media avec le son .wav téléchargé sur le web :
http://soundbible.com/995-Jab.html

Ajout d’un événement au bouton lorsqu’il est cliqué avec la souris
Modifier le fichier javascript :
/RobAIR/interface/public/client/robair.js
et ajouter le binding :

``` bash
$(‘#sound’).mousedown(playSound);
```

Création de la fonction ROS playSound qui émettra un message au node sound_play pour jouer le son :

Création du publisher :
``` bash
var topicSound = new ROSLIB.Topic({
	ros: ros,
	name: ‘/robotsound’,
	messageType: ‘sound_play/SoundRequest’ 
});
```

Création de la fonction avec le message à envoyer
``` bash
var playSound = function(){
	var sound_msg = new ROSLIB.Message({
		sound: -2;
		command: 1,
		volume: 1.0,
		arg:’/home/robair/RobAIR/interface/media/sound.wav’,
		arg2:’’
	});
}
```

Fonction pour de la synthèse vocale
``` bash
var tellSomething = function(){
	var tell_msg = new ROSLIB.Message({
		sound: -3;
		command: 1,
		volume: 1.0,
		arg:’hello’,
		arg2:’voice_kal_diphone’
	});
}
```

Tester le nouveau bouton 

Démarrer RobAIR ou redémarrer RobAIR
``` bash
robair start
robair restart
```

détail (https://github.com/fabMSTICLig/RobAIR/wiki/Configuration-r%C3%A9seau)
Si première connection aller sur http://ADDRESS_IP:6081

Appuyer sur le lien Certificat

Télécharger le certificat et l’installer.

Sur le robot :
https://ADDRESS_IP_DU_ROBOT:6080

Sur le navigateur du pilote 
https://ADDRESS_IP_DU_ROBOT:6080
