# Introduction
Le framework River est un framework MVC permettant de développer rapidement des interfaces clients basées sur React et ECMAScript 6.

Le projet est basé sur l'architecture Flux et utilise React pour les composants visuels. Le framework River propose une implémentation de Flux en proposant une gestion automatique des événements.

Il est recommandé de connaître React et Flux avant de continuer.

#  Premiers pas 
Le projet est configuré pour transpiler tous les fichiers écrits en ECMAScript 6 en Javascript pour qu'ils soient compréhensible par le navigateur (ECMAScript 6 n'est pas à ce jour supporté par les navigateurs actuels).

Pour compiler l'application, il suffit d'exécuter la commande:
```
gulp build
```

Cette phase de build produit un dossier `build` contenant toutes les ressources de l'application, notamment le fichier `app.js` qui est importé par le fichier `index.html`.

Remarques:
- Les options de configuration de la phase de build sont définies dans le fichier `gulpfile.js`.
- Pour avoir une version compressée de l'application, faire:
```
gulp compress
```


