## Architecture de RobAIR
[[images/architecture.png]]

## Liste des messages ROS

| Topic          | Type                  | Fonction                                            |
|----------------|-----------------------|-----------------------------------------------------|
| /battery_level | std_msgs::Int32      | Niveau de la batterie                               |
| /log           | std_msgs::String      | Log                                                 |
| /cmdmotors     | robairmain::MotorsCmd | Commande des moteurs                                |
| /eyes          | std_msgs::UInt8       | Identifiant de la matrice des yeux actuel           |
| /cmdeyes       | std_msgs::UInt8       | Identifiant de la matrice des yeux demandé          |
| /head          | std_msgs::Int8        | Angle de la tête en degrés                          | 
| /cmdhead       | std_msgs::Int8        | Commande de l'angle de la tête                      | 
| /reboot        | std_msgs::UInt8       | Lance un restart de Robair                          | 
| /aru           | std_msgs::Bool        | Valeur du bumper de la tête                         | 
| /bumper_rear   | std_msgs::Bool        | Valeur du bumper arrière                            | 
| /bumper_front  | std_msgs::Bool        | Valeur du bumper avant                              | 
| /touch_left    | std_msgs::Bool        | Valeur du toucher gauche                            | 
| /touch_right   | std_msgs::Bool        | Valeur du toucher droit                             | 
| /load_params   | std_msgs::Empty       | Demande à l'arduino de recharger les paramètres ROS | 
| /ping          | std_msgs::UInt64      | Timestamps d'envoi de l'envoie du ping              | 
| /pong          | std_msgs::UInt64      | Timestamps d'envoi de l'envoie du ping (en réponse) | 
