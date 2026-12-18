# Étape 4 — Planifier avec MoveIt

Pour chaque palier atteint : les commandes utilisées, vos réponses aux questions de l'énoncé et une capture si elle est demandée. Laissez vides les paliers que vous n'avez pas faits.

## 🥉 Bronze — planification dans RViz, sequence.py

Commandes utilisées :

```bash
source install/setup.bash
ros2 launch tp_moveit_py moveit_py.launch.py script:=sequence
```

Réponses aux questions :

**Question 1.** Les groupes (`panda_arm`, `hand`) et les poses nommées (`ready`, `extended`, `open`, `close`) sont définis dans le **SRDF** de la configuration MoveIt du Panda. L'URDF ne décrit que la géométrie et les articulations. Le SRDF ajoute la partie sémantique : groupes d'articulations, poses nommées, paires de liens dont on ignore les collisions.
**Question 2.** Non, la trajectoire n'est pas toujours la même quand je clique plusieurs fois sur Plan vers le même but. Le planificateur (OMPL) est probabiliste : il échantillonne des configurations au hasard pour trouver un chemin sans collision, donc chaque calcul peut donner un chemin différent, même si le point de départ et le but sont identiques.
**Question 3.** MoveIt fait un calcul de **cinématique inverse** (IK) : à partir de la pose voulue de la pince (position et orientation), il calcule les angles des articulations qui permettent de l'atteindre. C'est l'inverse de la cinématique directe, qui part des angles pour trouver la pose de la pince. Le Panda ayant 7 articulations pour un but à 6 degrés de liberté, il existe plusieurs solutions possibles, d'où le comportement parfois surprenant du bras quand on bouge la poignée.
**Question 4.** Capture du plan qui contourne l'obstacle :

![Plan qui contourne l'obstacle](images/etape4_obstacle.png)

**Question 5.** La boîte n'existe pas physiquement : c'est un objet virtuel. MoveIt la mémorise dans la **planning scene** (scène de planification), gérée par le nœud `move_group`. Le planificateur s'en sert pour éviter les collisions, et RViz l'affiche et la modifie via le plugin MotionPlanning. Tout autre programme connecté à `move_group` (par exemple un script MoveItPy) voit la même scène.
**Question 6.**
- `panda_arm_controller` : fait suivre aux articulations du bras la trajectoire envoyée par MoveIt.
- `panda_hand_controller` : fait de même pour les doigts de la pince.
- `joint_state_broadcaster` : publie l'état des articulations sur `/joint_states`. C'est lui qui publie ce topic.

**Question 7.** Dans cette démonstration, c'est ros2_control avec un matériel simulé (mock hardware) qui joue le rôle du robot : il renvoie comme position mesurée la consigne reçue, sans simuler la physique. Pour piloter un vrai Panda, il faudrait remplacer ce matériel simulé par le pilote matériel du vrai robot dans la configuration ros2_control. MoveIt et les contrôleurs resteraient inchangés.
**Question 8.** J'utiliserais une trajectoire en ligne droite pour l'approche finale (descendre sur l'objet) et pour le dégagement (remonter après la prise). Sur ces phases, la pince doit rester alignée avec l'objet : un chemin courbe pourrait heurter l'objet ou son environnement. Pour les grands déplacements en espace libre, la forme du chemin importe peu, un chemin sans collision suffit.
### Tuto 10 : MoveItPy

**Tuto 10, question 1.** MoveIt tourne à l'intérieur de mon script : `MoveItPy` embarque le moteur de planification et la scène dans le processus Python, donc il n'y a pas besoin d'un nœud `move_group` séparé.
**Tuto 10, question 2.** Le launch donne toute la configuration (URDF, SRDF, cinématique, contrôleurs) comme paramètres du nœud nommé `moveit_py`. `MoveItPy(node_name="moveit_py")` lit ses paramètres chez le nœud de ce nom. Avec un autre nom, il ne trouverait pas la configuration.
**Tuto 10, question 3.** `main` initialise ROS 2 (`rclpy.init()`) et crée un logger. Puis elle crée l'objet `MoveItPy` du nœud `moveit_py`, récupère les deux groupes de planification (`panda_arm` et `hand`) et le moniteur de la scène. Ensuite, premier mouvement : on part de la position actuelle, on fixe le but sur la pose nommée `ready`, puis on planifie et on exécute. Deuxième mouvement, même schéma, mais le but est une pose cartésienne : `panda_link8` à (0,4 ; 0,2 ; 0,4) m dans le repère `panda_link0`, pince vers le bas.
**Tuto 10, question 4.** `bavard` et `ecouteur` réagissent à des événements (un timer, des messages reçus) : il leur faut un `spin` pour que ces callbacks soient traités. Ce script est une suite d'actions faites l'une après l'autre. `plan` et `execute` attendent leur résultat, puis le script passe à la suite et se termine. MoveItPy gère lui-même ses communications ROS en interne.
**Tuto 10, question 5.** Le point (1,5 ; 0 ; 0,4) est à 1,5 m de la base, bien au-delà de la longueur du bras du Panda, qui fait un peu moins d'un mètre. Aucune combinaison d'angles ne place la pince là : la cinématique inverse ne trouve pas de solution, donc la planification échoue. Par essais, la distance maximale atteignable devant le robot à 40 cm de hauteur est d'environ [0.8] m.
**Tuto 10, question 6.** Quand j'ai placé la boîte sur la position visée avant la pose cartésienne, la planification a échoué (`Échec de la planification`) et le bras n'a pas bougé. Le but se trouve alors dans l'obstacle, donc en collision : MoveIt refuse de planifier vers une position où le robot toucherait un objet de la scène.
**Tuto 10, question 7.** Capture du bras qui contourne le mur :
![Le bras contourne le mur](images/etape4_obstacle.png)
## 🥈 Argent — TODO de sequence.py

Commandes utilisées :

```bash
ros2 launch tp_moveit_py moveit_py.launch.py script:=sequence
```

Réponses aux questions :


## 🥇 Or — prise et dépose, ou Gazebo

Commandes utilisées :

```bash

```

Réponses aux questions :


Capture (à enregistrer dans `images/`) :

![Capture étape 4](images/etape4.png)

## Remarques, difficultés
