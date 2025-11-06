Le système de Tapper qui est centrées sur la gestion simultanée de plusieurs actions dans un espace de jeu fixe. il est entièrement basé sur le timing, la coordination et la rapidité d’exécution.

### le joueur a 3 vies 

<img width="135" height="45" alt="vies" src="https://github.com/user-attachments/assets/2bba9dfb-9881-4998-8caf-8c68279b83fe" />

Les joueurs incarnent un barman qui doit servir des boissons à un nombre croissant de clients dans quatres [comptoir](https://github.com/Drayzzer/GDD-Tapper/wiki/Level-Design#environnements) différents en remplissant une chope à l'un des quatre robinets. 

4 robinets sont disposés sur l’écran le joueur devra naviguer entre ses 4 robinets pour servir les clients qui avance sur l’écran, le joueur pourra se déplacer à l'opposé de son emplacement de la ou il est (s’il y est en bas il peut se téléporter en haut ).

<img width="200" height="200" alt="fill bottle" src="https://github.com/user-attachments/assets/f241dd27-2faf-4a60-aecd-19d6df53ab89" />

En restant quelque seconde la chope sera pleine ( cela est montré dans le verre qui se remplis).
Le joueur relâche le robinet, ce qui la fait glisser automatiquement vers le client qui avance progressivement le long du comptoir. 
Les clients avance assez lentement et contrairement au joueur ou il se déplace entre chaque tireuse et des que les clients attrapent les chopes cela aura pour effet de les repousser, à condition de ne pas être en train de boire une bière ou d'être distraits. 

Si le joueur avance le long du comptoir et qu'il y a un client sur le chemin, il ne se passe rien 
 
Si une chope n'est _**pas attrapée**_ , elle tombe du comptoir à l'autre bout, et le joueur _**perd une vie**_ .
Si un client attrape la chope, il est repoussé vers l'autre bout de l'écran. 

<img width="143" height="100" alt="fill pnj" src="https://github.com/user-attachments/assets/c2bf37ce-1f4d-413a-9c56-0b40fac644a7" />

Le but est de faire sortir le client de l'écran, sinon continuera d'avancer. Lorsqu'un client a fini sa boisson, il fait glisser sa chope vide vers le joueur, qui reprend alors sa marche. Le joueur doit ramasser les chopes vides avant qu'elles n'atteignent le bout du comptoir et ne tombent au sol, car chaque chope qui tombe coûte une vie.

## mécanique

Tapper est un jeu au rythme effréné qui exige des réflexes rapides et une réflexion stratégique. 

Le gameplay repose sur une boucle courte et addictive : anticiper, servir, récupérer les verres et recommencer. Cette répétition volontaire, combinée à une montée progressive de la difficulté, entretient un sentiment de flow et de maîtrise qui pousse le joueur à recommencer encore et encore.

tout les actions possible se repose sur des déplacement horizontal et vertical et tirer en vertical



<img width="1058" height="225" alt="run item" src="https://github.com/user-attachments/assets/5728d0d2-1cd4-4c0f-a23a-cbae2fa4768e" />