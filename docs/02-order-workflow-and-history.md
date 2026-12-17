# # ngx-axon/core Tutorial Part 2: Complex Real-World Example &mdash; Order Workflow & History

## Scenario & Architecture

An order management component (`App` in `projects/axon-demo/src/app/app.ts` and `app.html`) guides an order through `Draft`, `Pending`, `Approved`, `Rejected`, `Shipped`, and `Cancelled`, with undo and redo history controls.

The consumer component coordinates:

1. An `OrderStatus` enum and `OrderContext` interface.
2. An `AxonGraph<OrderStatus, OrderContext>` declaring valid transitions (using `[]` for terminal states `Shipped` and `Cancelled`).
3. An `Axon` machine created via `Axon.create()` with a `historyLimit` of `10` and `configureAxon({ debug: true })` enabled in the constructor.
4. Methods calling `go()`, `undo()`, and `redo()`, wired to template bindings reading `order.state()`, `order.context()`, `order.historySize`, `order.can.<State>()`, `order.canUndo()`, and `order.canRedo()`.

## Step-by-Step Implementation Walkthrough

### Step 1: Define States, Context, and Graph

- **Goal:** Declare the order states, order context fields, and allowed transitions.
- **Angular & Library Mechanics:** `AxonGraph<OrderStatus, OrderContext>` types keys with `Partial<Record<S, readonly AxonTransition<S, T>[]>>` so terminal states map cleanly to `[]`.

```typescript
enum OrderStatus {
  Draft = 'Draft',
  Pending = 'Pending',
  Approved = 'Approved',
  Rejected = 'Rejected',
  Shipped = 'Shipped',
  Cancelled = 'Cancelled',
}

interface OrderContext {
  id: string;
  customer: string;
  total: number;
  items: number;
  lastUpdatedAt?: string;
}

const orderGraph: AxonGraph<OrderStatus, OrderContext> = {
  [OrderStatus.Draft]: [OrderStatus.Pending, OrderStatus.Cancelled],
  [OrderStatus.Pending]: [OrderStatus.Approved, OrderStatus.Rejected],
  [OrderStatus.Approved]: [OrderStatus.Shipped, OrderStatus.Cancelled],
  [OrderStatus.Rejected]: [OrderStatus.Draft, OrderStatus.Cancelled],
  [OrderStatus.Shipped]: [],
  [OrderStatus.Cancelled]: [],
};
```

### Step 2: Instantiate `Axon` and Enable Debug Logging

- **Goal:** Create the machine with initial state, context, transition graph, and history limit, and enable debug logging.
- **Angular & Library Mechanics:** Passing a number (`10`) as the fourth argument sets `historyLimit` (clamped to at least `1`, defaulting to `50` when omitted or non-finite). `configureAxon({ debug: true })` enables console transition logging when `ngDevMode` is not `false`.

```typescript
import { Component, ChangeDetectionStrategy } from '@angular/core';
import { CommonModule } from '@angular/common';
import { Axon, AxonGraph, configureAxon } from '@ngx-axon/core';
import { orderGraph, OrderContext, OrderStatus} from 'the file you saved the previous block in'

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule],
  templateUrl: './app.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  styleUrl: './app.scss',
})
export class App {
  private readonly orderGraph = orderGraph;  // Defined in the block above

  readonly order = Axon.create<OrderStatus, OrderContext>(
    OrderStatus.Draft,
    { id: 'ORD-2026-99', customer: 'John Doe', total: 450.0, items: 3 } as OrderContext,
    this.orderGraph,
    10,
  );

  constructor() {
    configureAxon({ debug: true });
  }
```

### Step 3: Wire Transitions, Context Updaters, and Undo/Redo

- **Goal:** Connect component actions to `go()`, `undo()`, and `redo()`, and update context immutably when transitioning.
- **Angular & Library Mechanics:** Passing an `updater: (current: T) => T` callback to `go(nextState, updater)` records `{ status, context }` snapshots in history. Calling `go()` after `undo()` discards redoable future entries, while `undo()` and `redo()` restore both `status` and `context`.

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

  canUndo = this.order.canUndo;
  canRedo = this.order.canRedo;
}
```

### Step 4: Bind Signals in the Template

- **Goal:** Disable invalid transition and history buttons, and render live order status, context fields, and workflow step count.
- **Angular & Library Mechanics:** Calling signal getters inside an `OnPush` template registers reactive dependencies so the view updates when state, context, or transition checks change.

```html
<button [disabled]="!order.canUndo()" (click)="undo()">Undo</button>
<button [disabled]="!order.canRedo()" (click)="redo()">Redo</button>

<p>Status: {{ order.state() }}</p>
<p>Customer: {{ order.context().customer }}</p>
<p>Total Amount: {{ order.context().total | currency }}</p>

@if (order.historySize > 1) {
<div>Step {{ order.historySize }} of workflow</div>
}

<button [disabled]="!order.can.Pending()" (click)="submit()">Submit for Approval</button>
<button [disabled]="!order.can.Approved()" (click)="approve()">Approve Order</button>
<button [disabled]="!order.can.Shipped()" (click)="ship()">Ship Now</button>

@if (order.state() === 'Shipped') {
<div>Order has been successfully dispatched!</div>
}
```

## Edge Cases & Error Handling

- **Blocked transitions:** Actions not permitted from the current state disable their buttons via `[disabled]="!order.can.<Target>()"` and return `false` from `go()`.
- **History boundaries and branching:** Calling `undo()` at the oldest retained entry or `redo()` at the latest entry does nothing; calling `go()` after `undo()` clears redo history (`canRedo()` becomes `false`).
- **Async or external failures:** If an external request or shipment step fails in your application service, transition to `Rejected` or `Cancelled` via `transitionWithTimestamp(...)` and keep `lastUpdatedAt` or error metadata in `OrderContext` so reviewers can undo back to the prior snapshot if needed.

## Integration Takeaways

- Declaring transitions in `AxonGraph` and binding `[disabled]="!order.can.<State>()"` prevents invalid transitions in both code and UI.
- History snapshots preserve both `status` and `context` across `undo()` and `redo()` up to `historyLimit`.
- `configureAxon()` and `AxonOptions` (`debug`, `name`, `historyLimit`) support tracing and bounded history without altering library internals.

---

## Navigation

- Previous: [Article 1: Introduction & Setup](./01-introduction-and-setup.md)
- Next: [Article 3: State Composition — Release Readiness Agreement](./03-state-composition-release-gate.md)
