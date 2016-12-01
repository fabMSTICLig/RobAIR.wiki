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
Il faut simplement que les ports ci-dessus soient ouvert. 

#Utilisateur extérieur (internet) au réseau de RobAIR
Le réseau où se trouve RobAIR doit être configuré afin de rediriger les ports nommés ci-dessus vers RobAIR.
Il est donc conseillé de configurer RobAIR avec une ip fixe ou que le DHCP donne toujours la même adresse IP.

