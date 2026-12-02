# Ionic Angular Lifecycle

Ionic page lifecycle hooks, their relationship with Angular lifecycle hooks, and change detection (zoneless and `OnPush`).

The examples use the Ionic 9 import path `@ionic/angular`. In a project on Ionic 7.5 to 8 with standalone components, import the components from `@ionic/angular/standalone`.

## Ionic Page Events

Ionic provides four lifecycle hooks for page components routed via `<ion-router-outlet>`. These hooks only fire on components directly mapped to a route, not on child components.

| Hook                  | Fires When                                                       |
| --------------------- | ---------------------------------------------------------------- |
| `ionViewWillEnter`    | The page is about to animate into view (before transition).      |
| `ionViewDidEnter`     | The page has finished animating into view (after transition).    |
| `ionViewWillLeave`    | The page is about to animate out of view (before transition).    |
| `ionViewDidLeave`     | The page has finished animating out of view (after transition).  |

## Execution Order

When navigating to a page for the first time:

1. `ngOnInit` — Angular initializes the component (fires **once**).
2. `ionViewWillEnter` — Page is about to enter.
3. `ionViewDidEnter` — Page has entered.

When navigating away:

4. `ionViewWillLeave` — Page is about to leave.
5. `ionViewDidLeave` — Page has left.

When returning to a cached page (e.g., navigating back):

1. `ionViewWillEnter` — fires again.
2. `ionViewDidEnter` — fires again.

`ngOnInit` does **not** fire again because Ionic keeps the component in the DOM.

## Key Difference from Angular

Angular's `ngOnInit` fires once when the component is created, and `ngOnDestroy` fires when it is destroyed. Ionic's navigation keeps pages in the DOM after navigating away (for smooth back-navigation animations). Therefore:

- `ngOnInit` fires only on first visit.
- `ngOnDestroy` fires only when the page is popped from the navigation stack (e.g., back navigation removes it).
- `ionViewWillEnter` / `ionViewDidEnter` fire on **every** visit (first and subsequent).

Use Ionic lifecycle hooks for logic that must run on every page visit (e.g., refreshing data). Use `ngOnInit` for one-time setup.

## Implementation

### Standalone Component

```typescript
import { Component, OnInit, OnDestroy, signal } from '@angular/core';
import {
  IonContent,
  IonHeader,
  IonTitle,
  IonToolbar,
  ViewDidEnter,
  ViewDidLeave,
  ViewWillEnter,
  ViewWillLeave,
} from '@ionic/angular';

@Component({
  selector: 'app-home',
  template: `
    <ion-header>
      <ion-toolbar>
        <ion-title>Home</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content>
      <p>{{ message() }}</p>
    </ion-content>
  `,
  standalone: true,
  imports: [IonHeader, IonToolbar, IonTitle, IonContent],
})
export class HomePage
  implements OnInit, OnDestroy, ViewWillEnter, ViewDidEnter, ViewWillLeave, ViewDidLeave
{
  // A signal updates the view with and without Zone.js.
  readonly message = signal('');

  ngOnInit() {
    // One-time setup. Fires once when the component is first created.
  }

  ionViewWillEnter() {
    // Fires every time the page is about to become visible.
    // Use for refreshing data.
  }

  ionViewDidEnter() {
    // Fires every time the page has fully transitioned in.
    // Use for starting animations or focus management.
  }

  ionViewWillLeave() {
    // Fires every time the page is about to leave.
    // Use for pausing tasks, saving draft state.
  }

  ionViewDidLeave() {
    // Fires every time the page has fully transitioned out.
    // Use for cleanup that should happen after the page is no longer visible.
  }

  ngOnDestroy() {
    // Fires when the page is removed from the DOM (popped from nav stack).
    // Use for final cleanup: unsubscribe observables, remove listeners.
  }
}
```

### Component in an App with IonicModule

```typescript
import { Component, OnInit, OnDestroy } from '@angular/core';
import { ViewWillEnter, ViewDidEnter, ViewWillLeave, ViewDidLeave } from '@ionic/angular/lazy';

@Component({
  selector: 'app-home',
  templateUrl: './home.page.html',
})
export class HomePage
  implements OnInit, OnDestroy, ViewWillEnter, ViewDidEnter, ViewWillLeave, ViewDidLeave
{
  ngOnInit() {}
  ionViewWillEnter() {}
  ionViewDidEnter() {}
  ionViewWillLeave() {}
  ionViewDidLeave() {}
  ngOnDestroy() {}
}
```

The interfaces (`ViewWillEnter`, `ViewDidEnter`, `ViewWillLeave`, `ViewDidLeave`) are optional but recommended for type checking. Import them from the same path as the rest of the Ionic code of the project:

| Project | Import path |
| --- | --- |
| Ionic 9, standalone components | `@ionic/angular` |
| Ionic 9, `IonicModule` | `@ionic/angular/lazy` |
| Ionic 7.5 to 8, standalone components | `@ionic/angular/standalone` |
| Ionic 7.5 to 8, `IonicModule` | `@ionic/angular` |

## Change Detection: Zoneless and OnPush

