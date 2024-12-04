# Schéma de la base de donnée 
<details>
<summary>How do I dropdown?</summary>
<br>
This is how you dropdown.
</details>
![](https://i.goopics.net/6lk5iv.png)

Les clés primaires de chaque table ainsi que la colonne created_at sont généré automatiquement (sur base de la date du jours pour created_at). Le valeur de deleted est false par défaut, si l'API PUT /message/delete est appelé (avec en paramètres l'id du message à supprimer), alors il sera mit à true. Le valeur de modified_at est nulle par défaut, met est mit à la date du jours quand l'API PUT /message est appelé. 

# Schéma avec la table Like
![](https://i.goopics.net/kh84uu.png)