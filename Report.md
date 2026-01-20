# Rapport des problèmes rencontrés - Projet VR

**Contexte du projet**
Le projet consistait à créer un jeu en réalité virtuelle (VR) en groupe, en utilisant **Unreal Engine**.

**Objectifs**:
- Développer une expérience immersive en VR
- Implémenter des interactions avec les objets
- Optimiser les performances pour un rendu fluide

**Outils et technologies utilisés**: 
- **Unreal Engine 5**
- **Blender** pour certians modèles en 3D (ex: personnage)
- **Git** pour la gestion du code en équipe
- Casque VR : **Meta Quest 3**

# Problèmes rencontrés 

**Problème 1 : Déplacement du joueur en VR 🚶‍♂️**

**Description 📝**: 
Au début du projet, nous n'arrivions pas à faire bouger le joueur en VR. Après avoir réussi à activer le déplacement, le personnage flottait au lieu de marcher normalement, ce qui donnait une sensation peu réaliste.

**Contexte 🎮**: 
Ce problème est survenu lors des premières implémentations du déplacement du joueur avec le casque VR, pendant les tests sur Unreal Engine.

**Cause identifiée 🔍**:
- Initialement, le script de déplacement n'était pas correctement relié aux contrôleurs VR.
- Le mouvement du joueur ne prenait pas en compte la gravité ni l'animation de marche.

**Solution mise en place 🛠️**:
- Configuration correcte des contrôleurs VR pour activer le déplacement.
- Ajout de la gravité et ajustement du Blueprint pour simuler une marche réaliste.
- Test et ajustement jusqu'à obtenir un mouvement fluide et naturel.

**Statut 📌**: Résolu ✅

**Problème 2 : Création du personnage 3D sur Blender 🧍‍♂️**

**Description 📝**:
La création d'un personnage en 3D sur blender a présenté de grandes difficultés, étant donné que c'était la première expérience de modélisation en 3D de l'équipe. Des problèmes sont survenus concernant les proportions, les articulations et les détails du modèle.

**Contexte 🎮**:
Ce problème est apparu lors de la phase de création des assets du jeu, lorsque l'équipe avait besoin d'un personnage jouable.

**Cause indentifiée 🔍**:
- Manque d'expérience en modélisation 3D.
- Difficultés dans l'application des textures et le rigging.
- Complexité des fonctionnalités de Blender nécessitant un temps d'apprentissage important.

**Solution mise en place 🛠️**:
- Suivi de tutoriels pour maîtriser les bases de la modélisation et du rigging.
- Réalisation d'un modèle finalisé, simplifié par rapport à l'idée initiale.

**Statut 📌**: Modèle terminé mais non utilisé dans le jeu ❌

**Problème 3 : Détection et comportement du monstre en VR 👾**

**Description 📝**:
Au début, l'équipe a rencontré des problèmes pour que le monstre détecte correctement le personnage principal en VR. Une fois la détection résolue, d'autres problèmes sont apparus concernant le déplacement du monstre, qui ne suivait pas correctement le joueur dans certaines situations.

**Contexte 🎮**:
Ce problème est survenu lors de l'implémentation de l'IA du monstre et de son système de poursuite pendant les tests en VR.

**Cause indentifiée 🔍**:
- Initialement, les scripts de détection n'étaient pas configurés pour les mouvements du joueur en VR.
- Par la suite, des conflits entre les Blueprints de déplacement du monstre et le système de position du joueur ont empêché une poursuite fluide.

**Solution mise en place 🛠️**:
- Ajustement des scripts de détection pour que le monstre réagisse correctement à la présence du joueur.
- Modification des Blueprints de déplacement pour que le monstre suive le joueur de manière fiable.
- Tests répétés jusqu'à ce que le comportement soit correct.

**Statut 📌**: Résolu ✅

**Problème 4 : Optimisation des lumières en VR 💡**

