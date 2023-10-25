# 1. Présentation du contexte de la problématique:
## 1.1 Client:
Martin Fourmis, chercheur au musée d'histoire naturelle qui a fait des études d'entomologie et qui adorait passer son temps à observer les insectes dans son jardin. Il est un spécialiste sur les fourmis.
## 1.2 Besoin
Il aimerais une application qui permettrais de simuler différentes situations dans une fourmilière en y mettant différents paramètre et voir en combien de temps la survie va durer.

# 2. Partie Prenante au projet
## 2.1 Client
Martin Fourmi.
## 2.2 Prestataires
EPHEC-TI groupe 2TL2-5 composé de Thierry Laloux, Patrycja Drewnoska et Louis Abraham représentés par Mr Dubruille.

# 3. Objectif du projet:
Développer un programme qui permettra à Martin Fourmi de simuler différents aspects d’une colonie de fourmis. Le résultat lui permettra d’observer l’évolution de la colonie à travers le temps et de voir comment elle s’adapte ou non à différentes conditions.

Le programme permettra à l'utilisateur de modifier différents paramètres de la colonie, tels que la taille de la colonie, la quantité de nourriture de départ, le climat dans lequel on se trouve, s'il y a une reine ou non,... Le programme sera ainsi capable de jouer différents scénarios en fonction des paramètres de départ. On pourra ainsi voir quels impacts sur la colonie de fourmis ont certains facteurs.

Il sera possible d'accélérer le temps afin que la simulation soit plus rapide.

# 4. Profil concerné:
Martin Fourmi est entomologiste. Il aimerait donc une simulation réaliste qui lui serve dans son travail. Il sera l'unique utilisateur du programme.

# 5. Fonctionnalités:
- L'utilisateur va pouvoir entrer des paramètres de base comme la taille de la colonie, la quantités de nourriture, la race des fourmis,...
- Il y aura la possibilité d'accélérer le temps afin que la simulation soit réalisée plus rapidement et de passer au jour suivant si on le souhaite.
- Apparition d'éléments aléatoires lors de la simulation, par exemple une tempête, une l'attaque de la colonie, ...
- L’utilisateur peut choisir le climat ainsi que le pays dans lequel la simulation aura lieu.
- Une interface graphique qui permet de voir la construction des galerie lors de la simulation ainsi que l’environnement extérieur de la colonie.
- Affichage des différents rôles qu'ont les fourmis dans la colonie.
- Affichage des différents événement qui arrive lors de la journée dans un petit encadré. Par exemple les naissances, les morts, l'augmentation de la nourriture,...
- Sauvegarde/chargement d'une progression.

# 6. Contraintes:
Le programme sera fait en Python car on considère ce langage comme le plus approprié pour ce type de projet.

# 7. Gestion du projet:
L'équipe de développement prévoit de se réunir une fois par semaine pour discuter de l'avancement du projet.
## Dates clés:
- Le MVP sera réalisé et présenté pour la semaine du 6 novembre.
- Les spécifications seront remises pour la semaine du 20 novembre.
- Une version finie et fonctionnelle sera présentée la semaine du 27 novembre.
- Le développement se terminera à la fin du semestre en décembre.

# 8. Produit minimum viable, à développer en premier:
Pour la première itération de notre programme, nous allons faire en sorte de pouvoir créer une simulation simple d'une colonie de fourmis. La simulation prend comme paramètre la quantité de nourriture initiale et les caractéristiques de ces fourmis (consommation de nourriture, temps de croissance, etc). Une fois lancée, elle affiche le nombre d'œufs, de larves et de fourmis adultes de la colonie à chaque pas de temps. La vitesse du temps sera réglable, il sera possible d'accélérer le temps ou de le laisser à une vitesse normale.