# Angular 16, 17 and 18

The code examples in `SKILL.md` use the APIs of Angular 19 and later. Read the Angular version from `@angular/core` in `package.json`. If the major version is 16, 17 or 18, apply the changes below to every example.

## Differences

| Topic | Angular 19 and later (examples in `SKILL.md`) | Angular 16, 17 and 18 |
| ----- | --------------------------------------------- | --------------------- |
| Standalone components | Standalone is the default. The examples have no `standalone` flag. | Add `standalone: true` to the `@Component` decorator of every standalone component. Without it the component belongs to an NgModule. |
| Control flow in templates | `@if` and `@for` blocks. | Angular 17 and 18: same blocks. Angular 16: use `*ngIf` and `*ngFor`, and add `NgIf` and `NgFor` from `@angular/common` to the `imports` array of the component. |
| App initializer | `provideAppInitializer(() => { inject(MyService); })` | Use the `APP_INITIALIZER` token (see below). |
| Signals | `signal()` from `@angular/core`. | Available. Signals are a developer preview in Angular 16 and stable since Angular 17. |
| Change detection mode | Zoneless is the default since Angular 21. | Zone-based. Keep `NgZone.run()` in every plugin listener callback. |
| Build output | `dist/<project-name>/browser` with the `application` builder. | Angular 16 with the `browser` builder: `dist/<project-name>`. Angular 17 and 18 with the `application` builder: `dist/<project-name>/browser`. |

`*ngIf`, `*ngFor` and `*ngSwitch` are deprecated since Angular 20. Do not use them in a project on Angular 17 or later.

## Standalone Component on Angular 16, 17 or 18

```typescript
import { Component, NgZone, OnDestroy, OnInit, inject, signal } from '@angular/core';
import { Network } from '@capacitor/network';
import type { PluginListenerHandle } from '@capacitor/core';

@Component({
  selector: 'app-network',
  template: `<p>Status: {{ networkStatus() }}</p>`,
  standalone: true,
})
export class NetworkComponent implements OnInit, OnDestroy {
  private ngZone = inject(NgZone);
  readonly networkStatus = signal('Unknown');
  private listenerHandle: PluginListenerHandle | null = null;

  async ngOnInit() {
    this.listenerHandle = await Network.addListener('networkStatusChange', (status) => {
      this.ngZone.run(() => {
        this.networkStatus.set(status.connected ? 'Online' : 'Offline');
      });
    });
  }

  async ngOnDestroy() {
    await this.listenerHandle?.remove();
  }
}
```

## App Initializer on Angular 16, 17 or 18

`provideAppInitializer` does not exist before Angular 19. Use the `APP_INITIALIZER` token in `src/app/app.config.ts`:

```typescript
import { APP_INITIALIZER, ApplicationConfig } from '@angular/core';
import { AppStateService } from './services/app-state.service';

export const appConfig: ApplicationConfig = {
  providers: [
    {
      provide: APP_INITIALIZER,
      useFactory: (appStateService: AppStateService) => () => {},
      deps: [AppStateService],
      multi: true,
    },
  ],
};
```

When the project is upgraded to Angular 19 or later, replace this provider with `provideAppInitializer`. The token is deprecated since Angular 19.
