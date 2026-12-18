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

![Le bras contourne le mur](images/etape4_moveitpy.png)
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




## Remarques, difficultés

## Réponses détaillées

### Tuto 09 — MoveIt dans RViz

**Q1.** Les groupes (`panda_arm`, `hand`) et les poses nommées (`ready`, `extended`, `open`, `close`) sont définis dans le fichier SRDF (`panda.srdf`) de la configuration MoveIt. L'URDF ne décrit que la géométrie et les articulations. Le SRDF ajoute les groupes, les poses, les paires de liens dont on ignore les collisions, etc.

**Q2.** Non, la trajectoire change à chaque clic sur Plan. Le planificateur par défaut (OMPL, de type RRT) explore l'espace des configurations par tirages aléatoires : il trouve un chemin sans collision, mais pas toujours le même, ni forcément le plus court.

**Q3.** MoveIt utilise la cinématique inverse (IK) : à partir de la pose voulue de la pince (position et orientation), il calcule les angles des 7 articulations qui la réalisent. La cinématique directe fait le calcul inverse, des angles vers la pose.

**Q4.** Capture du plan qui contourne l'obstacle :

![Plan qui contourne l'obstacle](images/etape4_obstacle.png)

**Q5.** Non, la boîte n'existe pas physiquement. Elle est enregistrée dans la scène de planification (Planning Scene) gérée par le nœud `move_group`. Les autres composants en tiennent compte : le planificateur et la vérification de collisions (qui refusent les trajectoires et les buts en collision), et RViz qui l'affiche en s'abonnant à la scène.

**Q6.** `joint_state_broadcaster` lit l'état des articulations et le publie sur `/joint_states` (c'est lui qui publie). `panda_arm_controller` fait suivre au bras (7 articulations) la trajectoire envoyée par MoveIt. `panda_hand_controller` fait la même chose pour la pince (les doigts).

**Q7.** Ici, les contrôleurs de ros2_control pilotent un matériel simulé (mock components, sans physique) : c'est lui qui joue le rôle du robot, en reprenant la consigne comme état mesuré. Pour un vrai Panda, il faudrait remplacer ce matériel simulé par le pilote matériel du Panda (interface ros2_control vers le robot réel), tout en gardant les mêmes contrôleurs et le même `move_group`.

**Q8.** On utilise une trajectoire en ligne droite pour les phases d'approche et de retrait : quand la pince descend sur l'objet pour le saisir, puis quand elle remonte avec lui, ou pour le déposer. Une trajectoire planifiée librement peut décrire une courbe et heurter l'objet ou la table. La ligne droite est prévisible et sûre.

### Tuto 10 — Piloter le Panda avec MoveItPy

**Q1.** Avec MoveItPy, MoveIt tourne à l'intérieur de notre propre script Python : la bibliothèque crée le planificateur, la scène de planification et le moteur d'exécution dans le même processus que le nœud `moveit_py`. Il n'y a donc pas besoin d'un nœud `move_group` séparé.

**Q2.** Le launch donne au nœud `moveit_py` toute la configuration (URDF, SRDF, cinématique, planificateurs, contrôleurs) sous forme de paramètres attachés à ce nom de nœud. `MoveItPy(node_name="moveit_py")` lit ses paramètres sous ce nom exact. Avec un autre nom, il ne trouverait pas sa configuration.

**Q3.** `main` initialise ROS 2, crée l'objet `MoveItPy`, puis récupère le groupe du bras (`panda_arm`), celui de la pince (`hand`) et la scène de planification. Ensuite il envoie le bras en `ready` (départ = position actuelle, but = pose nommée, puis planification et exécution), puis vers une pose cartésienne de la pince tournée vers le bas. Chaque mouvement suit le même schéma : état de départ, but, `plan_and_execute`.

**Q4.** Le script est séquentiel : il enchaîne des mouvements bloquants puis se termine. Il n'attend pas d'événements, donc il n'a pas besoin de timer ni de callbacks. `bavard` et `ecouteur` devaient au contraire rester actifs pour publier périodiquement ou réagir aux messages, d'où la classe, le timer et le `spin`. MoveItPy gère lui-même ses échanges avec les contrôleurs.

**Q5.** La pose `(1.5, 0.0, 0.4)` est hors de l'espace de travail du Panda (portée d'environ 85 cm) : la cinématique inverse n'a pas de solution, donc la planification échoue. Par essais, la distance maximale atteignable devant le robot à 40 cm de hauteur est d'environ 0,7 m (valeur à confirmer par mes essais).

**Q6.** Quand le mur est ajouté alors que le bras le touche déjà, ou quand le but est dans le mur, MoveIt refuse de planifier. J'ai obtenu : `CheckStartStateCollision failed : 4 contact(s) detected : mur - panda_hand, mur - panda_leftfinger, mur - panda_link6, mur - panda_link7`. MoveIt n'accepte ni un état de départ en collision, ni un but en collision. J'ai donc ajouté un retour en `ready` avant l'obstacle et éloigné les poses du mur (y = ±0.4).

**Q7.** Capture du bras de l'autre côté du mur :

![Contournement de l'obstacle](images/etape4_moveitpy.png)

Ma partie de `main` (TODO 3 à 5) :

```python
    # 3. Pince : ouvrir puis fermer
    logger.info("étape 3. Pince : début")
    hand.set_start_state_to_current_state()
    hand.set_goal_state(configuration_name="open")
    plan_and_execute(panda, hand, logger)

    hand.set_start_state_to_current_state()
    hand.set_goal_state(configuration_name="close")
    plan_and_execute(panda, hand, logger)

    # Retour en ready : le bras s'éloigne avant l'ajout du mur
    logger.info("étape Retour en ready : début")
    arm.set_start_state_to_current_state()
    arm.set_goal_state(configuration_name="ready")
    plan_and_execute(panda, arm, logger)

    # 4. Obstacle : un mur devant le robot
    logger.info("étape 4. Obstacle : début")
    ajouter_boite(scene, "mur", (0.45, 0.0, 0.25), (0.05, 0.4, 0.5))

    # 5. Trois poses de part et d'autre du mur
    logger.info("étape 5. Trois poses : début")
    for y in (0.4, -0.4, 0.4):
        arm.set_start_state_to_current_state()
        arm.set_goal_state(pose_stamped_msg=pose_pince_vers_le_bas(0.35, y, 0.4), pose_link="panda_link8")
        plan_and_execute(panda, arm, logger)

        logger.info(f"Pose y={y} atteinte")
        time.sleep(10)
```

**Remarque.** Le script se termine avec un `exit code -11` (plantage à la fermeture de MoveItPy), après le message « Séquence terminée ». Tous les mouvements ont été planifiés et exécutés avant, donc cela n'affecte pas le résultat.

Remarque : en fin de script, le processus se termine avec un `exit code -11` (plantage à la fermeture de MoveItPy). Tous les mouvements ont été planifiés et exécutés avant (`Goal reached, success!`), donc ce plantage n'affecte pas le résultat.
