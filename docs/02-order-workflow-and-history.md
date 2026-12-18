# @ngx-axon/core Tutorial Part 2: Order Workflow & History

## Scenario & Architecture

Inspired by the demo app in `projects/axon-demo` (and extended with an immutable timestamp update), this guide builds an order management component that moves an order through six states—`Draft`, `Pending`, `Approved`, `Rejected`, `Shipped`, and `Cancelled`—with undo and redo controls.

Allowed transitions:

| Current State | Allowed Next States    |
| :------------ | :--------------------- |
| `Draft`       | `Pending`, `Cancelled` |
| `Pending`     | `Approved`, `Rejected` |
| `Approved`    | `Shipped`, `Cancelled` |
| `Rejected`    | `Draft`, `Cancelled`   |
| `Shipped`     | _(terminal)_           |
| `Cancelled`   | _(terminal)_           |

The component brings together four pieces:

1. An `OrderStatus` enum and `OrderContext` interface.
2. An `AxonGraph<OrderStatus, OrderContext>` declaring valid transitions (using `[]` for terminal states `Shipped` and `Cancelled`).
3. An `Axon` instance created with `Axon.create()`, a `historyLimit` of `10`, and global debug logging enabled via `configureAxon({ debug: true })`.
4. Methods calling `go()`, `undo()`, and `redo()`, wired to template bindings reading `order.state()`, `order.context()`, `order.historySize`, `order.can.<State>()`, `order.canUndo()`, and `order.canRedo()`.

## Step-by-Step Implementation

### Step 1: Define States, Context, and Graph

- **Goal:** Declare the order states, context fields, and allowed transitions in a dedicated module.
- **How it works:** `AxonGraph<OrderStatus, OrderContext>` has type `Readonly<Partial<Record<S, readonly AxonTransition<S, T>[]>>>`. Omitting a terminal state works too, though mapping it to `[]` makes your intent explicit.

Create `order-workflow.ts`:

```typescript
import type { AxonGraph } from '@ngx-axon/core';

export enum OrderStatus {
  Draft = 'Draft',
  Pending = 'Pending',
  Approved = 'Approved',
  Rejected = 'Rejected',
  Shipped = 'Shipped',
  Cancelled = 'Cancelled',
}

export interface OrderContext {
  id: string;
  customer: string;
  total: number;
  items: number;
  lastUpdatedAt?: string;
}

export const orderGraph: AxonGraph<OrderStatus, OrderContext> = {
  [OrderStatus.Draft]: [OrderStatus.Pending, OrderStatus.Cancelled],
  [OrderStatus.Pending]: [OrderStatus.Approved, OrderStatus.Rejected],
  [OrderStatus.Approved]: [OrderStatus.Shipped, OrderStatus.Cancelled],
  [OrderStatus.Rejected]: [OrderStatus.Draft, OrderStatus.Cancelled],
  [OrderStatus.Shipped]: [],
  [OrderStatus.Cancelled]: [],
};
```

### Step 2: Instantiate `Axon` and Enable Debug Logging

- **Goal:** Create the machine with its initial state, context, transition graph, and history limit, and enable debug logging.
- **How it works:** Passing a number (`10`) as the fourth argument is shorthand for `{ historyLimit: 10 }`. Values below `1` are clamped to `1`, decimals are floored, and omitted or non-finite values default to `50`. `configureAxon({ debug: true })` enables console transition logging whenever `ngDevMode` is not `false`.

Create `app.ts` in the same folder as `order-workflow.ts` (you will fill in the action methods in Step 3):

```typescript
import { CurrencyPipe, DatePipe } from '@angular/common';
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { Axon, configureAxon } from '@ngx-axon/core';
import { orderGraph, OrderStatus, type OrderContext } from './order-workflow';

@Component({
  selector: 'app-root',
  imports: [CurrencyPipe, DatePipe],
  templateUrl: './app.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class App {
  readonly order = Axon.create<OrderStatus, OrderContext>(
    OrderStatus.Draft,
    { id: 'ORD-2026-99', customer: 'John Doe', total: 450.0, items: 3 },
    orderGraph,
    10,
  );

  constructor() {
    configureAxon({ debug: true });
  }

  // Add the transition and undo/redo methods from Step 3 here.
}
```

> **Note:** `configureAxon()` updates global settings for every `Axon` instance in your app, so calling it once in your root `App` (or during app bootstrap) is best. For a reusable feature component, pass `{ historyLimit: 10, debug: true }` per instance instead.

### Step 3: Wire Transitions, Context Updaters, and Undo/Redo

