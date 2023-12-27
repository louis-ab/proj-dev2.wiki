Nos spécifications :
### Louis : 
* Sauvegarde.sauve

        sauvegarde l'état de la colonie et du temps dans un fichier json
        PRE : -
        POST : l'état est sauvegardé dans un fichier JSON.
        RAISES : IOError si le fichier ne peut pas être ouvert/créé en lecture.
* Sauvegarde.charge

        Charge une simulation depuis un fichier de sauvegarde
        PRE : -
        POST : notre_colonie et temps sont la colonie et le temps sauvegardée dans le fichier
        RAISES : - FileNotFoundError si le fichier indiqué par self.path n'existe pas,
                 - IOError si il ne peut pas être lu.
* Sauvegarde.sauve_interface

        sauvegarde l'état de la colonie et du temps dans un fichier json depuis l'interface.
        PRE : -
        POST : l'état est sauvegardé dans un fichier JSON.
        RAISES : IOError si le fichier ne peut pas être ouvert/créé en lecture.
* Sauvegarde.charge_interface

        Charge une simulation depuis un fichier de sauvegarde dans l'interface.
        PRE : -
        POST : notre_colonie et temps sont la colonie et le temps sauvegardée dans le fichier
        RAISES : - FileNotFoundError si le fichier indiqué par self.path n'existe pas,
                 - IOError si il ne peut pas être lu.
* Reine.pond

        Pond un/des œuf(s) et les renvoie.
        PRE : -
        POST : Renvoie une liste contenant un nombre aléatoire d'objets Fourmi qui sont des oeufs/
        Louis
* Fourmi.jour

        Simule la fourmi pendant un jour.
        PRE : nourriture est 1 ou 0.
        POST : si le stade n'est pas mort, self.age est augmenté de 1
               si la fourmi atteint certains ages elle passe au stade suivant
               si elle ne reçoit pas de nourriture alors qu'elle en a besoin elle meurt
* Colonie.stats

        Renvoie le nombre de fourmis de chaque type et la nourriture.
        PRE : -
        POST : Renvoie dans un tuple si la reine est vivante, le nombre de fourmi,
               d'œufs et de larves, et la quantité de nourriture de la colonie

### Patrycja : 
* Temps.affichage

        calcule l'heure actuelle et le jour actuel

        PRÉ:-
        POST : retourne une chaîne de caractère avec le numéro du jour et l’heure actuelle

* Temps.update

        ajoute 1 minute à chaque lancement de la fonction
        PRÉ:-
        POST: affiche l’heure et le temps actue dans l'interface graphique,
              augmente le temps de 1 minute,
              exécute la simulation, modifie le nombre de fourmis et de nouriture de la colonie
        
* Temps.jour_suivant

        passe 1 jour dans la simulation
        PRÉ:-
        POST: affiche l'heure et le jour actuel dans l'interface graphique,
              permet d'avancer la simulation de 1 jour,
              exécute la simulation, modifie le nombre de fourmis et de nouriture de la colonie

* Temps.passer_deux_jours

        passe 2 jours dans la simulation
        PRÉ: -
        POST: permet d'avancer la simulation de 2 jour,
              exécute la simulation sur 2 jours, modifie le nombre de fourmis et de nouriture de la colonie
    
* demarre

        création de la colonie
        PRE: nourriture_texte et fourmi_texte contiennent un nombre entier
        POST: création de la colonie avec les paramètres entré par l'utilisateur(nombre de fourmis et quantité de nourriture),
              lancement de la simulation,
              retire dans l'interface graphique les champs pour entrer la nouriture et le nombre de fourmis initials

### Thierry : 
* update_temps

        met à jour les données de temps

        PRE: le jour de l'objet Temps qui est un entier retourné sous forme de chaine,
             l'heure de l'objet Temps qui est un entier retourné sous forme de chaine,
             et la vitesse de l'objet Temps qui est un entier
        POST: modifie le jour et l'heure.
              modifie dans l'interface graphique :
              - la configuration de l'heure qui affiche l'heure dans la simulation
              - la configuration du jour qui affiche le nombre de jour passé dans la simulation
              - la vitesse de l'heure qui tourne dans la simulation.

* update_fourmis

        met à jour les stats de la colonie

        PRE: les différents type de fourmis de l'objet Colonie qui sont des entiers,
             le total de nourriture de l'objet Colonie qui est un entier,
             et des images de la variable CheminsImages qui est une liste.
        POST: modifie le nombre des différents types de fourmis et le total de nourriture dans l'objet Colonie.
              modifie dans l'interface graphique :
              - la configuration de reine si la reine est egal à 0,
              - la couleur de la configuration de nourriture si la quantité de nourriture est egal à 0,
              - l'image qui est affiché selon la configuration de la ligne qui affiche le nombre de fourmis dans la colonie,
              - la configuration d'oeuf qui affiche sous forme de chaine du nombre d'oeufs dans la colonie,
              - la configuration de larves qui affiche sous forme de chaine du nombres de larves dans la colonie,
              - la configuration de fourmis qui affiche sous forme de chaine du nombre de fourmis dans la colonie,
              - la configuration de nourriture qui affiche sous forme de chaine la quantité de nourriture dans la colonie.

* evenements_aleatoires

        générer un evenement aleatoire

        PRE: la taille de la colonie de l'objet Colonie qui est un entier,
             une liste des événements aléatoire de l'objet Colonie qui est une liste,
             le poids des évènements aléatoire de l'objet Colonie qui est une liste,
             le total de nourriture de l'objet Colonie qui est un entier
             et le type de chaque fourmis de la liste des fourmis de l'objet Colonie qui est une liste.
        POST: si la taille de la colonie de l'objet Colonie est supérieur à 1000, on génère un évènement aléatoire.
              - si l'évènement générer ne fait pas de mort, on renvoie un message qui dit de combien la colonie a augmenté
              et on modifie la taille de la colonie ou de combien de nourriture bonus a été trouver et on modifie le total
              de nourriture de l'objet Colonie.
              - si l'évènement génèrer fais des morts, on renvoie un message qui dit le nombre de fourmis mortes et qui
              modifie la taille de la colonie de l'objet Colonie.
              - si le total de nourriture est de 0, on renvoie un message qui indique qu'il n'y a plus de nourriture
              - Chaque jour, on va affichez le message de l'événement générer aléatoirement dans la configuration
              de evenements_de_la_journee de l'interface graphique

* nourriture_rapporter

        augmentation de la nourriture

        PRE: la taille de la colonie de l'objet Colonie qui est un entier,
             le type de chaque fourmis de la liste des fourmis de l'objet Colonie qui est une liste
             et la quantité de nourriture de l'objet Colonie qui est un entier.
        POST: si la taille de la colonie de l'objet Colonie est d'au moins 1 et que son stade est 'adulte',
              on modifie le quantité de nourriture de l'objet Colonie qui est rapporté chaque jour et
              qui est de 1 ou 2 nourritures par fourmis adulte.

* update_naissance__deces

        met à jour le nombre de naissance et de décès

        PRE: colonie est un Objet Colonie qui possède les variables naissances et morts qui sont des entiers.
        POST: si il n'y a aucune naissance et aucun décès, un message précis est envoyé
              - chaque jour, on renvoie un message qui affiche le nombre de naissance et le nombre de mort naturelle dans la
              colonie.
              - ce message s'affiche dans la configuration de naissance_morts_de_la_journee dans l'interface graphique.

## Fichier : 
https://github.com/louis-ab/proj-dev2/blob/main/simulation_fourmi.py