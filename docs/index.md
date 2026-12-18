# Deep Dive into `@ngx-axon/core`: The Neural Pathway for Angular State Management

Welcome! If you are looking to build robust, deterministic, and predictable state architectures inside your modern Angular applications, you’ve come to the right place.

This article outlines how `@ngx-axon/core` solves common architectural friction points in Angular, followed by a step-by-step tutorial demonstrating everything from simple state transitions to advanced RxJS composition and memory management.

For more detailed articles see [this series](./01-introduction-and-setup.md).

---

## Introduction: The Limits of the Competition

For years, state management in Angular has felt like a tug-of-war between two extremes:

1. **Global Redux-like Patterns (NgRx Store):** While incredibly powerful for massive enterprise applications, global stores bring immense boilerplate (actions, selectors, reducers, effects). Attempting to utilize them for transient, component-level workflows or isolated UI states quickly turns into an over-engineered maintenance burden.
2. **Heavy-duty State Chart Frameworks (XState):** XState is an exceptional industry standard for complex statecharts. However, its engine is framework-agnostic. Bringing it into modern Angular requires external wrapper abstractions, creates friction when syncing deeply nested state objects with native Angular **Signals**, and introduces significant bundle weight.

### How `ngx-axon` Overcomes Them

`@ngx-axon/core` acts as a specialized **neural pathway** for your components. Designed natively for modern Angular, it provides a lightweight, highly-optimized Finite State Machine (FSM) engine built directly on top of Angular Signals.

- **Zero Boilerplate:** Avoid matching actions to reducers. State transitions are defined through declarative `AxonGraph` configurations.
- **Native Signal Topology:** The state and context of the machine are exposed natively as read-only Angular Signals (`Signal<S>` and `Signal<T>`), along with reactive transition checks via `can` and `canGo()`. This ensures fast change detection updates without manual zone interventions or heavy stream subscriptions.
- **Granular Reactivity & Time Travel:** It matches the atomic rendering model of modern zoneless Angular apps and includes built-in state history (`go()`, `undo()`, `redo()`, `canUndo`, `canRedo`, `historyLimit`), making it effective for component micro-interactions, checkout multi-step processes, and dashboard wizards.

---

## Step-by-Step Tutorial

Let's explore how to implement `@ngx-axon/core` in real-world scenarios. Start by installing it with:

```sh
npm install @ngx-axon/core
```

### 1. Simple Transitions

A simple transition moves your machine from an initial state directly to a targeted state allowed by `AxonGraph` via `axon.go(nextState, updater?)`. Think of an interactive video player switching between `paused` and `playing`.

```typescript
import { Injectable } from '@angular/core';
import { Axon, AxonGraph } from '@ngx-axon/core';

export type PlayerState = 'paused' | 'playing';

@Injectable({ providedIn: 'root' })
export class VideoPlayerService {
  private readonly graph: AxonGraph<PlayerState, undefined> = {
    paused: ['playing'],
    playing: ['paused'],
  };

  private readonly playerMachine = Axon.create<PlayerState, undefined>(
    'paused',
    undefined,
    this.graph,
  );

  // Expose the state natively as an Angular Signal
  readonly currentState = this.playerMachine.state;

  play(): boolean {
    return this.playerMachine.go('playing');
  }

  pause(): boolean {
    return this.playerMachine.go('paused');
  }
}
```

---

### 2. Guarded Transitions

Often, you don't want a transition to execute unless certain business rules or constraints are met. `ngx-axon` supports `{ to, guard }` entries in `AxonGraph` to evaluate conditional entry against the current context, and `updater` functions in `go()` to update context immutably.

Below, a user cannot transition from `cart` to `processing` if their checkout inventory is empty.

