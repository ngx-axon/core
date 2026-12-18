# @ngx-axon/core Tutorial Part 3: State Composition — Release Readiness Agreement

## Scenario & Architecture

A release gate component coordinates three independent `Axon` state machines—`testsMachine`, `securityMachine`, and `approvalMachine`—representing separate readiness checks: Tests, Security, and Release Approval. The **Publish Release** button becomes active only when all three machines reach `'Ready'`.

Instead of combining every check into a single large state machine, you compose the three machines using standard Angular signals:

1. Each check owns its own `Axon` instance created with `Axon.create(...)` and a distinct `name` in `AxonOptions` for readable debug logs.
2. A `computed()` signal (`canPerformRelease`) reads `testsMachine.state()`, `securityMachine.state()`, and `approvalMachine.state()`, returning `true` only when all three equal `'Ready'`.
3. Clicking **Publish Release** invokes `publishRelease()`, which re-checks `canPerformRelease()` at runtime, records the release status, and resets each check back to `'Pending'`.

## Step-by-Step Implementation

Create a single file named `release-gate.component.ts` and add the code from Steps 1 and 2 below.

### Step 1: Define Check States and Transition Graph

- **Goal:** Model each readiness check's states (`'Pending' | 'Failed' | 'Ready'`) and allowed transitions.
- **How it works:** Sharing a single `AxonGraph<CheckState, undefined>` across multiple `Axon.create(...)` calls reuses the transition rules while keeping each machine's state and history isolated.

```typescript
import { ChangeDetectionStrategy, Component, computed, signal } from '@angular/core';
import { Axon, type AxonGraph } from '@ngx-axon/core';

type CheckState = 'Pending' | 'Failed' | 'Ready';

const checkGraph: AxonGraph<CheckState, undefined> = {
  Pending: ['Ready', 'Failed'],
  Failed: ['Pending', 'Ready'],
  Ready: ['Pending', 'Failed'],
};
```

### Step 2: Instantiate the Machines and Compose Agreement

- **Goal:** Create `testsMachine`, `securityMachine`, and `approvalMachine`, derive `canPerformRelease` from their `.state()` signals, and wire up the template.
- **How it works:** `computed()` tracks every `.state()` signal read inside its expression and recomputes automatically whenever any of the three machines transitions.

Append the component below `checkGraph` in `release-gate.component.ts`:

```typescript
@Component({
  selector: 'app-release-gate',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div>
      <p>Tests: {{ testsMachine.state() }}</p>
      <button
        type="button"
        [disabled]="!testsMachine.can.Ready()"
        (click)="testsMachine.go('Ready')"
      >
        Pass Tests
      </button>
      <button
        type="button"
        [disabled]="!testsMachine.can.Failed()"
        (click)="testsMachine.go('Failed')"
      >
        Fail Tests
      </button>
      <button
        type="button"
        [disabled]="!testsMachine.can.Pending()"
        (click)="testsMachine.go('Pending')"
      >
        Reset
      </button>

      <p>Security: {{ securityMachine.state() }}</p>
      <button
        type="button"
        [disabled]="!securityMachine.can.Ready()"
        (click)="securityMachine.go('Ready')"
      >
        Pass Security
      </button>
      <button
        type="button"
        [disabled]="!securityMachine.can.Failed()"
        (click)="securityMachine.go('Failed')"
      >
        Fail Security
      </button>
      <button
        type="button"
        [disabled]="!securityMachine.can.Pending()"
        (click)="securityMachine.go('Pending')"
      >
        Reset
      </button>

      <p>Release Approval: {{ approvalMachine.state() }}</p>
      <button
        type="button"
        [disabled]="!approvalMachine.can.Ready()"
        (click)="approvalMachine.go('Ready')"
      >
        Approve Release
      </button>
      <button
        type="button"
        [disabled]="!approvalMachine.can.Failed()"
        (click)="approvalMachine.go('Failed')"
      >
        Block Release
      </button>
      <button
        type="button"
        [disabled]="!approvalMachine.can.Pending()"
        (click)="approvalMachine.go('Pending')"
      >
        Reset
      </button>
    </div>

    <button type="button" [disabled]="!canPerformRelease()" (click)="publishRelease()">
      Publish Release
    </button>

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

Import `ReleaseGateComponent` into your parent component's `imports` array and render `<app-release-gate />`.

> **Tip:** To see the `name` labels in console logs (for example, `[ngx-axon: TestsCheck] Pending ──> Ready | Context: undefined`), enable debug mode either globally via `configureAxon({ debug: true })` (see [Part 2](./02-order-workflow-and-history.md)) or per machine via `{ name: 'TestsCheck', debug: true }`.

### Step 3: How the Guard and Reset Work

No extra code is needed—notice how `publishRelease()` and `resetChecksToPending()` in Step 2 protect the release action:

- **Runtime guard:** Checking `if (!this.canPerformRelease()) return;` prevents publishing even if `publishRelease()` is called programmatically (or if the button's `disabled` attribute is bypassed).
- **Automatic relock:** Calling `go('Pending')` on each machine inside `resetChecksToPending()` immediately flips `canPerformRelease()` back to `false` once the release is published.

## Edge Cases & Error Handling

- **Incomplete agreement:** If any of `testsMachine`, `securityMachine`, or `approvalMachine` is in `'Pending'` or `'Failed'`, `canPerformRelease()` stays `false` and **Publish Release** remains disabled.
- **Agreement broken before publishing:** Because `checkGraph` allows `'Ready'` to transition to `'Pending'` or `'Failed'`, reverting or failing any check immediately recomputes `canPerformRelease()` to `false`.
- **Release or deployment failure:** If your release call throws or fails, record a failure message in `releaseStatus` and transition the affected machine to `'Failed'` via `go('Failed')` (instead of resetting it to `'Pending'`) so the gate stays locked until the issue is resolved.

## Key Takeaways

- Composing separate `Axon` instances through `computed()` keeps each machine's state graph small while gating shared actions on multi-machine agreement.
- Distinct `name` options (`TestsCheck`, `SecurityCheck`, `ReleaseApprovalCheck`) make multi-machine transition logs easy to distinguish when debug logging is enabled.
- Re-checking `canPerformRelease()` inside `publishRelease()` protects the action even when called programmatically.

---

## Navigation

- Previous: [Part 2: Order Workflow & History](./02-order-workflow-and-history.md)
- Start of series: [Part 1: Introduction & Setup](./01-introduction-and-setup.md)
