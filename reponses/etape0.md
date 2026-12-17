# Étape 0 — Mise en place

## Qui et où

- **Nom :** Dorra Saadallah 
- **Machine utilisée :** VM université *(gardez la bonne réponse)*
- **Numéro de VM (= `ROS_DOMAIN_ID`) :** 11 

## Vérification des paquets

Collez ici le résultat de la boucle de vérification (Tuto 05, étape 5) :

```text
OK      turtlesim
OK      demo_nodes_py
OK      robot_state_publisher
OK      joint_state_publisher_gui
OK      xacro
OK      tf2_tools
OK      moveit_py
OK      moveit_resources_panda_moveit_config
OK      rviz_visual_tools

```

## Vérification MoveIt

Collez ici les dernières lignes affichées par `ros2 launch tp_moveit_py moveit_py.launch.py` (les lignes `[OK]`) :

```text
/usr/bin/colcon
/opt/ros/jazzy/bin/check_urdf

[verif-1] [INFO] [1797504782.260105699] [verif]:   [OK] bras -> extended
[verif-1] [INFO] [1797504782.263140553] [verif]:   [OK] bras -> ready
[verif-1] [INFO] [1797504782.265217397] [verif]:   [OK] pince -> open
[verif-1] [INFO] [1797504782.268319538] [verif]:   [OK] pince -> close
[verif-1] [INFO] [1797504782.275079655] [verif]:   Vérification réussie : 4/4
```

## Remarques, difficultés

