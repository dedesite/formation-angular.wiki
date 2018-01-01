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

## Le selecteur `:host`

Certains éléments de l'interface ne contiennent qu'un `div` qui peut s'avérer inutile quand il se transforme en composant, dans ce cas, on peut supprimer le div et rajouter des classes sur le composant lui-même.

Pour ce faire, vous pouvez utiliser le sélecteur css `:host`.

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

On pourra ainsi créer le composant `word` dans `src/app/dication/dictation.component.html` de la sorte : 
`<word [word]="currentWord"></word>`

Où `currentWord` est pour l'instant défini dans `src/app/dication/dictation.component.ts` : 
```ts
...
export class DictationComponent {
  currentWord = "pamplemousse";
...
```