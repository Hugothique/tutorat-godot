---
title: 'Introduction à godot'
description: 'c cool godot'
pubDate: 'Jan 10 2026'
heroImage: '../../assets/blog-placeholder-3.jpg'
---

Y a 5 grandes fenêtres dans godot :
- les objets (qu'on appel nodes) dans la scène
- la vue de la scène
- vos fichiers
- l'inspecteur (les attributs des objets)

(screen scene)

Votre scène est composée de "nodes". Les nodes représente un composant de votre jeu.
![ma jolie scène](../../assets/introduction/nodes.png)

Il y a une hiéarchie avec des nodes "parents" et des nodes "enfants" qui sont imbriqués dedans.
Les enfants héritent de la position du parent (ce qui est par exemple pratique pour qu'un sprite suive la position du joueur), et en général on fait en sorte que dans le code seul la node parent peut accéder à ses enfants, et les enfants ne peuvent pas accéder à son parent.

En général la philosophie est qu'elles font quelque chose de précis et qu'elles sont réutilisables.
Ce sont des briques qu'on peut assembler et qui permettent de créer les objets du jeu.
Donc par exemple pour créer un personnage jouable, on peut prendre un character body (une node qui gère la physique) et lui donner en enfants une collision shape et un sprite.

Chaques nodes a ses propres attributs, qu'on peut voir dans l'inspecteur :
(screen inspecteur 2)

c'est bien beau tout ça mais faut coder un jour, ça tombe bien on peut ajouter du script sur les nodes avec un clique droit.
(screen script)

C'est du gdscript et c'est presque du python (désolé mais le c# sur godot c'est éclaté pour l'instant), ça ressemble à ça :
(screen gdscript)

C'est le script d'exemple pour le character body.
C'est quoi tout ça me demandez vous ?
Je vais pas rentrer dans les détails du code mais expliquer la syntaxe et à quoi servent les fonctions.
Le script commence par extends pour dire qu'il hérite de la class CharacterBody2D (c'est de la POO et si vous en avez pas fait, ça arrive au 2nd semestre tkt, ça permet de récupérer les fonction de la class CharacterBody2D très très grosso modo)

y a 3 grandes fonctions ici :
- `ready()` est appelée quand l'objet est créé
- `_process(delta : float)` est appelée à chaque frame, delta donne le temps entre 2 frames.
- `_physics_process(delta : float)` est appelée à chaque "tic" du moteur de physique, qui est généralement fixé à 60 fois par secondes. Donc si le jeu tourne à 120 fps, le moteur de physique restera à 60 fps, donc la fonction `_process`sera appelée deux fois plus par secondes... ça peut créer des bug si on fait pas gaffe. (j'ai perdu 2h là dessus ok)

Pour créer une fonction on utilise `func` à la place de `def` en python, et pour définir une variable il faut mettre `var`.


