# Ionic React Hooks

## Overview

Ionic React provides framework-specific hooks that simplify interaction with Ionic controllers, overlays, and platform features. All hooks are imported from `@ionic/react`.

## Overlay Hooks

### useIonAlert

Present alert dialogs without managing state manually:

```typescript
import { IonButton, IonContent, IonPage, useIonAlert } from '@ionic/react';

const AlertExample: React.FC = () => {
  const [presentAlert] = useIonAlert();

  const showConfirm = async () => {
    await presentAlert({
      header: 'Confirm',
      message: 'Are you sure you want to delete this item?',
      buttons: [
        { text: 'Cancel', role: 'cancel' },
        {
          text: 'Delete',
          role: 'destructive',
          handler: () => {
            deleteItem();
          },
        },
      ],
    });
  };

  return (
    <IonPage>
      <IonContent>
        <IonButton onClick={showConfirm}>Delete Item</IonButton>
      </IonContent>
    </IonPage>
  );
};
```

### useIonToast

Show toast notifications:

```typescript
import { IonButton, IonContent, IonPage, useIonToast } from '@ionic/react';

const ToastExample: React.FC = () => {
  const [presentToast] = useIonToast();

  const showToast = async () => {
    await presentToast({
      message: 'Item saved successfully.',
      duration: 2000,
      position: 'bottom',
      color: 'success',
    });
  };

  return (
    <IonPage>
      <IonContent>
        <IonButton onClick={showToast}>Save</IonButton>
      </IonContent>
    </IonPage>
  );
};
```

### useIonActionSheet

Present action sheets:

```typescript
import { IonButton, IonContent, IonPage, useIonActionSheet } from '@ionic/react';

const ActionSheetExample: React.FC = () => {
  const [presentActionSheet] = useIonActionSheet();

  const showActions = async () => {
    await presentActionSheet({
      header: 'Options',
      buttons: [
        { text: 'Share', handler: () => shareItem() },
        { text: 'Edit', handler: () => editItem() },
        { text: 'Delete', role: 'destructive', handler: () => deleteItem() },
        { text: 'Cancel', role: 'cancel' },
      ],
    });
  };

  return (
    <IonPage>
      <IonContent>
        <IonButton onClick={showActions}>Options</IonButton>
      </IonContent>
    </IonPage>
  );
};
```

### useIonLoading

Show loading indicators:

```typescript
import { IonButton, IonContent, IonPage, useIonLoading } from '@ionic/react';

const LoadingExample: React.FC = () => {
  const [presentLoading, dismissLoading] = useIonLoading();

  const doWork = async () => {
    await presentLoading({ message: 'Saving...' });
    try {
      await saveData();
    } finally {
      await dismissLoading();
    }
  };

  return (
    <IonPage>
      <IonContent>
        <IonButton onClick={doWork}>Save</IonButton>
      </IonContent>
    </IonPage>
  );
};
```

### useIonModal

Present modals programmatically:

```typescript
import { IonButton, IonContent, IonPage, useIonModal } from '@ionic/react';

interface ModalContentProps {
  onDismiss: (data?: string) => void;
}

const ModalContent: React.FC<ModalContentProps> = ({ onDismiss }) => (
  <IonPage>
    <IonContent>
      <p>Modal content here</p>
      <IonButton onClick={() => onDismiss('confirmed')}>Confirm</IonButton>
      <IonButton onClick={() => onDismiss()}>Cancel</IonButton>
    </IonContent>
  </IonPage>
);

const ModalExample: React.FC = () => {
  const [present, dismiss] = useIonModal(ModalContent, {
    onDismiss: (data?: string) => {
      dismiss(data);
      if (data === 'confirmed') {
        handleConfirm();
      }
    },
  });

  return (
    <IonPage>
      <IonContent>
        <IonButton onClick={() => present()}>Open Modal</IonButton>
      </IonContent>
    </IonPage>
  );
};
```

#### Typed Props in Ionic 9

In Ionic 9, `useIonModal` and `useIonPopover` check the second argument against the props of the component. This needs TypeScript 5.4 or later.

```typescript
const Modal: React.FC<{ title: string }> = ({ title }) => <div>{title}</div>;

// Error: componentProps is required because 'title' is required
useIonModal(Modal);

// Error: 'subtitle' does not exist on the props of the component
useIonModal(Modal, { title: 'Hello', subtitle: 'Nope' });

// Correct
const [present, dismiss] = useIonModal(Modal, { title: 'Hello' });
```

- A component defined inline needs typed props: `useIonModal(({ name }: { name: string }) => <div>Hello {name}.</div>, { name: 'Dave' })`.
- To set the props type by hand, pass it as a type argument: `useIonModal<Props>(Component, props)`.
- Components typed as `FC<any>` are not checked. A JSX element passed instead of a component is not checked either.