**Description 📝**:
Au début, certaines lumières du jeu clignotaient, ce qui provoquait des baisses de performances importantes en VR. De plus, la présence de trop de lampadaires dans certaines scènes continuait de provoquer des lags dans le casque VR.

**Contexte 🎮**:
Ce problème est apparu lors des tests de performance en VR, lorsque les scènes comportaient un grand nombre de lumières et d'éléments dynamiques.

**Cause identifiée 🔍**:
- Les lumières dynamiques consommaient trop de ressources et provoquaient des baisses de FPS (image par seconde) en VR.
- La concentration élevée des lampadaires dans certaines zones surchargeait le moteur de rendu.

**Solution mise en place 🛠️**:
- Réduction du nombre de lumières dynamiques en les remplaçant par des lumières statiques lorsque cela était possible.
- Mise en place du baking des lumières afin de pré-calculer l'éclairage et réduire la charge en temps réel.
- Diminution de la portée et de l'intensité de certaines lumières pour limiter leur impact sur les performances.
- Désactivation des ombres dynamiques sur les lampadaires non essentiels.
- Optimisation du placement des lampadaires pour éviter une surcharge lumineuse dans certaines scènes.

Statut 📌 : Résolu ✅

**Problème 5 : Problèmes d’interface utilisateur en VR 🖥️**

**Description 📝**
Au départ, l'interface du jeu avait été conçue pour une vue en première personne classique, ce qui la rendait incompatible avec la réalité virtuelle. Après adaptation pour la VR, un nouveau problème est apparu, les deux boutons de l'interface n'étaient pas interactifs avec les lasers VR. Il était alors nécessaire d'utiliser une touche de la manette pour afficher le menu de base du casque afin de pouvoir cliquer sur les boutons.

**Contexte 🎮**:
Ce problème est survenu lors de l'adaptation de l'interface utilisateur pour une utilisation en VR, pendant les phases de test du jeu avec les contrôleurs et les interactions laser.

**Cause identifiée 🔍**:
- L'interface avait initialement été développée pour un affichage en première personne non VR.
- Les boutons de l'interface n'étaient pas configurés pour interagir avec les systèmes de pointeur laser VR.
- Les interactions étaient limitées aux menus natifs du casque, empêchant une utilisation directe de l'interface du jeu.

**Solution mise en place 🛠️**:
- Refonte de l'interface utilisateur afin qu'elle soit compatible avec l'affichage et les interactions en VR.
- Adaptation des boutons pour qu'ils puissent être sélectionnés via les lasers des contrôleurs VR.
- Ajustement des paramètres d'interactions afin de supprimer la dépendance au menu de base du casque.
- Tests répétés pour améliorer l'ergonomie et la fluidité de l'interface.

**Statut 📌**: Résolu partiellement ⚠️

**Problème 6 : Gestion et fusion des zones de sons en VR 🔊**

**Description 📝**:
Le jeu présentait des difficultés au niveau de la gestion des zones sonores. Lorsque le joueur passait d’une zone de son à une autre, la transition était trop brutale, ce qui créait une sensation étrange et peu naturelle. Les sons ne se mélangeaient pas correctement entre les différentes zones.

**Contexte 🎮**:
Ce problème est apparu lors de l’implémentation du sound design en VR, notamment lors des déplacements du joueur entre différentes zones de l’environnement.

**Cause identifiée 🔍**:
- Les zones de sons étaient trop strictement délimitées, provoquant des coupures nettes entre les ambiances sonores.
- L’absence de transitions progressives empêchait une fusion naturelle des sons.
- Les paramètres de spatialisation n’étaient pas entièrement adaptés à une expérience VR immersive.

**Solution mise en place 🛠️**:
- Mise en place de zones de transition entre les différentes zones sonores.
- Ajustement progressif du volume afin de permettre une fusion fluide des sons.
- Optimisation des paramètres de spatialisation audio pour renforcer l’immersion en VR.
- Tests répétés pour obtenir des transitions sonores naturelles et cohérentes.

