# Étape 1 — Découvrir ROS 2

## 🥉 Bronze — nœuds et topics de turtlesim

Commandes utilisées :

```bash
ros2 run turtlesim turtlesim_node
ros2 run turtlesim turtle_teleop_key
ros2 node list
ros2 node info /turtlesim
ros2 topic list
ros2 topic echo /turtle1/pose
ros2 topic echo /turtle1/cmd_vel
ros2 topic info /turtle1/cmd_vel
ros2 interface show geometry_msgs/msg/Twist
ros2 topic hz /turtle1/pose
rqt_graph
```

Réponses aux questions :

**Question 1 :** deux programmes tournent : turtlesim_node affiche la tortue, turtle_teleop_key lit le clavier.

**Question 2 :** /turtlesim reçoit les vitesses sur /turtle1/cmd_vel et publie la position sur /turtle1/pose. Service : /spawn. Action : /turtle1/rotate_absolute.

**Question 3 :** le type est geometry_msgs/msg/Twist, avec les champs linear et angular. La télécommande utilise linear.x et angular.z.

**Question 4 :** /turtle1/pose publie l'état de la tortue en continu. /turtle1/cmd_vel transporte des ordres, envoyés seulement quand on appuie sur une touche.

**Question 5 :** /teleop_turtle publie sur /turtle1/cmd_vel, et /turtlesim y est abonné.

![Graphe](images/etape1_graphe.png)

## 🥈 Argent — topic pub, service, paramètre

Commandes utilisées :

```bash
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 1.8}}"
ros2 topic pub --rate 1 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 1.8}}"
ros2 service call /spawn turtlesim/srv/Spawn "{x: 2.0, y: 2.0, theta: 0.2, name: 'turtle2'}"
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{r: 255, g: 0, b: 0, width: 5, 'off': 0}"
ros2 service call /clear std_srvs/srv/Empty
ros2 param list /turtlesim
ros2 param get /turtlesim background_r
ros2 param set /turtlesim background_r 150
ros2 param set /turtlesim background_g 50
ros2 param set /turtlesim background_b 100
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.57}" --feedback
```

Réponses aux questions :

**Question 6 :** le signe de angular.z donne le sens de rotation (positif à gauche, négatif à droite), sa valeur la vitesse. Avec linear.y la tortue glisse sur le côté, ce qu'une voiture ne peut pas faire.

**Question 7 :** les topics /turtle2/cmd_vel, /turtle2/pose et /turtle2/color_sensor sont apparus. Pour faire avancer turtle2, on publie un Twist sur /turtle2/cmd_vel.

**Question 8 :** ros2 param set /turtlesim background_r 150, background_g 50 et background_b 100.

**Question 9 :** la rotation prend du temps. Une action donne des retours, un résultat et peut être annulée. Exemple : la navigation d'un robot vers un point.

## 🥇 Or — figure dessinée en ligne de commande

Commandes utilisées :

```bash
ros2 service call /reset std_srvs/srv/Empty
for t in 0.0 1.57 3.14 -1.57; do
  ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: $t}"
  ros2 service call /turtle1/teleport_relative turtlesim/srv/TeleportRelative "{linear: 2.0, angular: 0.0}"
done
```

Réponses aux questions :

**Question 10 :** la tortue dessine un carré : elle s'oriente avec rotate_absolute puis avance avec teleport_relative, quatre fois.

![Carré](images/etape1.png)
