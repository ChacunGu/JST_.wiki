# JST_

![Logo JST_](https://i.imgur.com/tZ05aY3.png)

## Auteurs
Chacun Guillaume et Donzé Célien, INF3dlm-a

## Idée de base et inspiration
JavaScript Terminal est un projet consistant à l'implémentation d'un terminal Linux dans un navigateur Web. Il s'inspire grandement de [JSLinux](https://bellard.org/jslinux/). Ce projet est réalisé en HTML5, JavaScript et CSS3. De ce fait, JST_ est facilement déployable et utilisable sur toutes les plateformes.

Notre implémentation est très orientée sur la gestion de fichiers à l'aide de commandes "basiques" d'un terminal Linux. Un système simple de gestion d'utilisateurs est aussi disponible.

## Fonctionnalités principales
Comme mentionné ci-dessus, notre implémentation est orienté gestion de fichiers. Pour ce faire, les commandes essentielles à implémenter servent à naviguer dans l'arborescence de fichiers, créer/supprimer/renommer de nouveaux fichiers. Des méthodes permettant leur affichage, leur modification, la gestion de leurs droits, etc.


JST_ comprend ainsi la gestion d'un système de fichier ainsi que la gestion d'utilisateurs et de droits.

## Commandes principales
### Navigation dans l'arborescence
#### ls [chemin] (simple ou verbeux)
Affiche le contenu du répertoire courant.
#### cd [chemin]
Change le répertoire courant.
#### pwd
Affiche le chemin du répertoire courant.
#### echo [texte]
Affiche le texte fourni en paramètre.
#### clear
Vide le terminal.
#### date
Affiche la date et l'heure actuelle.
#### man [command] ou [command] -?
Affiche l'aide d'une commande.

### Gestion des utilisateurs
#### useradd [nom] [mot de passe]
Créé un nouvel utilisateur.
#### passwd
Modifie le mot de passe de l'utilisateur actuel.
#### su
Change l'utilisateur actuel.

### Gestion de fichiers
#### touch
Créé un nouveau fichier vide ou modifie la dernière date de modification.
#### mkdir
Créé un nouveau répertoire.
#### rm
Supprime un fichier.
#### rmdir
Supprime un répertoire.
#### cat
Concatène et affiche le contenu de fichiers.
#### edit (vi très simple)
Éditeur simplifié permettant de modifier le contenu d'un fichier.
#### chmod
Change les droits d'un utilisateur sur un fichier.
#### chown
Change le propriétaire d'un fichier.
#### mv _source_ _destination_
Déplace un fichier d'un emplacement source à une autre destination.
#### cp _source_ _destination_
Copie un fichier d'un emplacement source à une autre destination.
#### head [nombre de lignes]
Affiche les 5 premières lignes d'un fichier ou le nombre de ligne passé en paramètre.
#### tail [nombre de lignes]
Affiche les 5 dernières lignes d'un fichier ou le nombre de ligne passé en paramètre.


## Idée supplémentaire
Si le temps le permet, JST_ pourrait permettre à un utilisateur d'exécuter le contenu d'un fichier. Ce dernier serait une suite de commandes simples exécutées ligne par ligne.

## Date de rendu
Ce projet est à rendre pour le 3 mai 2019.