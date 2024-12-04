# Listes des APIs du projet

## /message

### GET
Retourne la liste des messages, c'est à dire l'id et le contenu du message ainsi que l'id de l'envoyeur pour chacun d'entre eux.

### POST
Permet d'enregistrer un nouveau message dans la table Message. Elle prend en paramètres l'id de l'envoyeur ainsi que le contenu du message. Elle renvoie l'objet nouvellement créé (et enregistré).

### PUT
Permet de modifier le contenu d'un message dans la table Message. Elle prend en paramètres l'id du message à modifier ainsi que le nouveau contenu de celui-ci.

## /user

### POST
Permet de créer un nouvel utilisateur dans la table User. Elle prend en paramètre le nom de l'utilisateur. Si ce nom est déjà présent dans la base de données, elle ne fait que renvoyer les données liées à cette utilisateur (id et nom d'utilisateur). Sinon, un nouvel utilisateur est créé et ces données sont renvoyées. 