Le système de Tapper qui est centrées sur la gestion simultanée de plusieurs actions dans un espace de jeu fixe. il est entièrement basé sur le timing, la coordination et la rapidité d’exécution.

### vies 

<img width="135" height="45" alt="vies" src="https://github.com/user-attachments/assets/2bba9dfb-9881-4998-8caf-8c68279b83fe" />

Les joueurs incarnent un barman qui doit servir des boissons à un nombre croissant de clients dans quatre [comptoirs](https://github.com/Drayzzer/GDD-Tapper/wiki/Level-Design#environnements) différents, en remplissant une chope à l’un des quatre robinets.

Quatre robinets sont disposés sur l’écran. Le joueur doit naviguer entre eux pour servir les clients qui avancent vers lui. Il peut également se déplacer d’un bout à l’autre de l’écran (par exemple, s’il est en bas, il peut se téléporter en haut).

<img width="200" height="200" alt="fill bottle" src="https://github.com/user-attachments/assets/f241dd27-2faf-4a60-aecd-19d6df53ab89" />

En restant quelques secondes sur un robinet, la chope se remplit — cela est visible à l’écran grâce au verre qui se remplit progressivement.
Lorsque le joueur relâche le robinet, la chope glisse automatiquement vers le client qui avance le long du comptoir.

Les clients progressent lentement, tandis que le joueur se déplace rapidement entre les tireuses. Lorsqu’un client attrape une chope, il est repoussé vers le fond de la salle, sauf s’il est en train de boire ou distrait.

Si le joueur avance le long du comptoir et qu’un client se trouve sur son chemin, il ne se passe rien.

Si une chope n'est _**pas attrapée**_ , elle tombe du comptoir à l'autre bout, et le joueur _**perd une vie**_ .


<img width="143" height="100" alt="fill pnj" src="https://github.com/user-attachments/assets/c2bf37ce-1f4d-413a-9c56-0b40fac644a7" />

Le but est de faire sortir tous les clients de l’écran ; sinon, ils continueront d’avancer.
Lorsqu’un client a fini sa boisson, il fait glisser sa chope vide vers le joueur, qui doit la récupérer avant qu’elle ne tombe. Si une chope vide atteint le bout du comptoir et tombe, le joueur perd une vie.

## mécanique

Tapper est un jeu au rythme effréné qui exige des réflexes rapides et une réflexion stratégique.

Le gameplay repose sur une boucle courte et addictive : anticiper, servir, récupérer les verres, recommencer.
Cette répétition volontaire, combinée à une montée progressive de la difficulté, entretient un sentiment de flow et de maîtrise qui pousse le joueur à recommencer encore et encore.

Toutes les actions possibles reposent sur des déplacements horizontaux et verticaux, ainsi que sur l’action de tirer une chope en direction verticale.

<img width="1058" height="225" alt="run item" src="https://github.com/user-attachments/assets/5728d0d2-1cd4-4c0f-a23a-cbae2fa4768e" />

## Mécanique ennemies

Si un client attrape la chope, il est repoussé plus ou moins loin de manière aléatoire.
Si un client attrape la chope, il y a une chance qui laisse un pourboire, 

Le pourboire aura pour effet de faire apparaître des [Pom-Pom-Girls](https://github.com/Drayzzer/GDD-Tapper/wiki/Level-Design#pompomgirls-du-niveau-1) qui pourront distraire certains clients choisis aléatoirement qui s'arrêtent d'avancer et regarde les pom-pom-girls

<img width="100" height="90" alt="distrait" src="https://github.com/user-attachments/assets/531aa50e-ca56-4188-a34b-1c8d7978f57e" />

### Vitesse des ennemis 

La vitesse des ennemis dépend du comptoir d'apparition, les ennemis du comptoir le plus bas iront plus vite que ceux qui sont tout en haut et la vitesse est décroissante du plus haut au plus bas entre les comptoirs.

<img width="600" height="400" alt="vitesse" src="https://github.com/user-attachments/assets/a46f5d68-a248-45f4-8707-f916d1bb1a93" />


Plus le joueur fais durer la vague, plus les ennemies iront de plus en plus vite 