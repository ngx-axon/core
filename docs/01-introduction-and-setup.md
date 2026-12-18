# @ngx-axon/core Tutorial Part 1: Introduction & Setup

## Overview

`@ngx-axon/core` provides a lightweight finite state machine (FSM) API built directly on Angular signals (`signal` and `computed`).

Instead of scattering boolean status flags across components or setting up heavy state containers for local workflows, you declare allowed transitions and optional guards in an `AxonGraph`. From there, you read reactive signals for:

- **State & context:** `state()` and `context()`
- **Transition availability:** `can.<State>()` and `canGo(nextState)()`
- **Undo/redo history:** `canUndo()` and `canRedo()`

**Prerequisites:** Angular `22.0.0+` and basic familiarity with standalone components and Angular signals.

## Installation & Imports

Install `@ngx-axon/core` from npm:

```sh
npm install @ngx-axon/core
```

`@ngx-axon/core` requires `@angular/common` (`^22.0.0`) and `@angular/core` (`^22.0.0`) as peer dependencies (and installs `tslib` `^2.3.0` automatically as a dependency). It works with standalone components, zone-based or zoneless change detection, and SSR.

No `NgModule` or `provideAxon()` provider function is required. Import only what you need from `@ngx-axon/core` (the full public API is shown below):

```typescript
import {
  Axon,
  type AxonGraph,
  type AxonTransition,
  type AxonOptions,
  type AxonGlobalConfig,
  configureAxon,
  resetAxonGlobalConfig,
} from '@ngx-axon/core';
```

## Core Concepts

- **State (`S`) and Context (`T`):** `S` (`string | number`) models your valid states; prefer string union types or string enums so `axon.can.<State>()` works cleanly. `T` holds optional context data stored alongside each state (use `undefined` when you do not need context).
- **`AxonGraph<S, T>`:** Maps each state key to an array of allowed targets (`Readonly<Partial<Record<S, readonly AxonTransition<S, T>[]>>>`). Each target is either a state value `S` or a guarded transition `{ to: S; guard: (context: T) => boolean }`. Omitting a state key or mapping it to `[]` makes it a terminal state.
- **`Axon.create(initialState, context, graph, options?)`:** Creates an `Axon` instance. The optional fourth argument accepts either a `historyLimit` number or an `AxonOptions` object (`{ debug?, historyLimit?, name? }`).
- **Signals & Transitions:** Read `axon.state()` and `axon.context()` in templates or `computed()` signals, check `axon.can.<State>()` or `axon.canGo(nextState)()`, and trigger transitions with `axon.go(nextState, updater?)`. `go()` returns `true` if the transition succeeded and `false` if it was disallowed or blocked by a guard.

## Minimal "Hello World" Example

Create a standalone component in `power-toggle.component.ts` (in Angular 19+, components are standalone by default, so `standalone: true` is optional):

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { Axon, type AxonGraph } from '@ngx-axon/core';

type ToggleState = 'Off' | 'On';

@Component({
  selector: 'app-power-toggle',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <p>State: {{ machine.state() }}</p>
    <button type="button" [disabled]="!machine.can.On()" (click)="turnOn()">Turn On</button>
    <button type="button" [disabled]="!machine.can.Off()" (click)="turnOff()">Turn Off</button>
  `,
})
export class PowerToggleComponent {
  private readonly graph: AxonGraph<ToggleState, undefined> = {
    Off: ['On'],
    On: ['Off'],
  };

  readonly machine = Axon.create<ToggleState, undefined>('Off', undefined, this.graph);

  turnOn(): void {
    this.machine.go('On');
  }

  turnOff(): void {
    this.machine.go('Off');
  }
}
```

Import `PowerToggleComponent` into your parent component's `imports` array and render `<app-power-toggle />`. When the machine starts in `'Off'`, **Turn Off** is disabled automatically and **Turn On** is enabled.

### Optional: Adding a Guard

To allow a transition only when a condition holds, attach a `guard` function that inspects the current context:

```typescript
import { Axon, type AxonGraph } from '@ngx-axon/core';

type DoorState = 'Closed' | 'Open';
interface DoorContext {
  readonly isLocked: boolean;
}

const doorGraph: AxonGraph<DoorState, DoorContext> = {
  Closed: [{ to: 'Open', guard: (ctx) => !ctx.isLocked }],
  Open: ['Closed'],
};

const door = Axon.create<DoorState, DoorContext>('Closed', { isLocked: true }, doorGraph);
door.can.Open(); // false (locked)
door.go('Open'); // false (stays in 'Closed')
```

> **Note:** If you create a machine like `door` outside a component or service injection context (for example, in a standalone script or unit test), call `door.destroy()` when you are done with it.

## Common Setup Pitfalls

- **Forgetting `()` on `axon.can.<State>`:** `axon.can` exposes a `Signal<boolean>` for each state key. Because a function reference is always truthy in JavaScript, `!machine.can.On` always evaluates to `false` and leaves the button enabled. Always invoke `machine.can.On()`.
- **Ignoring `go()`'s return value:** When a transition is disallowed by the graph or blocked by a guard, `go()` returns `false` without throwing and leaves `state()` and `context()` unchanged.
- **Omitting `destroy()` outside an injection context:** `Axon` registers with Angular's `DestroyRef` automatically when created inside an injection context (such as a component/service field initializer or constructor). When creating instances outside one (such as `ngOnInit`, event handlers, plain classes, maps, loops, or unit tests), call `axon.destroy()` during cleanup. `destroy()` is safe to call more than once; after destruction, `axon.isDestroyed` is `true` and `go()`, `can`, and `canGo()` all return `false`.
- **Mutating context in place:** Because `Axon` stores `{ status, context }` snapshots in history, always return a new object from `go()`'s `updater` callback (for example, `(ctx) => ({ ...ctx, count: ctx.count + 1 })`) instead of mutating `ctx` directly.
- **Using numeric states with `axon.can`:** JavaScript `Proxy` keys are always strings, so `axon.can[0]()` will not match a numeric state `0`. Prefer string unions or string enums, or use `axon.canGo(0)()` for numeric states.

---

## Navigation

- Next: [Part 2: Order Workflow & History](./02-order-workflow-and-history.md)
