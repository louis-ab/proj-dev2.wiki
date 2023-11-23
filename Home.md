# 1. Présentation du contexte de la problématique:
## 1.1 Client:
Martin Fourmiz, chercheur au musée d'histoire naturelle qui a fait des études d'entomologie et qui adorait passer son temps à observer les insectes dans son jardin. Il est un spécialiste des fourmis.
## 1.2 Besoin
Il aimerait une application qui permettrais de simuler différentes situations dans une fourmilière en y mettant différents paramètre et voir combien de temps la survie va durer.

# 2. Partie Prenante au projet
## 2.1 Client
Martin Fourmiz.
## 2.2 Prestataires
EPHEC-TI groupe 2TL2-5 composé de Thierry Laloux, Patrycja Drewnoska et Louis Abraham représentés par Mr Dubruille.

# 3. Objectif du projet:
Développer un programme qui permettra à Martin Fourmiz de simuler différents aspects d’une colonie de fourmis. Le résultat lui permettra d’observer l’évolution de la colonie à travers le temps et de voir comment elle s’adapte ou non à différentes conditions.

Le programme permettra à l'utilisateur de modifier différents paramètres de la colonie, tels que la taille de la colonie, la quantité de nourriture de départ, le climat dans lequel on se trouve, si il y a une reine ou non,... Le programme sera ainsi capable de jouer différents scénarios en fonction des paramètres de départ. On pourra ainsi voir quels impacts sur la colonie de fourmis ont certains facteurs.

Il sera possible d'accélérer la vitesse du temps afin que la simulation soit plus rapide.

# 4. Profil concerné:
Martin Fourmiz est entomologiste. Il aimerait donc une simulation réaliste qui lui serve dans son travail. Il sera l'unique utilisateur du programme.

# 5. Fonctionnalités:
    - L'utilisateur va pouvoir entrer des paramètres de base : la taille de la colonie, la quantité de nourriture, la race des fourmis (fourmis rouges, noires ou rousses), et le climat dans lequel la simulation aura lieu.
    - Il y aura la possibilité d'accélérer la vitesse du temps (vitesse normale, accélérée ou très accélérée) afin que la simulation soit réalisée plus rapidement ainsi que de passer au jour suivant si on le souhaite.
    - Apparition d'éléments aléatoires lors de la simulation : fourmis qui se perdent ou attaque de fourmis ennemies/araignée/humain/oiseau/lézard.
    - Une interface graphique qui permet de voir la construction des galeries lors de la simulation ainsi que l’environnement extérieur de la colonie.
    - Affichage des différents rôles qu'ont les fourmis dans la colonie et du nombre d'œufs, larves et fourmis adultes.
    - Affichage des différents événements qui arrivent lors de la journée dans un petit encadré : les naissances, les morts, l'augmentation de la nourriture, les événements aléatoires.
    - L'utilisateur a la possibilité d'introduire un nouveau élément aléatoire à la simulation, et il peut définir la fréquence à laquelle cet événement peut apparaître lors de la simulation.
    - Sauvegarde/chargement d'une progression.

# 6. Contraintes:
Le programme sera fait en Python car on considère ce langage comme le plus approprié pour ce type de projet.

# 7. Gestion du projet:
Le coût total est de 40'000€.

L'équipe de développement prévoit de se réunir une fois par semaine pour discuter de l'avancement du projet.
## Dates clés:
- Le MVP sera réalisé et présenté pour la semaine du 6 novembre.
- Les spécifications seront remises pour la semaine du 20 novembre.
- Une version finie et fonctionnelle sera présentée la semaine du 27 novembre.
- Le développement se terminera à la fin du semestre en décembre.

# 8. Produit minimum viable, à développer en premier:
Pour la première itération de notre programme, nous allons faire en sorte de pouvoir créer une simulation simple d'une colonie de fourmis. La simulation n'a pas de paramètre. Elle démarre avec une certaine quantité de nourriture, fourmis adultes, d'œufs et de larves. Une fois lancée, elle affiche le nombre de fourmis de chaque type dans la colonie à chaque pas de temps.