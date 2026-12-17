# Étape 2 — Publish / subscribe

Pour chaque palier atteint : les commandes utilisées, vos réponses aux questions de l'énoncé et une capture si elle est demandée. Laissez vides les paliers que vous n'avez pas faits.

## 🥉 Bronze — package et nœud bavard

Commandes utilisées :

```bash
ros2 pkg create mon_package --build-type ament_python --dependencies rclpy std_msgs --license Apache-2.0
colcon build --symlink-install
source install/setup.bash
ros2 run mon_package bavard
ros2 node list
ros2 topic echo /chatter
ros2 topic hz /chatter
ros2 topic info /chatter
ros2 run demo_nodes_py listener
rqt_graph
```

Réponses aux questions :
**Question 1 :** les dépendances rclpy et std_msgs sont aux lignes 10 et 11
de package.xml.

**Question 2 :** il faut ajouter dans console_scripts la ligne
'ecouteur = mon_package.ecouteur:main',

**Question 3 :** /bavard publie sur /chatter et /listener y est abonné.
La structure est la même qu'avec turtlesim : un publisher, un topic, un abonné.

**Question 4 :** le listener reçoit mes messages parce qu'il utilise le même
nom de topic (chatter) et le même type (std_msgs/msg/String), dans le même
ROS_DOMAIN_ID.

![Graphe](images/etape2_graphe.png)

## 🥈 Argent — nœud ecouteur et modifications

Commandes utilisées :

```bash
ros2 topic hz /chatter
ros2 topic echo /bavardage
ros2 run mon_package bavard
ros2 run mon_package ecouteur
```

Réponses aux questions :
**Question 5 :** avec --symlink-install, install/ pointe vers mes fichiers
sources. Une modification d'un .py existant est prise en compte au relancement
du nœud, sans recompiler.

**Question 6 :** ros2 topic echo /bavardage montre que le nœud publie toujours.
Le listener écoute chatter : les noms de topics ne correspondent plus.

**Question 7 :** TypeError: 'NoneType' object is not callable. Avec les
parenthèses, publier() est exécutée tout de suite et renvoie None. Le timer
reçoit None au lieu d'une fonction, et l'erreur arrive quand il l'appelle.

**Question 8 :** les deux ecouteur reçoivent les mêmes messages. ros2 node list
affiche deux fois /ecouteur, ce qui est gênant : on ne peut plus les distinguer
ni les cibler avec les commandes ros2. Avec -r __node:=ecouteur2, chacun a un
nom unique.

**Question 9 :** ecouteur attend sans rien afficher, puis reçoit dès que bavard
démarre. Si on arrête bavard, il se tait ; au relancement, il reçoit à nouveau
sans être redémarré.

## 🥇 Or — communication avec un voisin ou paramètre ROS

Commandes utilisées :

```bash

```

Réponses aux questions :




## Remarques, difficultés
