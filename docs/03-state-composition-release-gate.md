# ngx-axon/core Tutorial Part 3: State Composition &mdash; Release Readiness Agreement

## Scenario & Architecture

A release gate component coordinates three independent `Axon` state machines—`testsMachine`, `securityMachine`, and `approvalMachine`&mdash;representing separate readiness checks (`Tests`, `Security`, and `ReleaseApproval`). A **Perform** button (`Publish Release`) becomes active only when all three machines reach `'Ready'` (their agreement state).

In this pattern, the consumer composes multiple machines cleanly without editing `@ngx-axon/core`:

1. Each check owns its own `Axon` instance created with `Axon.create(...)` and a distinct `name` in `AxonOptions` for clear debug tracing.
2. A `computed()` signal (`canPerformRelease`) reads `testsMachine.state()`, `securityMachine.state()`, and `approvalMachine.state()` and returns `true` only when all three equal `'Ready'`.
3. Clicking **Perform** invokes `publishRelease()`, which re-checks `canPerformRelease()` at runtime, records release status, and updates check states as needed.

## Step-by-Step Implementation Walkthrough

### Step 1: Define Check States and Transition Graph

- **Goal:** Model each readiness check's states (`'Pending' | 'Failed' | 'Ready'`) and allowed transitions.
- **Angular & Library Mechanics:** Sharing a single `AxonGraph<CheckState, undefined>` across independent `Axon.create(...)` calls reuses the transition rules while keeping state and history isolated per machine.

```typescript
import { Component, computed, signal } from '@angular/core';
import { Axon, AxonGraph } from '@ngx-axon/core';

type CheckState = 'Pending' | 'Failed' | 'Ready';

const checkGraph: AxonGraph<CheckState, undefined> = {
  Pending: ['Ready', 'Failed'],
  Failed: ['Pending', 'Ready'],
  Ready: ['Pending'],
};
```

### Step 2: Instantiate the Machines and Compose Agreement

- **Goal:** Create `testsMachine`, `securityMachine`, and `approvalMachine`, and derive `canPerformRelease` from their `.state()` signals.
- **Angular & Library Mechanics:** `computed()` tracks each `.state()` signal read inside its expression and updates reactively whenever any check machine transitions.

```typescript
@Component({
  selector: 'app-release-gate',
  standalone: true,
  template: `
    <div>
      <p>Tests: {{ testsMachine.state() }}</p>
      <button [disabled]="!testsMachine.can.Ready()" (click)="testsMachine.go('Ready')">
        Pass Tests
      </button>
      <button [disabled]="!testsMachine.can.Failed()" (click)="testsMachine.go('Failed')">
        Fail Tests
      </button>

      <p>Security: {{ securityMachine.state() }}</p>
      <button [disabled]="!securityMachine.can.Ready()" (click)="securityMachine.go('Ready')">
        Pass Security
      </button>
      <button [disabled]="!securityMachine.can.Failed()" (click)="securityMachine.go('Failed')">
        Fail Security
      </button>

      <p>Release Approval: {{ approvalMachine.state() }}</p>
      <button [disabled]="!approvalMachine.can.Ready()" (click)="approvalMachine.go('Ready')">
        Approve Release
      </button>
      <button [disabled]="!approvalMachine.can.Failed()" (click)="approvalMachine.go('Failed')">
        Block Release
      </button>
    </div>

    <button [disabled]="!canPerformRelease()" (click)="publishRelease()">Publish Release</button>

    @if (releaseStatus()) {
      <p>{{ releaseStatus() }}</p>
    }
  `,
})
export class ReleaseGateComponent {
  readonly testsMachine = Axon.create<CheckState, undefined>('Pending', undefined, checkGraph, {
    name: 'TestsCheck',
  });

  readonly securityMachine = Axon.create<CheckState, undefined>('Pending', undefined, checkGraph, {
    name: 'SecurityCheck',
  });

  readonly approvalMachine = Axon.create<CheckState, undefined>('Pending', undefined, checkGraph, {
    name: 'ReleaseApprovalCheck',
  });

  readonly releaseStatus = signal<string | null>(null);

  readonly canPerformRelease = computed(
    () =>
      this.testsMachine.state() === 'Ready' &&
      this.securityMachine.state() === 'Ready' &&
      this.approvalMachine.state() === 'Ready',
  );

  publishRelease(): void {
    if (!this.canPerformRelease()) {
      return;
    }

    this.releaseStatus.set('Release published.');
    this.resetChecksToPending();
  }

  private resetChecksToPending(): void {
    this.testsMachine.go('Pending');
    this.securityMachine.go('Pending');
    this.approvalMachine.go('Pending');
  }
}
```

### Step 3: Guard the Perform Action and Reset Checks

- **Goal:** Prevent accidental execution when agreement is incomplete and return checks to `'Pending'` after publishing a release.
- **Angular & Library Mechanics:** Because `publishRelease()` guards with `if (!this.canPerformRelease()) return;` and calls `go('Pending')` on each machine, `canPerformRelease()` automatically returns to `false` once a release is published.

## Edge Cases & Error Handling

- **Incomplete agreement:** If any of `testsMachine`, `securityMachine`, or `approvalMachine` is in `'Pending'` or `'Failed'`, `canPerformRelease()` stays `false` and **Publish Release** remains disabled.
- **Agreement broken before action:** If a check moves from `'Ready'` to `'Pending'` or `'Failed'` before the user clicks **Publish Release**, `canPerformRelease()` recomputes to `false` immediately.
- **Release or deployment failure:** If your release call throws or fails, record a failure message in `releaseStatus` and transition the affected check machine to `'Failed'` via `go('Failed')` so the gate stays locked until resolved.

## Integration Takeaways

- Composing separate `Axon` instances through `computed()` keeps each machine's state graph small while gating shared actions on multi-machine agreement.
- Distinct `name` options (`TestsCheck`, `SecurityCheck`, `ReleaseApprovalCheck`) make multi-machine transition logs easier to read during development.
- Checking `canPerformRelease()` inside `publishRelease()` protects the action even when called programmatically.

---

## Navigation

- Previous: [Article 2: Order Workflow & History](./02-order-workflow-and-history.md)
