LE SECRET DES DEUX ROYAUMES — version reconstruite

Ce ZIP est une base de site reconstituée à partir des éléments évoqués.
Il comprend Accueil, Royaume Bleu, Royaume Violet, Aventure, Vote et Administration.

Fonctionnalités de cette base :
- Chronomètre d'aventure de 3 heures (lancer, pause, réinitialiser)
- Chronomètre de vote de 3 minutes (ouvrir/fermer)
- Gestion de candidats
- Création et publication/masquage d'objets cachés
- Soumissions de découvertes et validation/refus
- Déclencheurs d'objets : énigme, code, révélation

IMPORTANT : cette première version fonctionne en démonstration locale dans le navigateur.
Les données ne sont PAS encore synchronisées entre téléphones et peuvent disparaître
si les données du navigateur sont effacées. Firebase doit être connecté et sécurisé
avant le jeu réel. Les votes multi-téléphones et l'authentification admin ne sont pas
encore activés. Nous les ajouterons ensuite à partir de ton projet Firebase.


CORRECTION D'AFFICHAGE
Le CSS et le JavaScript sont maintenant intégrés directement dans index.html.
Cela évite certains problèmes des visionneuses HTML Android qui ne chargent pas
les fichiers style.css et app.js séparés. Les fichiers séparés sont conservés
dans le ZIP pour faciliter les prochaines modifications.

IMPORTANT
Cette correction vise l'affichage local. Elle ne connecte pas encore Firebase,
ne synchronise pas les données entre téléphones et n'active pas encore le vote réel.
Pour tester, extraire le ZIP dans un dossier puis ouvrir index.html avec Chrome.
