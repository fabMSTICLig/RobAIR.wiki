#Liste des ports utilisés

| Port  | Utilité                                                  |
|-------|----------------------------------------------------------|
| 80    | interface web d’accueil                                  |
| 443   | interface de contrôle sécurisé (https)                   |
| 6080  | interface web d’accueil (debug/alternatif)               |
| 6081  | interface de contrôle sécurisé (https) (debug/alternatif)|
| 6478  | turn/stun serveur pour webrtc                            |
| 6060  | signal serveur pour webrtc                               |
| 6777  | websocket ros                                            |

#RobAIR et utilisateur dans le même réseau local
Il faut simplement que les ports ci-dessus soient ouvert et se connecter à l'adresse https://ADRESSEIP:6080/.

#Utilisateur extérieur (internet) au réseau de RobAIR
Le réseau où se trouve RobAIR doit être configuré afin de rediriger les ports nommés ci-dessus vers RobAIR.
Il est donc conseillé de configurer RobAIR avec une ip fixe ou que le DHCP donne toujours la même adresse IP.
Il faut ensuite créer configuerer le robot avec l'adresse public, l'utilitaire `changeip.bash` permet de faire cela:
``` bash
$ changeip.bash $ADRESSE_PUBLIC
```

Les utilisateurs pourront ainsi ce connecté sur le robot à l'adresse https://ADRESSE_PUBLIC:6080/.


