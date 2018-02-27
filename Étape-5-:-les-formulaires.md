Avant de commencer, commitez votre travail sur la branche `step-4-routing`, puis mettez vous sur la branche `step-5-forms` via :

`git checkout step-5-forms`

# Les formulaires

Toute application utilise des formulaires.

Angular propose plusieurs types de formulaires mais nous n'allons en utiliser qu'un pour cette étape à savoir les [template driven forms](https://angular.io/guide/forms).

Nous voulons pouvoir créer des enfants dans l'application, préciser leur nom ainsi que leur niveau.

Nous allons aussi créer un champs de formulaire personnalisé pour le sélecteur de niveau.

## Mise en place du serveur

Afin d'être dans un contexte plus réaliste, j'ai créer une petite API REST écrite en node.js qui gère la création, édition, suppression d'enfants, ainsi que la gestion des configurations que vous verrez si vous avez du temps.

C'est un serveur de test qui stocke tout en mémoire, à chaque fois que vous le relancer toutes les données sont perdues.

Vous pouvez télécharger sa dernière version [ici](https://raw.githubusercontent.com/dedesite/formation-angular/step-6/server.js), vous n'avez qu'à mettre ce fichier à la racine du projet.

Ce serveur doit être lancé dans un autre processus à part via la commande : 
`node server.js`

Comme il est ouvert sur un port différent, il faut créer un fichier `proxy.conf.json` que vous mettrez aussi à la racine du projet qui contient la config suivante : 
```json
{
  "/api": {
    "target": "http://localhost:3000",
    "secure": false
  }
}
```

Ensuite, pour dire à angular que vous souhaitez utiliser cette configuration, vous devez passer un argument à votre commande `ng serve` : 
`ng serve --proxy-config proxy.conf.json`

Vous devriez maintenant pouvoir appeler votre api depuis le navigateur, faites un test en allant sur : 
`localhost:4200/api/children/`