## Consigne

Une fois votre application Angular créée et fonctionnelle, nous pouvons commencer à coder notre dictée Montessori.

Mettez vous sur la branche `step-1-component` et faites `ng serve`.

Vous voici avec une première maquette d'interface purement Html/Css.

Pour l'instant tout se trouve dans le fichier `src/app/app.component.html` et il y a beaucoup de répétition dans le code Html.

Le but de cet exercice est de découper notre interface en plusieurs composants (appelés `Component` dans l'univers Angular) réutilisables.

Tâchez de créer les composants tel qu'indiqué sur ce schéma : 
![découpe en composant](https://raw.githubusercontent.com/dedesite/formation-angular/step-1-component/docs/img/decoupe_component.png)

## Création d'un composant

Pour créer un nouveau composant, rien de plus simple, vous pouvez utiliser `angular-cli` ou créer les fichiers manuellement.
Nous allons utiliser `angular-cli`, exemple, pour créer un composant `dictation` qui va être notre composant principal pour cette interface, on va faire : 
`ng g component --spec=false --prefix=false dictation`

`spec=false` permet de préciser que l'on ne souhaite pas de fichier de tests unitaires et `prefix=false` précise que l'on ne souhaite pas de préfix dans nos noms de class et dans les noms de composants html créés.

Ensuite, vous n'avez plus qu'à déplacer le code html de `src/app/app.component.html` spécifique au composant et le mettre dans le fichier html du composant.

Faites pareil pour le css.

