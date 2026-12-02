# Ionic Angular Testing

Unit testing and end-to-end testing patterns for Ionic Angular applications.

## Test Runners

Find out which test tools the project uses before writing or running a test:

```bash
grep -E '"vitest"|"karma"|"jasmine-core"|"jest"|"@playwright/test"|"cypress"' package.json
grep -n '"test' package.json
```

| Project | Unit tests | End-to-end tests |
| --- | --- | --- |
| New project from the Ionic CLI on Ionic 9 | Vitest through the Angular CLI builder `@angular/build:unit-test`, in a jsdom environment | Playwright |
| Older projects | Usually Jasmine and Karma (`ng test`) | Often Cypress or Playwright |

Test files follow the convention `*.spec.ts` and live alongside source files.

### Commands in a New Ionic 9 Project

| Script | Description |
| --- | --- |
| `npm test` | Runs the unit tests once, then the end-to-end tests. |
| `npm run test:unit` | Runs the unit tests once. |
| `npm run test:unit:watch` | Runs the unit tests and runs them again when files change. Does not exit. |
| `npm run test:e2e` | Runs the end-to-end tests and starts the dev server for them. |

Playwright downloads its browsers separately. Run this once before the first end-to-end run:

```bash
npx playwright install
```

In a Vitest project, `describe`, `it`, `expect`, `beforeEach` and `vi` are globals in spec files and need no import. Global setup is in `src/test-setup.ts`. It already polyfills `window.matchMedia`, which Ionic needs in jsdom. The Vitest configuration is in `vitest.config.mts`.

### Commands in a Jasmine and Karma Project

`ng test` watches the files and does not exit. For a single run use:

```bash
ng test --watch=false --browsers=ChromeHeadless
```

### Jest

Ionic ships ES Modules. A project that uses Jest must transpile them. Add this to the Jest config:

```json
"transformIgnorePatterns": ["<rootDir>/node_modules/(?!(@ionic/angular|@ionic/core|ionicons|@stencil/core|@angular/*)/)"]
```

With pnpm:

```json
"transformIgnorePatterns": ["<rootDir>/node_modules/.pnpm/(?!(@ionic/angular|@ionic/core|ionicons|@stencil/core|@angular/*)@)"]
```

## Mocks: Vitest and Jasmine

The examples in this file use Vitest. In a Jasmine project, replace the mock calls:

| Purpose | Vitest | Jasmine |
| --- | --- | --- |
| Mock object | `{ getAll: vi.fn(), delete: vi.fn() }` | `jasmine.createSpyObj('ItemService', ['getAll', 'delete'])` |
| Type of a mock object | `{ [K in keyof ItemService]: Mock }` with `import type { Mock } from 'vitest'` | `jasmine.SpyObj<ItemService>` |
| Return value | `mock.getAll.mockReturnValue(value)` | `spy.getAll.and.returnValue(value)` |
| Spy on a real object | `vi.spyOn(service, 'getAll')` | `spyOn(service, 'getAll')` |

The assertions `toHaveBeenCalled()`, `toHaveBeenCalledTimes()` and `toHaveBeenCalledWith()` are the same in both. Prefer `toHaveBeenCalledTimes(1)` over `toHaveBeenCalled()`.

## Testing Pages (Components)

### Standalone Page

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { HomePage } from './home.page';

describe('HomePage', () => {
  let component: HomePage;
  let fixture: ComponentFixture<HomePage>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [HomePage],
    }).compileComponents();

    fixture = TestBed.createComponent(HomePage);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
```

If the page needs providers, such as a router for a page with links or tabs, add them:

```typescript
import { provideRouter } from '@angular/router';

await TestBed.configureTestingModule({
  imports: [TabsPage],
  providers: [provideRouter([])],
}).compileComponents();
```

### Page in an App with IonicModule

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { IonicModule } from '@ionic/angular/lazy';
import { HomePage } from './home.page';

describe('HomePage', () => {
  let component: HomePage;
  let fixture: ComponentFixture<HomePage>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [HomePage],
      imports: [IonicModule.forRoot()],
    }).compileComponents();

    fixture = TestBed.createComponent(HomePage);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
```

In Ionic 7.5 to 8, import `IonicModule` from `@ionic/angular`.

### Waiting for an Ionic Component to Render

Before asserting against the DOM of an Ionic component, wait for it with the `componentOnReady` helper from `@ionic/core`. Do not call `el.componentOnReady()` on the element. With standalone components that method does not exist on the element.

```typescript
import type { ComponentFixture } from '@angular/core/testing';
import { TestBed } from '@angular/core/testing';
import { componentOnReady } from '@ionic/core';
import { HomePage } from './home.page';

describe('HomePage', () => {
  let fixture: ComponentFixture<HomePage>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [HomePage],
    }).compileComponents();
    fixture = TestBed.createComponent(HomePage);
    fixture.detectChanges();
  });

  it('renders the submit button', async () => {
    const button = fixture.nativeElement.querySelector('ion-button');
    await new Promise<void>((resolve) => componentOnReady(button, () => resolve()));
    expect(button.textContent).toContain('Submit');
  });
});
```

## Testing Services

### Basic Service

```typescript
import { TestBed } from '@angular/core/testing';
import { DataService } from './data.service';

describe('DataService', () => {
  let service: DataService;

  beforeEach(() => {
    TestBed.configureTestingModule({});
    service = TestBed.inject(DataService);
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  it('should add an item', () => {
    service.add({ id: 1, name: 'Test' });
    expect(service.getAll().length).toBe(1);
  });
});
```