To read the result of the modal, pass `onWillDismiss` or `onDidDismiss` to `present`:

```typescript
import { OverlayEventDetail } from '@ionic/core/components';

present({
  onWillDismiss: (event: CustomEvent<OverlayEventDetail>) => {
    if (event.detail.role === 'confirm') {
      handleConfirm(event.detail.data);
    }
  },
});
```

### useIonPopover

Present popovers programmatically:

```typescript
import { IonButton, IonContent, IonList, IonItem, IonPage, useIonPopover } from '@ionic/react';

const PopoverContent: React.FC<{ onDismiss: () => void }> = ({ onDismiss }) => (
  <IonContent>
    <IonList>
      <IonItem button onClick={onDismiss}>Option 1</IonItem>
      <IonItem button onClick={onDismiss}>Option 2</IonItem>
    </IonList>
  </IonContent>
);

const PopoverExample: React.FC = () => {
  const [presentPopover, dismissPopover] = useIonPopover(PopoverContent, {
    onDismiss: () => dismissPopover(),
  });

  return (
    <IonPage>
      <IonContent>
        <IonButton onClick={(e) => presentPopover({ event: e.nativeEvent })}>
          Show Popover
        </IonButton>
      </IonContent>
    </IonPage>
  );
};
```

### Picker (No Hook in Ionic 9)

The hook `useIonPicker` and the overlay picker are removed in Ionic 9. Use the inline `IonPicker` with `IonPickerColumn` and `IonPickerColumnOption`, and put it into an `IonModal` to show it like a dialog:

```typescript
import { useState } from 'react';
import {
  IonButton,
  IonButtons,
  IonModal,
  IonPicker,
  IonPickerColumn,
  IonPickerColumnOption,
  IonToolbar,
} from '@ionic/react';

const PickerExample: React.FC = () => {
  const [isOpen, setIsOpen] = useState(false);
  const [color, setColor] = useState('red');

  return (
    <>
      <IonButton onClick={() => setIsOpen(true)}>Pick Color</IonButton>
      <IonModal isOpen={isOpen} onDidDismiss={() => setIsOpen(false)}>
        <IonToolbar>
          <IonButtons slot="end">
            <IonButton onClick={() => setIsOpen(false)}>Done</IonButton>
          </IonButtons>
        </IonToolbar>
        <IonPicker>
          <IonPickerColumn value={color} onIonChange={(e) => setColor(e.detail.value as string)}>
            <IonPickerColumnOption value="red">Red</IonPickerColumnOption>
            <IonPickerColumnOption value="blue">Blue</IonPickerColumnOption>
            <IonPickerColumnOption value="green">Green</IonPickerColumnOption>
          </IonPickerColumn>
        </IonPicker>
      </IonModal>
    </>
  );
};
```

In Ionic 8 and older, `useIonPicker` still exists. In Ionic 8 it presents the legacy picker.

## Navigation Hook

### useIonRouter

Programmatic navigation with Ionic transition animations. See `references/routing.md` for full details.

```typescript
import { IonButton, useIonRouter } from '@ionic/react';

const MyComponent: React.FC = () => {
  const router = useIonRouter();

  const navigate = () => {
    router.push('/detail/123', 'forward', 'push');
  };

  return <IonButton onClick={navigate}>Go</IonButton>;
};
```

| Member | Description |
| --- | --- |
| `push(pathname, routerDirection?, routeAction?, routerOptions?, animationBuilder?)` | Navigate to a path. Defaults: `'forward'` and `'push'`. |
| `goBack(animationBuilder?)` | Go back inside the current Ionic navigation stack. |
| `navigateRoot(pathname, animationBuilder?)` | Go to a new root page and clear the navigation history. |
| `canGoBack()` | `true` if the Ionic router has a page to go back to. |
| `routeInfo` | Information about the current route. |
| `back(animationBuilder?)` | Deprecated. Use `goBack`. |

## Summary Table

| Hook                  | Purpose                                 |
| --------------------- | --------------------------------------- |
| `useIonAlert`         | Present alert dialogs                   |
| `useIonToast`         | Show toast notifications                |
| `useIonActionSheet`   | Present action sheets                   |
| `useIonLoading`       | Show loading indicators                 |
| `useIonModal`         | Present modals programmatically         |
| `useIonPopover`       | Present popovers programmatically       |
| `useIonRouter`        | Programmatic navigation with animations |
| `useIonViewWillEnter` | Page lifecycle — before enter animation |
| `useIonViewDidEnter`  | Page lifecycle — after enter animation  |
| `useIonViewWillLeave` | Page lifecycle — before leave animation |
| `useIonViewDidLeave`  | Page lifecycle — after leave animation  |

`useIonPicker` is not in this table. It is removed in Ionic 9.
