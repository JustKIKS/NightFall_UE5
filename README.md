<p align="center">
    <img src="https://i.imgur.com/vSoe4q7.png" alt="NightFall Logo" width="300">
</p>

# **Nightfall** 🌙​
- Jeu de parcours interactif en VR pour Meta Quest 3. 

# Description du projet 📖 🌓​

Dans le cadre de ce projet, quatre thématiques étaient proposées : jeu de parcours interactif en VR, visite virtuelle d’un musée ou d’une galerie d’art, simulateur de formation en réalité virtuelle (ex. premiers secours) ou expérience de storytelling immersive en AR/VR. Notre équipe a choisi de développer un **jeu de parcours interactif en réalité virtuelle**, centré sur une **expérience horrifique narrative**.

**NightFall** est un jeu VR dans lequel le joueur incarne un **enfant prisonnier de son propre cauchemar**. Plongé dans un monde sombre et oppressant, il se réveille au **cœur d’un labyrinthe inquiétant**, où la frontière entre rêve et réalité disparaît. Traqué par un **démon**, symbole de ses peurs les plus profondes, le joueur doit survivre et avancer dans cet environnement hostile.

Pour se libérer de ce cauchemar sans fin, le joueur doit **explorer le labyrinthe, éviter la créature et récupérer sept clés** disséminées dans le niveau. Le démon patrouille, détecte le joueur dès qu’il entre dans son champ de vision et le poursuit activement, instaurant une **tension permanente** et obligeant le joueur à faire preuve de stratégie et de sang-froid.

**NightFall** combine **exploration, survie et mécaniques VR interactives**, offrant une expérience immersive où la peur, la narration et le gameplay se mêlent pour exploiter pleinement le potentiel de la réalité virtuelle sur **Meta Quest 3**.


# Organisation de l'équipe lors du projet 🧑‍💻🛠️
Voici la répartition des tâches et responsabilités de chaque membre de l'équipe lors du projet **VR Blueprint**
| Membre | Rôle | Tâches Principales | 
|--------|------|--------------------|
| Luka | Chef de projet & Développeur principal | Coordination générale<br>Level Design & World Building (île + labyrinthe, intégration des assets, optimisation LOD, lore)<br>IA et Animation (patrouille, poursuite, Animation Blueprint)<br>Intégration technique VR et Build (mappages axes, optimisation, build Android Meta Quest 3)<br>Gestion des erreurs et corrections liées à la map (taille excessive, ajustements nécessaires pour la compatibilité VR) |
| Lélia | Artiste 3D, Documentation & Interface | Création complète du personnage en 3D sous Blender (modélisation du corps et vêtements)<br>Importation dans Unreal Engine et personnage jouable<br>Rédaction et organisation du README<br>Création de l’interface du jeu (HUD et éléments visuels)<br>Implémentation du déplacement VR du personnage |
| Jérémy | Animateur & Développeur VR | Contribution à la gestion des sons avec Amine (bruits de pas, effets, ambiences)<br>Réalisation de plusieurs animations du projet<br>Implémentation du déplacement VR du personnage (locomotion et interactions de base) |
| Amine | Sound Designer & UI Designer | Gestion et intégration des sons (bruits de pas, ambiances, interactions)<br>Optimisation audio dans Unreal Engine<br>Création du HUD du joueur (barre de vie + interface) |

# Prérequis 🧾
Avant de lancer le projet assurez-vous d'avoir : 
- **Android Studio Flamingo** (pour configurer le SDK et le build Android)
- **Epic Games Launcher** et **Unreal Engine 5**
- Un **Meta Quest 3** configuré en mode développeur
- Connexion USB ou configuration sans fil du casque 
- Compte Epic Games pour accéder à Unreal Engine
> Note : certaines étapes peuvent varier selon votre système d'exploitation (Windows / macOS)

# Installation 🛠️
Pour installer et lancer le projet **VR Blueprint** : 
- Installer **Android Studio Flamingo** et configurer le SDK.
- Installer **Epic Games Launcher**, puis **Unreal Engine 5**
- Cloner le dépôt GitLab du projet: 
```bash 
git clone git@rendu-git.etna-alternance.net:module-10202/activity-54463/group-1068662.git
```
- Ouvrir le projet dans Unreal Engine 5.
- Vérifier que les plugins VR / Meta Quest sont activés.
- Connecter le **Meta Quest 3** (USB ou sans fil).
- Lancer le build et tester le jeu.

> Note : certaines étapes peuvent varier selon votre système d'exploitation (Windows / macOS) notamment la configuration du SDK Android et la connexion du casque 

# Fonctionnalités principales ✨
Le projet **VR Blueprint** propose plusieurs fonctionnalités immersives et interactives : 
- **Exploration du labyrinthe** : le joueur parcourt un labyrinthe complexe en VR, découvrant différents chemins et obstacles.
- **IA du monstre** : un monstre contrôlé par l'intelligence artificielle patrouille et poursuit le joueur lorsqu'il est détecté.
- **Survie et stratégie** : le joueur doit réfléchir et exploiter l'environnement pour échapper au monstre et atteindre la sortie.
- **Immersion VR** : intégration des contrôleurs Meta Quest 3, interactions avec l'environnement, sons et effets visuels pour renforcer l'ambiance horreur.
- **Personnage jouable** : le joueur incarne un personnage modélisé en 3D, importé dans Unreal Engine et contrôlable en VR.

# Ressources utilisées 📚
Voici les principales ressources que nous avons utilisées pour réaliser le projet **VR Blueprint** : 
- **Documentation d'installation pour différents systèmes d'exploitation** : 
    - macOS : https://youtu.be/dwkWqN8EtmQ?si=lSaHo5fkP_erAb2P
    - Windows : https://youtu.be/znvDJ9E-SFk?si=G1ll4ML5ITaC-go-
- **Création du personnage 3D** : 
    - Tutoriel utilisé : https://youtu.be/0FSXMUZ1DmA?si=KqV5kt9lnl2tVhEA
- **Création de l'IA monstre** : 
    - Tutoriel pour la création du monstre : https://youtu.be/1krRnE9nZcY?si=ai1c8Q_swRe3i25s
    - Tutoriel pour l'import du personnage de Mixamo vers Unreal Engine : https://youtu.be/N7n6_-ICRvE?si=p_GAgmtm-hiqN1ZI
- **Sons** : 
    - Tutoriel pour optimiser les sons : https://youtu.be/7YVDYM7DF2A?si=BkKy_cMSZvxZe66v