```typescript
import { Injectable, signal } from '@angular/core';
import { Axon, AxonGraph } from '@ngx-axon/core';

export type CheckoutState = 'cart' | 'processing' | 'completed';

export interface CheckoutContext {
  readonly itemCount: number;
}

@Injectable({ providedIn: 'root' })
export class CheckoutService {
  // Context to hold dynamic values
  readonly cartItems = signal<{ id: string; price: number }[]>([]);

  private readonly checkoutGraph: AxonGraph<CheckoutState, CheckoutContext> = {
    cart: [
      {
        to: 'processing',
        // The guard must return true for the transition to occur
        guard: (ctx) => ctx.itemCount > 0,
      },
    ],
    processing: ['completed', 'cart'],
    completed: [],
  };

  private readonly checkoutMachine = Axon.create<CheckoutState, CheckoutContext>(
    'cart',
    { itemCount: 0 },
    this.checkoutGraph,
  );

  readonly step = this.checkoutMachine.state;
  readonly canSubmitOrder = this.checkoutMachine.can.processing;

  nextStep(): boolean {
    return this.checkoutMachine.go('processing');
  }

  addItem(item: { id: string; price: number }): void {
    this.cartItems.update((items) => [...items, item]);
    this.checkoutMachine.go('cart', (ctx) => ({
      itemCount: ctx.itemCount + 1,
    }));
  }
}
```

---

### 3. Transitions with Side Effects and Debugging

When a transition succeeds (`go()` returns `true`), you can run localized side effects—such as calling a notification service, logging metadata, or updating external state—and trace transitions during development using `configureAxon({ debug: true })` or per-instance `AxonOptions` (`debug`, `name`, `historyLimit`).

```typescript
import { inject, Injectable } from '@angular/core';
import { Axon, AxonGraph, configureAxon } from '@ngx-axon/core';
import { NotificationService } from './notification.service';

export type AuthState = 'loggedOut' | 'authenticating' | 'loggedIn';

export interface AuthContext {
  readonly lastError: string | null;
}

@Injectable({ providedIn: 'root' })
export class AuthStateMachineService {
  private readonly toaster = inject(NotificationService);

  private readonly authGraph: AxonGraph<AuthState, AuthContext> = {
    loggedOut: ['authenticating'],
    authenticating: ['loggedIn', 'loggedOut'],
    loggedIn: ['loggedOut'],
  };

  private readonly authMachine = Axon.create<AuthState, AuthContext>(
    'loggedOut',
    { lastError: null },
    this.authGraph,
    { name: 'AuthMachine', historyLimit: 25 },
  );

  readonly status = this.authMachine.state;

  constructor() {
    configureAxon({ debug: false });
  }

  loginSuccess(userPayload: unknown): boolean {
    const transitioned = this.authMachine.go('loggedIn', (ctx) => ({
      ...ctx,
      lastError: null,
    }));

    if (transitioned) {
      this.toaster.showSuccess('Welcome back!');
      console.log('User metadata logged:', userPayload);
    }

    return transitioned;
  }

  loginError(message = 'Authentication failed. Please retry.'): boolean {
    const transitioned = this.authMachine.go('loggedOut', (ctx) => ({
      ...ctx,
      lastError: message,
    }));

    if (transitioned) {
      this.toaster.showError(message);
    }

    return transitioned;
  }
}
```

---

### 4. RxJS Interop: Deriving Top-Level Status from Lower-Level Statuses

One of the most helpful architectural patterns with `ngx-axon` is the ability to break complex workflows down into multiple, smaller micro-machines (lower-level statuses) and compose or bridge them using Angular's native RxJS interop utilities (`toObservable` and `toSignal`).

Consider a **File Management Dashboard**. Instead of building one large state machine managing your file validation and network upload simultaneously, we can decouple them into dedicated `Axon` micro-machines and derive a consolidated status block.

