# Routing in Ionic React

Ionic React routes with `@ionic/react-router`, which wraps React Router. The React Router version depends on the Ionic version:

| Ionic version | React Router | Route syntax |
| --- | --- | --- |
| 9 | 6.4.0 or later in the 6 line (`react-router@6`, `react-router-dom@6`). React Router 7 is not supported. | `<Route path="/home" element={<Home />} />` |
| 8 and older | 5 (`react-router@5`, `react-router-dom@5`) | `<Route exact path="/home" component={Home} />` |

Read the versions from `package.json` before writing a route:

```bash
grep -E '"@ionic/react"|"@ionic/react-router"|"react-router"|"react-router-dom"' package.json
```

This file describes Ionic 9 with React Router 6. For a project on Ionic 8 or older, read "Ionic 8 and Older: React Router 5" at the end. To move a project to Ionic 9, use the `ionic-app-upgrades` skill.

## Setup

```bash
npm install @ionic/react-router@9 react-router@6 react-router-dom@6
```

React Router 6 ships its own TypeScript types. Do not install `@types/react-router` or `@types/react-router-dom`.

## IonReactRouter

Replace the standard `BrowserRouter` with `IonReactRouter` in the root component. `IonReactRouter` wraps `BrowserRouter` and is required for Ionic page transitions and navigation animations to work correctly.

```typescript
import { IonApp, IonRouterOutlet, setupIonicReact } from '@ionic/react';
import { IonReactRouter } from '@ionic/react-router';
import { Navigate, Route } from 'react-router-dom';
import Home from './pages/Home';
import Detail from './pages/Detail';

setupIonicReact();

const App: React.FC = () => (
  <IonApp>
    <IonReactRouter>
      <IonRouterOutlet>
        <Route path="/home" element={<Home />} />
        <Route path="/detail/:id" element={<Detail />} />
        <Route path="/" element={<Navigate to="/home" replace />} />
      </IonRouterOutlet>
    </IonReactRouter>
  </IonApp>
);
```

Key rules:
- `IonReactRouter` must be a direct child of `IonApp`.
- `IonRouterOutlet` must contain only `Route` elements. Render every other component through a `Route` or outside of the outlet.
- Pass the page as JSX to the `element` prop. The props `component`, `render` and `exact` do not exist in React Router 6. Routes match exactly by default.
- A redirect is a route whose element is `<Navigate to="..." replace />`.
- `IonReactRouter`, `IonReactHashRouter` and `IonReactMemoryRouter` have no `history` prop. For `IonReactMemoryRouter` use `initialEntries={['/start']}`.

A conditional route, for example for authentication:

```typescript
<Route path="/dashboard/*" element={isAuthed ? <DashboardPage /> : <Navigate to="/login" replace />} />
```

A fallback route for unknown paths is a route with `path="*"` as the last route of the outlet:

```typescript
<Route path="*" element={<Navigate to="/home" replace />} />
```

## IonRouterOutlet

`IonRouterOutlet` manages page transitions and keeps previous pages in the DOM for back-navigation animations. This differs from standard React Router, which unmounts pages on navigation.

Because Ionic keeps pages mounted in the DOM:
- Components are **not unmounted** when navigating away. `useEffect` cleanup runs only when the component is truly removed from the stack.
- Use Ionic lifecycle hooks (`useIonViewWillEnter`, `useIonViewDidLeave`) instead of `useEffect` for logic that should run on every page visit. See `references/lifecycle.md`.

The swipe back gesture of an outlet is controlled with the `swipeGesture` prop (default: `true` in `ios` mode, `false` in `md` mode):

```typescript
<IonRouterOutlet swipeGesture={false}>
```

## Nested Routes

Prefer flat routes that share a URL prefix. They need no extra outlet:

```typescript
<IonRouterOutlet>
  <Route path="/dashboard" element={<DashboardMainPage />} />
  <Route path="/dashboard/stats" element={<DashboardStatsPage />} />
</IonRouterOutlet>
```

Use a nested outlet only when a section needs its own outlet, as with tabs. Two rules apply:

1. The parent route needs a `/*` suffix so that it matches the sub-paths.
2. A nested `IonRouterOutlet` that a `Route` of a parent outlet renders directly needs the `ionPage` prop. Do not wrap it in `IonPage`.

```typescript
// App.tsx
<IonRouterOutlet>
  <Route path="/dashboard/*" element={<DashboardRouterOutlet />} />
</IonRouterOutlet>

// DashboardRouterOutlet.tsx
const DashboardRouterOutlet: React.FC = () => (
  <IonRouterOutlet ionPage>
    <Route index element={<DashboardMainPage />} />
    <Route path="stats" element={<DashboardStatsPage />} />
  </IonRouterOutlet>
);
```

Child routes use relative paths. `index` matches the parent path (`/dashboard`), and `"stats"` resolves to `/dashboard/stats`.

## Tab-Based Navigation

Use `IonTabs` with `IonTabBar` for tab navigation. Put the tabs into their own component and mount it under a route with a `/*` suffix:

```typescript
// App.tsx
<IonApp>
  <IonReactRouter>
    <IonRouterOutlet>
      <Route path="/tabs/*" element={<Tabs />} />
      <Route path="/" element={<Navigate to="/tabs" replace />} />
    </IonRouterOutlet>
  </IonReactRouter>
</IonApp>
```

```typescript
// Tabs.tsx
import { Route, Navigate } from 'react-router-dom';
import { IonIcon, IonLabel, IonRouterOutlet, IonTabBar, IonTabButton, IonTabs } from '@ionic/react';
import { home, settings, person } from 'ionicons/icons';
import Home from './pages/Home';
import HomeDetail from './pages/HomeDetail';
import Settings from './pages/Settings';
import Profile from './pages/Profile';

const Tabs: React.FC = () => (
  <IonTabs>
    <IonRouterOutlet>
      <Route path="home" element={<Home />} />
      <Route path="home/:id" element={<HomeDetail />} />
      <Route path="settings" element={<Settings />} />
      <Route path="profile" element={<Profile />} />
      <Route index element={<Navigate to="home" replace />} />
    </IonRouterOutlet>
    <IonTabBar slot="bottom">
      <IonTabButton tab="home" href="/tabs/home">
        <IonIcon icon={home} />
        <IonLabel>Home</IonLabel>
      </IonTabButton>
      <IonTabButton tab="settings" href="/tabs/settings">
        <IonIcon icon={settings} />
        <IonLabel>Settings</IonLabel>
      </IonTabButton>
      <IonTabButton tab="profile" href="/tabs/profile">
        <IonIcon icon={person} />
        <IonLabel>Profile</IonLabel>
      </IonTabButton>
    </IonTabBar>
  </IonTabs>
);

export default Tabs;
```

Key rules:
- The route paths inside `Tabs` are relative (`"home"`, not `"/tabs/home"`), because the parent route already matches `/tabs/*`.
- All routes of all tabs, including detail routes like `home/:id`, go into the single `IonRouterOutlet` within `IonTabs`. Write a detail route as a sibling with the tab path as prefix. Then the tab stays selected and the tab bar stays visible.
- The `tab` prop on `IonTabButton` must be a unique string.
- The `href` prop on `IonTabButton` must be the full path of the base route of that tab.
- `IonTabs` renders an `IonPage` itself. Do not wrap it in `IonPage`.
- Each tab has its own navigation stack. Never route from one tab into another tab. Only the tab bar switches tabs. For a view that several tabs need, use a modal, or add one route per tab that renders the same component.

## Programmatic Navigation

Use the `useIonRouter` hook for programmatic navigation with Ionic transition animations:

```typescript
import { IonButton, useIonRouter } from '@ionic/react';

const MyComponent: React.FC = () => {
  const router = useIonRouter();

  const goToDetail = (id: string) => {
    router.push(`/detail/${id}`, 'forward', 'push');
  };

  const goBack = () => {
    if (router.canGoBack()) {
      router.goBack();
    }
  };

  return (
    <>
      <IonButton onClick={() => goToDetail('123')}>View Detail</IonButton>
      <IonButton onClick={goBack}>Back</IonButton>
    </>
  );
};
```

The `useIonRouter` hook provides:
- `push(pathname, routerDirection?, routeAction?, routerOptions?, animationBuilder?)`: navigate to a path. `routerDirection` is `'forward'` (default), `'back'` or `'root'`. `routeAction` is `'push'` (default), `'replace'` or `'pop'`.
- `goBack(animationBuilder?)`: navigate back inside the current Ionic navigation stack.
- `navigateRoot(pathname, animationBuilder?)`: go to a new root page, clear the navigation history and unmount all previous views. Use it after login or logout.
- `canGoBack()`: check if the Ionic router has a page to go back to.
- `routeInfo`: current route information.
- `back()`: deprecated. Use `goBack()`.

React Router's `useNavigate` hook also works for forward navigation:

```typescript
import { useNavigate } from 'react-router-dom';

const navigate = useNavigate();
navigate('/detail/123');
navigate('/detail/123', { replace: true });
```

Do not go back with `navigate(-1)` or another delta. It follows the linear browser history and ignores the stacks of tabs and nested outlets. Use `router.goBack()`.

Alternatively, use `routerLink` on Ionic components for declarative navigation. `IonButton`, `IonCard`, `IonRouterLink`, `IonFabButton`, `IonItem` and `IonItemOption` have the props `routerLink` and `routerDirection`:

```typescript
<IonItem routerLink="/detail/123" routerDirection="forward">
  <IonLabel>Go to Detail</IonLabel>
</IonItem>

<IonButton routerLink="/settings" routerDirection="root">
  Settings
</IonButton>
```

## Route Guards

Guard a route with a condition in the `element` prop. Render the page, or a `Navigate` to the login page. The outlet must contain only `Route` elements, so do not wrap a `Route` in a guard component:

```typescript
import { Navigate, Route } from 'react-router-dom';

<IonRouterOutlet>
  <Route path="/login" element={<Login />} />
  <Route
    path="/dashboard"
    element={isLoggedIn ? <Dashboard /> : <Navigate to="/login" replace />}
  />
</IonRouterOutlet>
```

## Route Parameters

Access route parameters using the `useParams` hook. Pages do not receive `match`, `location` or `history` props in React Router 6:

```typescript
import { useParams } from 'react-router-dom';

const Detail: React.FC = () => {
  const { id } = useParams<{ id: string }>();

  return (
    <IonPage>
      <IonHeader>
        <IonToolbar>
          <IonButtons slot="start">
            <IonBackButton defaultHref="/home" />
          </IonButtons>
          <IonTitle>Detail {id}</IonTitle>
        </IonToolbar>
      </IonHeader>
      <IonContent>
        <p>Viewing item {id}</p>
      </IonContent>
    </IonPage>
  );
};
```

Use `useLocation()` from `react-router-dom` for the current location. Regex constraints in a path, such as `/:tab(sessions)`, are not supported. Use literal paths.

## Side Menu Navigation

Use `IonMenu` with `IonRouterOutlet` for side-menu navigation:

```typescript
import {
  IonApp,
  IonContent,
  IonHeader,
  IonItem,
  IonLabel,
  IonList,
  IonMenu,
  IonMenuToggle,
  IonRouterOutlet,
  IonTitle,
  IonToolbar,
  setupIonicReact,
} from '@ionic/react';
import { IonReactRouter } from '@ionic/react-router';
import { Navigate, Route } from 'react-router-dom';

setupIonicReact();

const App: React.FC = () => (
  <IonApp>
    <IonReactRouter>
      <IonMenu contentId="main-content">
        <IonHeader>
          <IonToolbar>
            <IonTitle>Menu</IonTitle>
          </IonToolbar>
        </IonHeader>
        <IonContent>
          <IonList>
            <IonMenuToggle autoHide={false}>
              <IonItem routerLink="/home" routerDirection="root">
                <IonLabel>Home</IonLabel>
              </IonItem>
            </IonMenuToggle>
            <IonMenuToggle autoHide={false}>
              <IonItem routerLink="/settings" routerDirection="root">
                <IonLabel>Settings</IonLabel>
              </IonItem>
            </IonMenuToggle>
          </IonList>
        </IonContent>
      </IonMenu>
      <IonRouterOutlet id="main-content">
        <Route path="/home" element={<Home />} />
        <Route path="/settings" element={<Settings />} />
        <Route path="/" element={<Navigate to="/home" replace />} />
      </IonRouterOutlet>
    </IonReactRouter>
  </IonApp>
);
```

Key rules:
- The `contentId` prop on `IonMenu` must match the `id` prop on `IonRouterOutlet`.
- Wrap menu items in `IonMenuToggle` to auto-close the menu after navigation.
- Use `routerDirection="root"` for top-level menu navigation to reset the page stack.

## Ionic 8 and Older: React Router 5

Projects on Ionic 8 or older use React Router 5. Pin `@ionic/react-router` to the major version of `@ionic/react` in `package.json`. Without a version, npm installs `@ionic/react-router` 9, which needs React Router 6. For Ionic 8:

```bash
npm install @ionic/react-router@8 react-router@5 react-router-dom@5
```

For TypeScript, also run `npm install -D @types/react-router@5 @types/react-router-dom@5`.

Everything above applies, with this syntax instead:

| Topic | React Router 5 (Ionic 8 and older) | React Router 6 (Ionic 9) |
| --- | --- | --- |
| Route | `<Route exact path="/home" component={Home} />` | `<Route path="/home" element={<Home />} />` |
| Render function | `<Route path="/foo" render={(props) => <Foo {...props} />} />` | `<Route path="/foo" element={<Foo />} />` |
| Redirect | `<Redirect exact from="/" to="/home" />` | `<Route path="/" element={<Navigate to="/home" replace />} />` |
| Route with nested outlet or tabs | `<Route path="/tabs" component={Tabs} />` | `<Route path="/tabs/*" element={<Tabs />} />` |
| Route params | `match.params.id` from `RouteComponentProps`, or `useParams()` | `useParams()` |
| Navigate in code | `useHistory()`: `history.push('/path')`, `history.replace('/path')` | `useNavigate()`: `navigate('/path')`, `navigate('/path', { replace: true })` |
| Go back | `history.goBack()` or `useIonRouter().goBack()` | `useIonRouter().goBack()` |
| Custom history | `<IonReactRouter history={history}>` | Not supported |
| Guard | `<Route render={() => (isAuthed ? <Page /> : <Redirect to="/login" />)} />` | `<Route element={isAuthed ? <Page /> : <Navigate to="/login" replace />} />` |

In React Router 5, every `Route` inside `IonRouterOutlet` should use the `component` prop so that Ionic can manage the page stack, and tabs routes are written with absolute paths (`/tabs/home`).