**Statut 📌**: Résolu ✅

**Problème 7 : Mise en place d’une barre de vie évolutive en VR ❤️**

**Description 📝**:
Au départ, la barre de vie du joueur n’était pas dynamique et ne reflétait pas correctement l’état de santé en temps réel. Cela rendait la lecture de l’information difficile pour le joueur, notamment en VR où l’interface doit être claire et intuitive.

**Contexte 🎮**:
Ce problème est apparu lors de l’implémentation de l’interface utilisateur et des mécaniques de gameplay liées à la gestion de la vie du joueur en environnement VR.

**Cause identifiée 🔍**:
- La barre de vie était statique et ne se mettait pas à jour en fonction des dégâts reçus ou de la récupération de vie.
- Les scripts de gestion de la santé n’étaient pas correctement liés à l’interface utilisateur.
- L’affichage de la barre de vie n’était pas entièrement adapté à la VR.

**Solution mise en place 🛠️**:
- Mise en place d’un système de gestion de la vie du joueur avec des valeurs dynamiques.
- Liaison de la barre de vie aux scripts de santé afin qu’elle se mette à jour en temps réel.
- Adaptation visuelle de la barre de vie pour garantir une bonne lisibilité en VR.
- Tests répétés pour vérifier le bon fonctionnement du système en situation de jeu.

**Statut 📌**: Résolu ✅

**Problème 8 : Problèmes de gestion de projet avec Git 🧩**

**Description 📝**:
L’équipe a rencontré plusieurs difficultés lors de l’utilisation de Git pour le travail collaboratif. Des conflits sont apparus lors des fusions de branches, entraînant parfois des pertes de modifications ou des erreurs dans le projet.

**Contexte 🎮**:
Ce problème est survenu durant le développement du jeu en équipe, lorsque plusieurs membres travaillaient simultanément sur les mêmes fichiers et fonctionnalités.

**Cause identifiée 🔍**:
- Mauvaise organisation des branches de travail.
- Modifications simultanées sur les mêmes fichiers, provoquant des conflits de fusion.
- Manque de communication et de coordination lors des commits et des merges.

**Solution mise en place 🛠️**: 
- Mise en place d’une meilleure organisation des branches (branches dédiées par fonctionnalité).
- Communication renforcée au sein de l’équipe avant les fusions de branches.
- Résolution manuelle des conflits Git afin de préserver les modifications importantes.
- Utilisation plus rigoureuse des messages de commit pour un meilleur suivi du projet.

**Statut 📌**: Résolu partiellement ⚠️

# Conclusion générale 🎯
Le projet de création d’un jeu en réalité virtuelle a permis à l’équipe de se confronter à de nombreux défis techniques et créatifs. Du développement du déplacement du joueur à l’implémentation de l’IA du monstre, en passant par la gestion des lumières, du son, de l’interface et de la barre de vie, chaque étape a nécessité des tests approfondis et des ajustements pour garantir une expérience fluide et immersive en VR.

Ce projet a également mis en lumière l’importance de la collaboration et de la communication au sein d’une équipe, notamment pour gérer le travail avec Git et éviter les conflits sur le code. Les solutions apportées aux différents problèmes ont permis de consolider nos compétences techniques sur Unreal Engine, Blender et la VR en général, tout en développant notre capacité à résoudre des problèmes complexes de manière collaborative.

Malgré les progrès réalisés, certains aspects restent partiellement résolus, comme l’interaction complète de l’interface en VR et la gestion de Git. Ces limites offrent des pistes d’amélioration pour de futures versions du projet, notamment l’optimisation des interactions, des transitions sonores et la structuration du travail en équipe.

En résumé, ce projet a été une expérience enrichissante, permettant à chacun de renforcer ses compétences techniques et organisationnelles, tout en participant à la création d’une expérience immersive et cohérente en réalité virtuelle.