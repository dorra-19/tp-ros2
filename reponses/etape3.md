# Étape 3 — Décrire et voir un robot

Pour chaque palier atteint : les commandes utilisées, vos réponses aux questions de l'énoncé et une capture si elle est demandée. Laissez vides les paliers que vous n'avez pas faits.

## 🥉 Bronze — mini-bras dans RViz, repères TF

Commandes utilisées :

```bash
check_urdf ~/tp-ros2/src/mini_bras/urdf/mini_bras.urdf
ros2 run robot_state_publisher robot_state_publisher --ros-args -p robot_description:="$(cat ~/tp-ros2/src/mini_bras/urdf/mini_bras.urdf)"
ros2 run joint_state_publisher_gui joint_state_publisher_gui
rviz2
ros2 topic echo /joint_states
ros2 run tf2_ros tf2_echo base bras
ros2 run tf2_tools view_frames
rqt_graph
```

Réponses aux questions :

**Q1.** La boîte est dessinée centrée sur son origine. Le bras fait 0,4 m, donc on décale le visuel de 0,2 m pour qu'il commence à l'épaule. Avec 0, l'épaule serait au milieu de la barre : la moitié dépasserait derrière le socle et le bras tournerait autour de son centre.

**Q2.** Non. Les deux utilisent des balises imbriquées, mais HTML décrit une page web avec des balises destinées au navigateur, alors que l'URDF est du XML qui décrit un robot (link, joint, axis, limit...).

**Q3.** ![Mini-bras tourné dans RViz](images/etape3_rviz.png)

**Q4.** Non, RViz ne fait que visualiser : aucune physique. Si on arrête le terminal 2, plus personne ne publie /joint_states : on ne peut plus bouger le bras. Si on arrête le terminal 1, l'URDF et les transformations ne sont plus publiés : les repères ne sont plus mis à jour et le modèle peut rester figé, disparaître ou passer en erreur.

**Q5.** L'épaule est une articulation revolute : elle ne permet qu'une rotation, donc l'origine du repère bras reste au même endroit et seule son orientation change. Le 0,3 vient de `<origin xyz="0 0 0.3">` dans le joint : l'épaule est 30 cm au-dessus de la base.

**Q6.** C'est joint_state_publisher_gui : il fournit les positions des articulations sur /joint_states. Un robot réel publierait sur ce même topic les angles mesurés par ses encodeurs (sensor_msgs/msg/JointState).

## 🥈 Argent — coude, pince et fichier launch

Commandes utilisées :

```bash
check_urdf ~/tp-ros2/src/mini_bras/urdf/mini_bras.urdf
colcon build --symlink-install
source install/setup.bash
ros2 launch mini_bras mini_bras.launch.py
```

Réponses aux questions :

**Q7.** L'épaule tourne autour de z, donc le bras bouge à l'horizontale. Le coude tourne autour de y, pour monter et descendre l'avant-bras. La paume n'a pas de curseur car son joint est fixed : il ne bouge pas.

**Q8.** On a ajouté des fichiers et modifié setup.py et package.xml, il fallait donc les installer avec colcon. Pour modifier seulement l'URDF, pas besoin de recompiler avec --symlink-install : on relance le launch.

## 🥇 Or — description en xacro

Commandes utilisées :

```bash

```

Réponses aux questions :


Capture (à enregistrer dans `images/`) :

![Capture étape 3](images/etape3.png)

## Remarques, difficultés