Angular 21 made zoneless change detection the default. A new Ionic 9 app on Angular 21 or later runs without Zone.js. Angular 18 to 20 use Zone.js unless the app calls `provideZonelessChangeDetection()` (`provideExperimentalZonelessChangeDetection()` on Angular 18 and 19).

Check the project:

```bash
grep -rnE "provideZoneChangeDetection|provideZonelessChangeDetection|provideExperimentalZonelessChangeDetection" src/
grep -n '"zone.js"' package.json angular.json
```

### What Keeps Working Without Zone.js

- Template event bindings such as `(click)`, `(ionChange)` and `(ionInput)`.
- `@HostListener`, `[(ngModel)]` and reactive forms.
- Signals that a template reads.
- The `async` pipe.
- Ionic lifecycle hooks (`ionViewWillEnter`, `ionViewDidEnter`, `ionViewWillLeave`, `ionViewDidLeave`) that set state **synchronously**.
- Navigation, route transitions and tab switching.

### What Needs a Notification

State that is set in an asynchronous callback does not update the view:

- After `await` of an overlay result, such as `await modal.onWillDismiss()`.
- In `setTimeout`, `setInterval`, `fetch` or an RxJS subscription, also when started inside a lifecycle hook.
- In `Platform` subscriptions (`backButton`, `resize`, `pause`, `resume`, keyboard events) and after `Platform.ready()`.

Use a signal (recommended). It works the same with and without Zone.js:

```typescript
import { Component, inject, signal } from '@angular/core';
import { IonButton, ModalController } from '@ionic/angular';
import { PickerModal } from './picker.modal';

@Component({
  selector: 'app-home',
  template: `
    <ion-button (click)="pick()">Pick a value</ion-button>
    <p>Selected: {{ selected() }}</p>
  `,
  standalone: true,
  imports: [IonButton],
})
export class HomePage {
  private modalCtrl = inject(ModalController);
  readonly selected = signal<string | undefined>(undefined);

  async pick() {
    const modal = await this.modalCtrl.create({ component: PickerModal });
    await modal.present();

    const { data } = await modal.onWillDismiss<string>();
    this.selected.set(data);
  }
}
```

Or call `ChangeDetectorRef.markForCheck()` after the update:

```typescript
import { ChangeDetectorRef, Component, inject } from '@angular/core';

@Component({ /* ... */ })
export class ListPage {
  private cdr = inject(ChangeDetectorRef);
  items: string[] = [];

  ionViewWillEnter() {
    setTimeout(() => {
      this.items = ['A', 'B', 'C'];
      this.cdr.markForCheck();
    }, 1000);
  }
}
```

### OnPush on Angular 22

On Angular 22, a component that declares no strategy uses `OnPush`. Then a plain field that is set in an Ionic lifecycle hook no longer updates the view, even when set synchronously. Signals still do.

- Running `ng update` to Angular 22 migrates existing components to eager change detection and keeps the old behavior.
- If pages keep state in plain fields, every component from the app root down to the one that hosts `ion-router-outlet` or `ion-tabs` must be eager:

  ```typescript
  import { ChangeDetectionStrategy, Component } from '@angular/core';

  @Component({
    selector: 'app-root',
    changeDetection: ChangeDetectionStrategy.Eager,
    template: '<ion-router-outlet></ion-router-outlet>',
  })
  export class AppComponent {}
  ```

- Pages that keep their state in signals, or call `markForCheck()`, work with any strategy.

### Keeping Zone.js on Angular 21 or Later

Add `provideZoneChangeDetection()` to the providers of `bootstrapApplication` in `src/main.ts`, and make sure `zone.js` is loaded (`"polyfills": ["zone.js"]` in `angular.json`, or `import 'zone.js';` in `src/polyfills.ts`). An NgModule app passes the provider as `applicationProviders` to `bootstrapModule()`:

```typescript
platformBrowserDynamic()
  .bootstrapModule(AppModule, {
    applicationProviders: [provideZoneChangeDetection()],
  })
  .catch((err) => console.error(err));
```

## Common Patterns

### Refreshing Data on Every Visit

```typescript
readonly items = signal<Item[]>([]);

ionViewWillEnter() {
  this.loadItems();
}

private async loadItems() {
  // The value arrives after an await, so write it to a signal.
  this.items.set(await this.itemService.getAll());
}
```

### Pausing and Resuming Subscriptions

```typescript
import { Subject } from 'rxjs';
import { takeUntil } from 'rxjs/operators';

export class DashboardPage implements ViewWillEnter, ViewWillLeave, OnDestroy {
  private leave$ = new Subject<void>();
  private destroy$ = new Subject<void>();
  readonly data = signal<Data | null>(null);

  ionViewWillEnter() {
    this.dataService.stream$
      .pipe(takeUntil(this.leave$))
      .subscribe((data) => {
        this.data.set(data);
      });
  }

  ionViewWillLeave() {
    this.leave$.next();
  }

  ngOnDestroy() {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

### Deferring Work Until After Animation

If data loading causes jank during the page transition animation, move it to `ionViewDidEnter` instead of `ionViewWillEnter`:

```typescript
ionViewDidEnter() {
  // Heavy work here does not block the page transition animation.
  this.loadHeavyData();
}
```