- **Goal:** Connect component actions to `go()`, `undo()`, and `redo()`, and update `lastUpdatedAt` immutably on each transition.
- **How it works:** Every successful `go()` call records a `{ status, context }` snapshot in history (without an `updater`, it keeps the current context reference). Passing an `updater: (current: T) => T` callback lets you return a new context object. Calling `go()` after `undo()` discards any redoable future entries, while `undo()` and `redo()` restore both `status` and `context`.

Add these methods inside `App` in `app.ts`:

```typescript
  private transitionWithTimestamp(nextState: OrderStatus): void {
    this.order.go(nextState, (current) => ({
      ...current,
      lastUpdatedAt: new Date().toISOString(),
    }));
  }

  submit(): void {
    this.transitionWithTimestamp(OrderStatus.Pending);
  }

  approve(): void {
    this.transitionWithTimestamp(OrderStatus.Approved);
  }

  reject(): void {
    this.transitionWithTimestamp(OrderStatus.Rejected);
  }

  ship(): void {
    this.transitionWithTimestamp(OrderStatus.Shipped);
  }

  cancel(): void {
    this.transitionWithTimestamp(OrderStatus.Cancelled);
  }

  reset(): void {
    this.transitionWithTimestamp(OrderStatus.Draft);
  }

  undo(): void {
    this.order.undo();
  }

  redo(): void {
    this.order.redo();
  }
```

### Step 4: Bind Signals in the Template

- **Goal:** Disable invalid transition and history buttons, and render the live order status, context fields, and retained history count.
- **How it works:** Reading signals inside an `OnPush` template registers reactive dependencies so Angular updates the view automatically whenever state, context, or transition availability changes.

Create `app.html` next to `app.ts`:

```html
<div>
  <button type="button" [disabled]="!order.canUndo()" (click)="undo()">Undo</button>
  <button type="button" [disabled]="!order.canRedo()" (click)="redo()">Redo</button>
</div>

<p>Status: {{ order.state() }}</p>
<p>Customer: {{ order.context().customer }}</p>
<p>Total Amount: {{ order.context().total | currency }}</p>

@if (order.context().lastUpdatedAt; as updatedAt) {
<p>Last updated: {{ updatedAt | date: 'medium' }}</p>
} @if (order.historySize > 1) {
<p>Snapshots in history: {{ order.historySize }}</p>
}

<div>
  <button type="button" [disabled]="!order.can.Pending()" (click)="submit()">
    Submit for Approval
  </button>
  <button type="button" [disabled]="!order.can.Approved()" (click)="approve()">
    Approve Order
  </button>
  <button type="button" [disabled]="!order.can.Shipped()" (click)="ship()">Ship Now</button>
  <button type="button" [disabled]="!order.can.Rejected()" (click)="reject()">Reject</button>
  <button type="button" [disabled]="!order.can.Draft()" (click)="reset()">Return to Draft</button>
  <button type="button" [disabled]="!order.can.Cancelled()" (click)="cancel()">Cancel Order</button>
</div>

@if (order.state() === 'Shipped') {
<p>Order has been successfully dispatched!</p>
}
```

> **Note:** `order.historySize` is a plain getter returning the total number of retained snapshots in history (including redoable entries after an undo, capped at `historyLimit`)—not the current step index. It stays fresh in this template because the template also reads reactive signals (`order.state()`, `order.context()`, `order.canUndo()`).

## Edge Cases & Error Handling

- **Blocked transitions:** Actions disallowed from the current state disable their buttons via `[disabled]="!order.can.<Target>()"` and return `false` from `go()`.
- **History boundaries and branching:** Calling `undo()` at the oldest retained entry or `redo()` at the latest entry does nothing. Calling `go()` after `undo()` clears redo history (`canRedo()` becomes `false`). When history exceeds `historyLimit` (`10`), the oldest snapshot is dropped.
- **Debug logs on undo/redo:** Debug logging prints only on successful `go()` transitions—`undo()` and `redo()` do not log to the console.
- **Async or external failures:** Check which failure state is allowed from your current state before transitioning. In `orderGraph`, `Pending` can transition to `Rejected` and `Approved` can transition to `Cancelled`, while `Shipped` is terminal. You can also call `undo()` to roll back to the previous snapshot if you already moved past it, and add an optional `errorMessage?: string` field to `OrderContext` to surface failure details.

## Key Takeaways

- Declaring transitions in `AxonGraph` and binding `[disabled]="!order.can.<State>()"` enforces workflow rules in both code and UI.
- History snapshots preserve both `status` and `context` across `undo()` and `redo()` up to `historyLimit`.
- `configureAxon()` and `AxonOptions` (`debug`, `name`, `historyLimit`) provide development tracing and bounded history with minimal configuration.

---

## Navigation

- Previous: [Part 1: Introduction & Setup](./01-introduction-and-setup.md)
- Next: [Part 3: State Composition — Release Readiness Agreement](./03-state-composition-release-gate.md)
