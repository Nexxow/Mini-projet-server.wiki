Planificateur de lecture de livre. Prendre un livre et l’avoir sur son trello personnel dans différentes catégories.

Du coté services : On aura besoin de https://developers.google.com/books/docs/overview  et https://trello.readme.io/docs/api-introduction , la méthode principale serait de prendre un livre en entrée la colonne visée sous trello. On transforme l’objet livre en carte trello. Puis on l’ajoute à la colonne visée. Par exemple, à lire, à acheter, en cours de lecture … De plus, on a besoin d’un compte (contenant un token trello) en entrée pour chaque utilisateur.
Il y a donc aussi une présence d’un compte lié à ce token, donc il y aura une fonction de login et une fonction de création de compte. Celui-ci permettra d’avoir comme méthode de retrouver l’historique des ajouts de livres sous trello pour un utilisateur donné.

