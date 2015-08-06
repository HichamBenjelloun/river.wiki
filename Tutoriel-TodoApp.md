# Créer une TodoApp

Ce tutoriel est consacré à la création d'une application Todo simple. Il s'agit d'ajouter des éléments à une liste et de les marquer comme *fait*.

Les étapes de la création de cette application sont les suivantes:

- Création des constantes permettant de définir les nom des actions correspondant à une action provenant de la vue (par exemple, la création d'un nouvel item) ou du serveur (par exemple, la réception de données du serveur).
- Création des actions. Chacune des action va répartir des données sur les store *via* le Dispatcher.
- Création de la source des Todo. Permet de récupérer les données à partir d'une API. Dans le cadre de cet exemple, on se contentera de retourner des données statiques.
- Création des stores, permettant de gérer les données locales et d'envoyer des notifications de changement.
