# ProjetDB_Maurey_Dalexis
Base de données Projet
## Notre fichier Looping

Notre MCD se trouve dans [`MCD_CTF.loo`](MCD_CTF.loo). Pour le voir ou le modifier, il faut ouvrir ce fichier avec Looping, depuis **Fichier > Ouvrir**. Le modèle contient 9 entités et 14 associations avec leurs cardinalités.

## Nos choix de modélisation

- On a regroupé les informations communes dans l'entité **Participant** et ajouté un attribut `role` pour distinguer les joueurs des organisateurs. Un participant a un seul rôle : `Joueur` ou `Organisateur`. Les règles précisent quelles actions chaque rôle peut faire.
- On a créé l'entité **Appartenance** pour garder les dates d'arrivée et de départ d'un joueur dans une équipe. Cela permet de conserver l'historique et de retrouver l'équipe d'un joueur au moment où il a envoyé une soumission.
- On a utilisé l'entité **Inscription** pour relier une équipe à un événement. On y retrouve la date d'inscription et, si l'équipe est disqualifiée, la date et le motif. Une même équipe ne peut s'inscrire qu'une fois au même événement.
- On a représenté chaque **Soumission** comme une entité, car un joueur peut essayer plusieurs fois la même épreuve. Pour chaque essai, on garde la date, le flag proposé et le résultat.
- L'association **Déblocage** relie une équipe à un indice et contient la date du déblocage. Une équipe ne peut pas débloquer deux fois le même indice.
- Chaque épreuve est liée à un domaine. Le nom d'un domaine est unique.
- On ne stocke pas le score ni le classement : on pourra les calculer à partir des épreuves réussies et des indices débloqués. Cela évite de garder des valeurs qui pourraient ne plus correspondre aux soumissions.

## Pourquoi le modèle respecte la 3FN

On a séparé les informations qui concernent des objets différents. Par exemple, les informations d'un domaine sont enregistrées une seule fois dans **Domaine**, au lieu d'être répétées pour chaque épreuve. De la même façon, les informations d'un participant ne sont pas recopiées dans ses soumissions.

Dans chaque entité ou association, les autres informations dépendent de son identifiant. Le score et le classement sont calculés plutôt qu'enregistrés. Ces choix limitent les répétitions et les erreurs quand les données sont modifiées.

## Règles à respecter

- Le pseudo, l'adresse e-mail, le nom d'équipe et le nom de domaine doivent être uniques. On ne garde pas le mot de passe en clair : seule son empreinte est enregistrée. Le flag de chaque épreuve est lui aussi stocké sous forme d'empreinte.
- Le rôle d'un participant est `Joueur` ou `Organisateur`. Les joueurs créent et rejoignent les équipes. Les organisateurs créent les événements et les épreuves, et peuvent disqualifier une équipe.
- Le joueur qui crée une équipe en devient le capitaine et doit en faire partie. Une équipe compte entre 1 et 5 joueurs actifs. Un joueur ne peut appartenir qu'à une seule équipe à la fois.
- Chaque épreuve appartient à un événement, et chaque événement doit proposer au moins une épreuve. La difficulté d'une épreuve est `facile`, `moyen` ou `difficile`.
- Un joueur ne peut envoyer une soumission que pour une épreuve de l'événement auquel son équipe est inscrite, pendant la durée de l'événement. L'équipe ne doit pas avoir été disqualifiée.
- Les points d'une épreuve ne sont comptés qu'une fois pour l'équipe, même si plusieurs de ses membres la réussissent. Le score correspond aux points gagnés moins le coût des indices débloqués. En cas d'égalité, l'équipe qui a atteint son score en premier est mieux classée.

Certaines règles dépendent de plusieurs éléments du modèle, comme le nombre de joueurs actifs dans une équipe ou le fait qu'une soumission corresponde bien à un événement en cours. On devra les vérifier avec des contraintes ou dans le programme lors de la suite du projet.