```typescript
import { Component } from '@angular/core';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { combineLatest, map } from 'rxjs';
import { Axon, AxonGraph } from '@ngx-axon/core';

type ValidationState = 'idle' | 'validating' | 'passed' | 'failed';
type UploadState = 'idle' | 'uploading' | 'finished' | 'failed';

@Component({
  selector: 'app-file-uploader',
  standalone: true,
  template: `
    <div class="dashboard">
      <h3>Global Pipeline Status: {{ globalDashboardStatus() }}</h3>

      <p>File Verification: {{ validationMachine.state() }}</p>
      <p>Cloud Storage Pipe: {{ uploadMachine.state() }}</p>
    </div>
  `,
})
export class FileUploaderComponent {
  private readonly validationGraph: AxonGraph<ValidationState, undefined> = {
    idle: ['validating'],
    validating: ['passed', 'failed'],
    passed: [],
    failed: [],
  };

  private readonly uploadGraph: AxonGraph<UploadState, undefined> = {
    idle: ['uploading'],
    uploading: ['finished', 'failed'],
    finished: [],
    failed: [],
  };

  // Low-level Machine 1: File Structural Checks
  readonly validationMachine = Axon.create<ValidationState, undefined>(
    'idle',
    undefined,
    this.validationGraph,
  );

  // Low-level Machine 2: Network Multipart Uploader
  readonly uploadMachine = Axon.create<UploadState, undefined>('idle', undefined, this.uploadGraph);

  // Convert lower-level Signal states into RxJS Observables
  private readonly validation$ = toObservable(this.validationMachine.state);
  private readonly upload$ = toObservable(this.uploadMachine.state);

  // Use RxJS to compose and derive a macro-level status
  private readonly derivedStatus$ = combineLatest([this.validation$, this.upload$]).pipe(
    map(([validState, uploadState]) => {
      if (validState === 'failed' || uploadState === 'failed') {
        return 'PIPELINE_ERROR';
      }
      if (validState === 'validating') {
        return 'PROCESSING_METADATA';
      }
      if (uploadState === 'uploading') {
        return 'UPLOADING_TO_CLOUD';
      }
      if (uploadState === 'finished' && validState === 'passed') {
        return 'TRANSACTION_SUCCESSFUL';
      }
      return 'SYSTEM_READY';
    }),
  );

  // Stream the calculated value back into a clean, read-only UI Signal
  readonly globalDashboardStatus = toSignal(this.derivedStatus$, {
    initialValue: 'SYSTEM_READY',
  });
}
```

---

## Axon State Memory Management Best Practices

Dynamic instantiation of micro-stores (e.g., individual store instances for table rows, tree nodes, or dynamic form fields) requires careful lifecycle handling to avoid memory leaks. `Axon` automatically binds to `DestroyRef` when instantiated within an Angular injection context and provides an idempotent `.destroy()` method plus `.isDestroyed` for explicit teardown.

### Automatic Teardown vs. Manual Teardown

| Instantiation Context              | Behavior                                                                      | Cleanup Responsibility                                                                                         |
| :--------------------------------- | :---------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------- |
| **Component Field / Constructor**  | `inject(DestroyRef, { optional: true })` hooks into the component's injector. | **Automatic**: Automatically calls `destroy()` when the component unmounts.                                    |
| **Directive / Pipe**               | Binds to the directive or pipe injection scope.                               | **Automatic**: Teardown happens automatically on directive destruction.                                        |
| **Root/Singleton Service**         | Binds to the root injector.                                                   | **Manual**: `DestroyRef` won't trigger until the app shuts down. Call `axon.destroy()` when items are removed. |
| **Array/Collection (Data Tables)** | Instantiated lazily inside arrays, maps, or methods.                          | **Manual**: Outside injection context. Call `.destroy()` when removing/replacing dynamic items.                |

### Best Practices for Row-Level State in Heavy Data Tables

1. **Clear Collection References Explicitly:**
   When removing a row or resetting table data in a service, call `.destroy()` on removed stores before dropping references so cached `canGo` signals, history entries, and graph references are cleared.

```typescript
removeRow(rowId: string, rowStores: Map<string, Axon<'idle' | 'saving', { id: string }>>): void {
  const store = rowStores.get(rowId);
  if (store) {
    store.destroy(); // Releases graph guards, history, and signal nodes
    rowStores.delete(rowId);
  }
}
```

2. **Beware of Guard Closures:**
   Guards inside `AxonGraph` definitions often capture external variables or parent references. Calling `.destroy()` clears internal references to `this.graph` and `this._history`, severing retained references and setting `isDestroyed` to `true`.

3. **Avoid Unbound Reactive Effects Inside Dynamic Stores:**
   If pairing an `Axon` instance with custom `effect()` or RxJS `Observable` subscriptions, ensure they are tied to `DestroyRef` or cleaned up alongside `.destroy()`.

---

## Summary

By leveraging `@ngx-axon/core`, you ensure your templates react purely to deterministic state transitions while keeping your transition paths clean, verifiable, and easy to scale. Try replacing scattered boolean flags with an `Axon` state graph today.
