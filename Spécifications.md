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
        POST: retourne la fonction affiche() avec l’heure et le temps actuel
* Temps.jour_suivant

        passe 1 jour dans la simulation
        PRÉ:-
        POST: retourne la fonction affiche() avec l’heure et le temps actuel
* Temps.passer_deux_jours

        passe 2 jours dans la simulation
        PRÉ:-
        POST: retourne la fonction affiche() avec l’heure et le temps actuel
* demarre

        création de la colonie
        PRE: nombre entier entré par l'utilisateur dans l'interface graphique
        POST: création de la colonie et lancement de la simulation

### Thierry : 
* update_temps

        met à jour les données de temps

        PRE: le jour et l'heure
        POST: modifie dans l'interface le jour et l'heure
* update_fourmis

        met à jour les stats de la colonie

        PRE: les stats de la colonie et des images
        POST: modifie dans l'interface l'image,
              la reine, le nombre de fourmis,d'oeuf et de larves et la quantité de nourriture
* evenements_aleatoires

        générer un evenement aleatoire

        PRE: une liste des événements possibles
        POST: renvoie une variable qui contient une chaîne de caractère affichant un évènement aléatoire
                qui modifie la taille de la colonie ou la quantité de nourriture chaque jour.
* nourriture_rapporter

        augmentation de la nourriture

        PRE: la taille et la quantité de nourriture de la colonie
        POST: modifie la quantité de nourriture chaque jour
* update_naissance__deces

        met à jour le nombre de naissance et de décès

        PRE: des variables qui comptent les morts et les naissances de la colonie
        POST: renvoie une variable contenant une chaîne de caractères
              qui affiche le nombre de naissance et de décès chaque jour.

## Fichier : 
https://github.com/louis-ab/proj-dev2/blob/main/simulation_fourmi.py