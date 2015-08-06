# Créer une TodoApp

Ce tutoriel est consacré à la création d'une application Todo simple. Il s'agit d'ajouter des éléments à une liste et de les marquer comme *fait*.

Les étapes de la création de cette application sont les suivantes:

1. Création des constantes permettant de définir les nom des actions correspondant à une action provenant de la vue (par exemple, la création d'un nouvel item) ou du serveur (par exemple, la réception de données du serveur).
2. Création des actions. Chacune des action va répartir des données sur les store *via* le Dispatcher.
3. Création de la source des Todo. Permet de récupérer les données à partir d'une API. Dans le cadre de cet exemple, on se contentera de retourner des données statiques.
4. Création des stores, permettant de gérer les données locales et d'envoyer des notifications de changement.

## Étape 1: définition des constantes

Créez un fichier `TodoConstants` dans le dossier `constants`. Le but de ve fichier est de définir les noms des actions seveur/vue dont on pourrait avoir besoin.

```
import keyMirror from 'react/lib/keyMirror';

export default keyMirror({
    TODO_RECEIVE_DATA: null,
    TODO_CREATE: null,
    TODO_DESTROY: null,
    TODO_TOGGLE: null
});
```

Dans cet exemple, on a une action `TODO_RECEIVE_DATA` décrivant la réception par le store des données de l'application et trois actions `TODO_CREATE`, `TODO_DESTROY`, `TODO_TOGGLE` permettant respectivement de créer, supprimer et marquer un item comme fait.

## Étape 2: création des actions
Dans cette étape, on définit des actions, i.e des méthodes permettant de répartir des données. Créez un fichier `TodoActions` dans le dossier actions.

```

import Dispatcher from '../core/dispatcher/Dispatcher'
import TodoConstants from '../constants/TodoConstants';

export default {
    // [...]

    create(text) {
        Dispatcher.handleViewAction({
            actionType: TodoConstants.TODO_CREATE,
            text: text
        });
    },

   // [...]
}
```

- On utilise la méthode handleViewAction du Dispatcher pour signifier au Dispatcher que l'action provient de la vue.
- On précise le type de l'action dans le champs `actionType`. Ce champs doit prendre une valeur définie dans le fichier `TodoConstants`.

Maintenant que l'on a définit une action, on pourra l'utiliser là où c'est nécessaire. Pour lancer une action demandant de créer un item avec le texte `Hello, World.`, il suffira de faire:

```
TodoActions.create('Hello, World.');
```

Attention, au point actuel, cela ne permet pas de créer un item. Il faudra encore définir la façon de gérer cette action dans le store `TodoStore`.


 
