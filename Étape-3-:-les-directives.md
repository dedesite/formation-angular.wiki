# Les directives

Avant de commencer, commitez votre travail sur la branche `step-2-service`, puis mettez vous sur la branche `step-3-directive` via :

`git checkout step-3-directive`

C'est bien de pouvoir écouter le son des phonèmes en cliquant dessus mais c'est tout de même mieux si on peut les déplacer pour trouver des mots !

Dans cette étape, nous allons créer des _directives_ angular pour rendre un élément DOM `draggable` ou `dropable`.

## DraggableDirective

Nous allons commencé par créer la directive `appDragable` qui nous permettra de rendre un élément `draggable`.

Pour cela, utilisons encore une fois `ng-cli` : 

`ng g directive --flat=true --spec=false draggable`

Afin de mieux s'organiser, nous déplacerons le fichier `draggable.directive.ts` dans un dossier `dnd` que nous allons créer dans `src/app`.

Modifiez le fichier `app.module.ts` en conséquence.

### Imports

Nous devons pouvoir passer des données à notre élément draggable, il nous faudra donc importer la classe `Input`.

Afin d'ajouter la propriété `draggable` sur l'élément DOM, nous allons avoir besoin de la classe `ElementRef`.

Et finalement, pour écouter sur les différents événements de l'élément, nous utiliseront la classe `HostListener`.

Ces trois classes se trouvent dans `@angular/core`, ajoutez-les aux imports du fichier `draggable.directive.ts`.

### Champs input

Afin de pouvoir passer les données de la vue à la directive, nous devons déclarer un champs `@Input`.

Créer donc un champs `@Input` appelé `data` de type `any`.

### Injection des dépendances

Injecter, via la création d'une variable privée nommée `el` de type `ElementRef`, l'instance qui pointe vers l'élément DOM lié à la directive.

Ensuite, dans le `constructor`, mettez la propriété `draggable` de l'élément natif à `true` de la sorte : 

```ts
this.el.nativeElement.draggable = "true";
```

### Gestion des événements

#### `dragstart`

Via le décorateur `@HostListener` déclaré une fonction qui écoute sur l'événement `dragstart`. 

Attention, cette fonction à besoin de l'événement DOM natif, il faut donc le préciser dans la directive comme cela : 

```ts
@HostListener("nomdelevenement", ["$event"]) onNomDeLevenement(e) { 
  // Contenu
}
```

Il faut encoder les données en JSON lors du démarrage du drag, on rajoute aussi une classe css `drag-src`.
Voici le contenu de la fonction : 

```ts
this.el.nativeElement.classList.add("drag-src");
e.dataTransfer.effectAllowed = "move";
e.dataTransfer.setData("text", JSON.stringify(this.data));
```
A ce stade, vous devriez déjà pouvoir utiliser votre directive.

Pour tester, modifiez le fichier `board-grapheme.component.html` pour le transformer en `draggable`.
Rajouter l'appel à la directive dans les propriétés du `div` : 

```ts
appDraggable [data]="grapheme"
```

Testez votre application, les graphèmes de l'alphabet devrait être déplaçables !

### `dragend`

Rajoutez maintenant un listener sur l'événement `dragend`, lui aussi a besoin de l'événement natif.

Voici son contenu : 

```ts
e.preventDefault();
this.el.nativeElement.classList.remove("drag-src");
```

## DroppableDirective

