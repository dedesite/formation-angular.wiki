Avant de commencer, commitez votre travail sur la branche `step-3-directive`, puis mettez vous sur la branche `step-4-routing` via :

`git checkout step-4-routing`

# Les routes

La navigation dans une application angular ne se fait pas comme dans un site web "classique" via des liens hypertexte pointant sur d'autres pages.

Lorsque l'on clique sur un lien ou un bouton qui est défini comme étant une `route`, l'événement `click` est intercepté par angular qui change lui même l'url du navigateur et charge la vue correspondante mais sans recharger le navigateur, c'est le principe d'une "Single Page Application".

Dans cet exercice, nous allons très succinctement mettre en place des routes dans notre application.

Nous rajouterons des routes plus complexes dans l'étape d'après sur les formulaires.

## `DashboardComponent`

On aimerait rajouter dans notre application une page d'accueil qui permette à l'enfant de sélectionner son profil parmi les profils de sa classe et ainsi pouvoir comptez son score et aussi gérer plus finement le niveau de difficulté.

Créez pour cela un composant nommé `dashboard`.

Dans ce composant, on va temporairement afficher en "dur" une image d'enfant, modifier donc le fichier `dashboard.component.html` : 

```html
<div class="text-center">
  <rounded-img name="child"></rounded-img>
  <div class="cursive">Lucie</div>
</div>
```

Et le fichier `dashboard.component.css` de la sorte : 

```css
.cursive {
  font-family: "Cursive standard";
  font-size: 1rem;
}
```

Enfin, modifier le fichier `app.component.html` pour qu'il affiche `dashboard` à la place de `dictation`.

Youpi, on a une belle image d'enfant !

## AppRoutingModule

En plus d'être un peu vide, notre dashboard ne permet pas d'utilisé la dictée Montessori.
Il faudrait pouvoir charger le composant `dictation` quand on clique sur l'image de l'enfant.

Pour cela, il faut d'abord créer un [module Angular](https://angular.io/guide/ngmodule-vs-jsmodule) qui contiendra les routes de notre application.

Utilisons encore une fois `ng-cli` pour le faire : 

`ng g module app-routing --flat --module=app`

Puis changer le contenu par défaut par celui-ci : 

```ts
import { NgModule }             from '@angular/core';
import { RouterModule, Routes } from '@angular/router';

@NgModule({
  exports: [ RouterModule ]
})
export class AppRoutingModule {}
```