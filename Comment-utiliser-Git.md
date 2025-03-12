# Git

## Git branch

### Comment créer une branche avec Git depuis le terminal ?

Pour créer une branche depuis le terminal, il suffit de faire la commande ``git branch <nom_de_la_branche>`` (``<nom_de_la_branche>`` est remplacé par le nom de votre branche). La branche sera alors créée dans votre répertoire local.

Si vous voulez vérifier que la branche a bien été créée, il suffit de faire la commande ``git branch``.


### Comment ajouter la branche à la remote repository (Github) ?

Pour ajouter la branche précédemment créée dans la remote repository, il faut tout d'abord se trouver dans la dite branche avec la commande ``git switch <nom_de_la_branche_désirée>``. Pour vérifier que vous êtes dans la bonne branche, la commande : ``git branch`` affiche la branche actuelle avec un ``*`` suivi du nom de la branche, le tout écrit en vert.

Une fois dans la bonne branche, réaliser les modifications au fichier désiré et ensuite faire un commit avec ``git add ``, ``git commit -m "<message_du_commit>"`` et ensuite un ``git push -u <nom_du_remote> <nom_de_la_branche_dans_laquelle_push>`` (``<nom_du_remote>`` est par exemple ``origin`` et ``<nom_de_la_branche_laquelle_push>`` est par exemple : ``develop``).

Ensuite, normalement, si vous allez vérifier dans GitHub, la branche a été créée avec les modifications appliquées.

### Comment supprimer une branche de la repository local ?

Pour supprimer une branche de la repository local, il faut d'abord changer de repository avec ``git switch <une_autre_branche>`` ensuite employer la commande ``git branch -d <nom_de_la_branche_a_supprimer>`` (``-d`` peut être remplacer par ``--delete``).

Pour vérifier si la branche a été supprimée, faites un ``git branch``, la branche devrait avoir disparu de la liste.

### Comment suprimer une branche de la remote repository (Github) ?

Pour supprimer une branche sur la remote repository, il faut utiliser la commande ``git push -d <nom_du_remote> <nom_de_la_branche_a_supprimée>``. Pour vérifier que celle-ci a bel et bien été supprimée, il suffit d'aller voir dans la remote repository (Github).