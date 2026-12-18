# Étape 4 — Planifier avec MoveIt

Pour chaque palier atteint : les commandes utilisées, vos réponses aux questions de l'énoncé et une capture si elle est demandée. Laissez vides les paliers que vous n'avez pas faits.

## 🥉 Bronze — planification dans RViz, sequence.py

Commandes utilisées :

```bash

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

## 🥈 Argent — TODO de sequence.py

Commandes utilisées :

```bash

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
