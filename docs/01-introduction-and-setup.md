# Article 1: Introduction & Setup

## Overview & Problem Solved

`@ngx-axon/core` provides a finite state machine (FSM) API for Angular applications built around Angular signals (`signal` and `computed`). Instead of scattering boolean status flags across components or wiring heavy state containers for local workflows, consumers declare allowed state transitions and optional guards inside an `AxonGraph`, then read reactive signals for state (`state`), context (`context`), transition availability (`can` and `canGo()`), and undo/redo flags (`canUndo` and `canRedo`).

This guide is written for Angular developers consuming `@ngx-axon/core` as a dependency without modifying the library's own source files under `projects/axon`.

## Installation & Provider/Import Setup

Install `@ngx-axon/core` from npm:

```sh
npm install @ngx-axon/core
```

`@ngx-axon/core` declares peer dependencies on `@angular/common` (`^22.0.0`) and `@angular/core` (`^22.0.0`), alongside `tslib` (`^2.3.0`). Configure your consumer application as a standalone Angular app targeting Angular `22.0.0+` with your preferred Angular CLI / bundler setup and optional SSR or zoneless change detection as needed for your app.

The library does not require an `NgModule` or a `provideAxon()` function. Its public surface is exported directly from `@ngx-axon/core`:

```typescript
import {
  Axon,
  AxonGraph,
  AxonTransition,
  AxonOptions,
  AxonGlobalConfig,
  configureAxon,
  resetAxonGlobalConfig,
} from '@ngx-axon/core';
```

## Core Concepts & Minimal "Hello World" Usage

- **State (`S`) and Context (`T`):** `S` (`string | number`) models valid states; `T` holds context data stored with each state entry.
- **`AxonGraph<S, T>`:** Maps each state key to an array of allowed targets, each either a target state `S` or an object `{ to: S; guard: (context: T) => boolean }`.
- **`Axon.create(initialState, context, graph, options?)`:** Creates an `Axon` state machine instance.
- **Signals and Transitions:** Read `axon.state()` and `axon.context()` in templates or `computed()` signals, check `axon.can.<State>()` or `axon.canGo(nextState)()`, and trigger transitions with `axon.go(nextState, updater?)`, which returns `true` when allowed and `false` otherwise.

Minimal standalone component example:

```typescript
import { Component } from '@angular/core';
import { Axon, AxonGraph } from '@ngx-axon/core';

type ToggleState = 'Off' | 'On';

@Component({
  selector: 'app-power-toggle',
  standalone: true,
  template: `
    <p>State: {{ machine.state() }}</p>
    <button [disabled]="!machine.can.On()" (click)="turnOn()">Turn On</button>
    <button [disabled]="!machine.can.Off()" (click)="turnOff()">Turn Off</button>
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

## Common Setup Pitfalls

- **Forgetting `()` on `axon.can.<State>`:** `axon.can` exposes a `Signal<boolean>` for each state key. Always invoke `axon.can.<State>()` in templates and expressions.
- **Ignoring `go()`'s return value:** When a transition is disallowed by the graph or blocked by a `guard`, `go()` returns `false` without throwing and leaves `state()` and `context()` untouched.
- **Omitting `destroy()` outside an injection context:** `Axon` hooks into `DestroyRef` automatically when created inside an Angular injection context. When creating instances in plain classes, maps, or loops outside an injection context, call `axon.destroy()` during cleanup and check `axon.isDestroyed` if needed.

---

## Navigation

- Next: [Article 2: Order Workflow & History](./02-order-workflow-and-history.md)
