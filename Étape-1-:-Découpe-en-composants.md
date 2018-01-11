## Consigne

Une fois votre application Angular créée et fonctionnelle, nous pouvons commencer à coder notre dictée Montessori.

Mettez vous sur la branche `step-1-component` et faites `ng serve`.

Vous voici avec une première maquette d'interface purement Html/Css.

Pour l'instant tout se trouve dans le fichier `src/app/app.component.html` et il y a beaucoup de répétition dans le code Html.

Le but de cet exercice est de découper notre interface en plusieurs composants (appelés `Component` dans l'univers Angular) réutilisables.

Vous pouvez vous baser sur ce schéma pour déterminer le nom des composants et comment les découper : 

**typo : ce n'est pas bord-grapheme mais board-grapheme** 
![découpe en composant](https://raw.githubusercontent.com/dedesite/formation-angular/step-1-component/docs/img/decoupe_component.png)

## Mes premiers composants

Pour créer un nouveau composant, rien de plus simple, vous pouvez utiliser `angular-cli` ou créer les fichiers manuellement.
Pour l'exercice nous allons utiliser `angular-cli` qui fait une partie du travail à notre place.

Afin de vous aider à démarrer, voici le détail de la création des deux premiers composants, à vous de faire le reste en autonomie. Bien sûr, l'entraide entre stagiaires est la bienvenue et je suis là pour répondre aux questions.

### Composant principal : Dictation

Pour l'instant, l'application n'a qu'un seul composant et il s'agit de `AppComponent`. Par convention, c'est le nom donné au composant qui contient les autres composants de l'application.

Notre application ne va pas avoir qu'un seul écran, il convient donc de déplacer l'interface de dictée (_dication_ en anglais) dans un composant à part.

Créons ce composant à l'aide d'`angular-cli` : 

`ng g component --spec=false --prefix=false dictation`

_Note: `spec=false` permet de préciser que l'on ne souhaite pas de fichier de tests unitaires et `prefix=false` précise que l'on ne souhaite pas de préfixe dans le nom de l'attribut html de notre composant._

Un dossier `dictation` a été créé dans `src/app` avec : 
  * Un fichier `dictation.component.ts` qui contiendra la classe TypeScript de notre composant
  * Un fichier `dictation.component.html` qui contient le _template html_ du composant (la vue)
  * Un fichier `dictation.component.css` qui contiendra les éventuelles classes CSS propres aux composants.

Le fichier `src/app/app.module.ts` a aussi été modifié pour permettre l'utilisation du composant `<dictation>` dans les templates de notre application.

Pour l'instant, le composant `DictationComponent` va contenir tout ce que le composant `AppComponent` contenait.

Il suffit donc de prendre le code de `app.component.html`, `app.component.css` et de le déplacé dans les fichiers de `dictation`.

Il ne vous reste plus qu'à modifier `app.component.html` et le tour est joué !

```html
<!-- Code à mettre an app.component.html -->
<dictation></dictation>
```

### Un autre composant simple : `icon-button`

On aimerait mettre dans un composant à part, le code suivant qui est utilisé plusieurs fois dans `src/app/app.component.html` avec des classes d’icône différentes et parfois du texte :  

```html
<!-- du code avant -->
  <button class="btn btn-primary btn-sm"><span class="oi oi-random"></span></button>
<!-- du code après -->
```
Nous allons appelé ce composant `icon-button`.

On va d'abord le créer avec `angular-cli` : 

`ng g component --spec=false --prefix=false icon-button`

On déplace ensuite le code du `button` dans le fichier `icon-button/icon-button.component.html` en le modifiant légèrement : 

```html
<button class="btn btn-primary btn-sm"><span class="oi oi-{{name}}"></span>{{text}}</button>
```

`name` et `text` constituent des propriétés bindées dont on parle plus bas. Elles nous permettront de pouvoir réutiliser le composant.

Comme nous utilisons déjà les classes css de [bootstrap](https://getbootstrap.com/docs/4.0/components/buttons/) et de [open iconic](https://useiconic.com/open/), nous ne créerons pas de styles CSS spécifiques à ce composant. On peut donc supprimer le fichier `icon-button/icon-button.component.css` qu'`angular-cli` a créé pour nous.

Ensuite, il convient de modifier légèrement le fichier `icon-button/icon-button.component.ts` pour rajouter des propriétés bindées au composant via la directive `@Input()` : 

```ts
// Noté l'import du symbole Input
import { Component, Input } from "@angular/core";

@Component({
  selector: "icon-button",
  templateUrl: "./icon-button.component.html",
  styles: [""]
})
export class IconButtonComponent {
  // Tout comme la @Component, il s'agit de directives qui sont des fonctions
  // appelées au moment de la déclaration. Il faut bien appeler `@Input()`
  // sans oublier les parenthèses.
  @Input() name: string;
  @Input() text: string;
}
```

Finalement, on pourra utiliser notre composant dans `dictation/dictation.component.html`

```html
<div class="col-1">
  <icon-button name="grid-two-up"></icon-button>
</div>
```

Si on veut spécifier son texte, on utilisera la propriété `text` : 

```html
<icon-button name="arrow-thick-right" text="Ou, Oi, Eau"></icon-button>
```

Et voilà, on a maintenant un composant réutilisable !

Bien sûr, ce n'est pas toujours aussi évident et vous allez vous poser des questions à certains moments, les sections suivantes sont là pour vous donner des pistes.

## Autres composants

### `grapheme`, `word-grapheme` et `board-grapheme`

Dans cette application, les enfants manipulent des [_graphèmes_](https://fr.wikipedia.org/wiki/Graph%C3%A8me). Ils serait bien d'avoir une classe générique qui décrit comment on rend un graphème puis des composants qui spécifient `grapheme` et qui ont une couleur différentes et par la suite des fonctionnalités en plus.

Les composants étant des [classes typescript](https://www.typescriptlang.org/docs/handbook/classes.html), il est possible de faire de l'héritage.

Par exemple, les composants `word-grapheme` et `board-grapheme` hérite du composant mère `grapheme`.

Pour faire cela, rien de plus simple, vous n'avez qu'à utiliser le mot clé `extends` et vous pouvez aussi partager des fichiers templates et des css comme cela : 

```ts
import { Component } from "@angular/core";

import { GraphemeComponent } from "../grapheme/grapheme.component";

@Component({
  selector: "word-grapheme",
  template: "{{representation}}",
  styleUrls: [
    "./word-grapheme.component.css",
    "../grapheme/grapheme.component.css"
  ]
})
export class WordGraphemeComponent extends GraphemeComponent {}
```
Il sera par la suite possible de jouer des sons en cliquant sur les `grapheme` et de déplacer les `board-grapheme` (draggable) 

### `word`

### `word-img`

### `rounded-img`

### `reveal-button`


## Le selecteur `:host`

Certains éléments de l'interface ne contiennent qu'un `div` qui peut s'avérer inutile quand il se transforme en composant, dans ce cas, on peut supprimer le div et rajouter des styles sur le composant lui-même.

Pour ce faire, vous pouvez utiliser le sélecteur css [`:host`](https://angular.io/guide/component-styles#host) spécifique à Angular.

Exemple pour le composant `grapheme` : 
```css
:host {
  border-radius: 50%;
  text-align: center;
  font-family: "Cursive standard";
  width: 95%;
  height: 95%;
}
```

## Le templating

### Le "property binding" 

Comme on cherche à créer des composants réutilisables (c'est le cas de `grapheme`), il nous faut un moyen pour les paramétrer.

Cela se fait avec l'aide de ce que l'on appel le ["property binding"](https://angular.io/guide/template-syntax#property-binding--property-), c'est une extension des [propriétés DOM](https://angular.io/guide/template-syntax#html-attribute-vs-dom-property) qui permet de passer des propriétés d'un composant parent à un composant enfant.

#### Utilisation côté Html

Quand on passe une propriété statique (uniquement pour les chaînes de caractères) : 

`<icon-button name="random"></icon-button>`

Quand on passe une propriété dynamique (lié souvent à une propriété d'un composant ou une variable de template) : 

`<board-grapheme [representation]="rep"></board-grapheme>`

Ici `rep` est une variable locale de template.

#### Définition d'une propriété Dom dans le composant

Pour permettre à une propriété d'un composant d'être définie dans sa déclaration Html, il faut utilisé le décorateur `@Input()` comme ceci : 

```ts
// Ajout de l'import
import { Component, Input } from "@angular/core";
// ...
export class GraphemeComponent {
  // Déclaration d'une propriété Dom "representation"
  @Input() representation: string;
}
```

### L'interpolation

Une fois que notre composant contient des propriétés (bindées ou non), on peut les afficher dans son template.

Exemple de la déclaration du composant `grapheme.component.ts` (pas besoin d'utiliser un fichier html externe vu que le template est minimaliste) : 

```ts
@Component({
  selector: "grapheme",
  // Les {{ }} permettent d’interpréter du code, seul les propriétés internes au composant sont accessibles
  template: "{{representation}}",
  styleUrls: ["./grapheme.component.css"]
})
```

### Le `ngFor`

Parfois, on veut répéter plusieurs fois un composant. Par exemple, le composant `word` contient autant de composants `word-grapheme` qu'il y a de [_graphème_](https://fr.wikipedia.org/wiki/Graph%C3%A8me) dans le mot.

Pour cela, on utilise la directive de template [`ngFor`](https://angular.io/guide/template-syntax#ngforof) qui créera autant de composant qu'il y a d'élément concernés par un _Iterable_.

Exemple du composant `word` dans `src/app/word/word.component.html` : 
```html
...
  <div
    *ngFor="let rep of word.split('')"
    class="col-1 box">
    <word-grapheme class="in-box" [representation]="rep"></word-grapheme>
  </div>
...
```

Word est une propriété bindée qui contient le mot à afficher. On fait un `.split('')` pour transformer la `string` en `Array` et ainsi itérer dessus.

On pourra ainsi créer le composant `word` dans `src/app/dictation/dictation.component.html` de la sorte : 

`<word [word]="currentWord"></word>`

Où `currentWord` est pour l'instant défini dans `src/app/dictation/dictation.component.ts` :
 
```ts
// ...
export class DictationComponent {
  currentWord = "pamplemousse";
// ...
```

## Résultat final

Votre fichier `src/app/dictation/dictation.component.html` devrait ressembler à ça : 
```html
<div class="container">
  <div class="row no-gutters word-row">
    <div class="col-1">
      <div class="text-center"><word-img [name]="currentChild"></word-img></div>
    </div>
    <div class="col-4"></div>
    <div class="col-2">
      <div class="text-center"><word-img [name]="currentWord"></word-img></div>
    </div>
    <div class="col-1"></div>
    <div class="col-1">
      <icon-button name="grid-two-up"></icon-button>
    </div>
    <div class="col-1">
      <icon-button name="random"></icon-button>
    </div>
    <div class="col-2">
      <reveal-button></reveal-button>
    </div>
  </div>
  <word [word]="currentWord"></word>
  <div
    *ngFor="let row of [0, 1, 2]"
    class="row no-gutters grapheme-row justify-content-center">
    <div
      *ngFor="let rep of graphemeRow(row)"
      class="col-1 box">
      <board-grapheme class="in-box" [representation]="rep"></board-grapheme>
    </div>
  </div>
  <div class="text-center word-row">
    <icon-button name="arrow-thick-right" text="Ou, Oi, Eau"></icon-button>
  </div>
</div>
```

Et votre fichier `src/app/app.component.html` à ça : 
```html
<dictation></dictation>
```

Après avoir fait ce découpage intensif, vous pouvez passer à l'étape suivante.