### Service with HTTP

```typescript
import { TestBed } from '@angular/core/testing';
import { provideHttpClient } from '@angular/common/http';
import { provideHttpClientTesting, HttpTestingController } from '@angular/common/http/testing';
import { ItemService, Item } from './item.service';

describe('ItemService', () => {
  let service: ItemService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [provideHttpClient(), provideHttpClientTesting()],
    });
    service = TestBed.inject(ItemService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should fetch all items', () => {
    const mockItems: Item[] = [
      { id: 1, name: 'Item 1' },
      { id: 2, name: 'Item 2' },
    ];

    service.getAll().subscribe((items) => {
      expect(items.length).toBe(2);
      expect(items).toEqual(mockItems);
    });

    const req = httpMock.expectOne('https://api.example.com/items');
    expect(req.request.method).toBe('GET');
    req.flush(mockItems);
  });
});
```

## Testing Components with Dependencies

Replace a service with a mock object:

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import type { Mock } from 'vitest';
import { ItemListPage } from './item-list.page';
import { ItemService } from '../services/item.service';
import { of } from 'rxjs';

describe('ItemListPage', () => {
  let component: ItemListPage;
  let fixture: ComponentFixture<ItemListPage>;
  let itemServiceMock: { getAll: Mock; delete: Mock };

  beforeEach(async () => {
    itemServiceMock = {
      getAll: vi.fn().mockReturnValue(of([{ id: 1, name: 'Test Item' }])),
      delete: vi.fn(),
    };

    await TestBed.configureTestingModule({
      imports: [ItemListPage],
      providers: [{ provide: ItemService, useValue: itemServiceMock }],
    }).compileComponents();

    fixture = TestBed.createComponent(ItemListPage);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should load items on enter', () => {
    component.ionViewWillEnter();
    expect(itemServiceMock.getAll).toHaveBeenCalledTimes(1);
  });
});
```

Ionic lifecycle hooks such as `ionViewWillEnter` do not fire in a unit test, because no `ion-router-outlet` drives the page. Call them directly as shown above.

## Testing Navigation

Mock `NavController` for navigation tests. Import it from the same path as the page under test does:

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { NavController } from '@ionic/angular';
import { HomePage } from './home.page';

describe('HomePage', () => {
  let component: HomePage;
  let fixture: ComponentFixture<HomePage>;
  const navCtrlMock = { navigateForward: vi.fn(), back: vi.fn() };

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [HomePage],
      providers: [{ provide: NavController, useValue: navCtrlMock }],
    }).compileComponents();

    fixture = TestBed.createComponent(HomePage);
    component = fixture.componentInstance;
  });

  it('should navigate to detail page', () => {
    component.goToDetail(42);
    expect(navCtrlMock.navigateForward).toHaveBeenCalledWith('/detail/42');
  });
});
```

## Testing Pipes

```typescript
import { CurrencyFormatPipe } from './currency-format.pipe';

describe('CurrencyFormatPipe', () => {
  const pipe = new CurrencyFormatPipe();

  it('should format a number as currency', () => {
    expect(pipe.transform(1234.5)).toBe('$1,234.50');
  });
});
```

## Testing Guards

```typescript
import { TestBed } from '@angular/core/testing';
import { Router } from '@angular/router';
import { authGuard } from './auth.guard';
import { AuthService } from '../services/auth.service';

describe('authGuard', () => {
  const authServiceMock = { isAuthenticated: vi.fn() };
  const routerMock = { createUrlTree: vi.fn() };

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        { provide: AuthService, useValue: authServiceMock },
        { provide: Router, useValue: routerMock },
      ],
    });
  });

  it('should allow access when authenticated', () => {
    authServiceMock.isAuthenticated.mockReturnValue(true);
    const result = TestBed.runInInjectionContext(() =>
      authGuard({} as any, {} as any)
    );
    expect(result).toBe(true);
  });

  it('should redirect to login when not authenticated', () => {
    authServiceMock.isAuthenticated.mockReturnValue(false);
    routerMock.createUrlTree.mockReturnValue({} as any);
    TestBed.runInInjectionContext(() =>
      authGuard({} as any, {} as any)
    );
    expect(routerMock.createUrlTree).toHaveBeenCalledWith(['/login']);
  });
});
```

## End-to-End Testing

E2E tests verify complete user flows (login, form submission, navigation) against a running app instance in a real browser.

### Playwright

A new Ionic 9 project is already set up for Playwright. `playwright.config.ts` starts the app with `npm start` before the tests run and emulates a mobile device in Chromium.

```bash
npx playwright install
npm run test:e2e
```

To add Playwright to a project that has no end-to-end setup, the Playwright installer asks questions in the terminal. Ask the user to run it:

```bash
npm init playwright@latest
```

Run the tests of such a project with:

```bash
npx playwright test
```

### Cypress

Older projects may use Cypress. Check `package.json` for `cypress` and for the script that runs it (often `ng e2e` or `npx cypress run`).

### Stable Selectors

Use `data-testid` attributes on Ionic components for stable selectors:

```html
<ion-button data-testid="submit-btn" type="submit">Submit</ion-button>
```

```typescript
// Playwright example
await page.getByTestId('submit-btn').click();
```
