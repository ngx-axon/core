# 🧠 Axon

<p align="center">
  <b>The Neural Pathway for Angular State Management using Signals.</b>
</p>

<p align="center">
  <a href="https://github.com/ngx-axon/core/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/ngx-axon/core/ci.yml?branch=main&style=flat-square&logo=github&label=CI" alt="CI Status"></a>
  <a href="https://codecov.io/gh/ngx-axon/core"><img src="https://img.shields.io/codecov/c/github/ngx-axon/core/main?style=flat-square&logo=codecov" alt="Coverage"></a>
  <a href="https://www.npmjs.com/package/@ngx-axon/core"><img src="https://img.shields.io/npm/v/@ngx-axon/core?style=flat-square&logo=npm&color=red" alt="npm version"></a>
  <a href="https://www.npmjs.com/package/@ngx-axon/core"><img src="https://img.shields.io/npm/dm/@ngx-axon/core?style=flat-square" alt="npm downloads"></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="https://angular.dev"><img src="https://img.shields.io/badge/Angular-22.0%2B-dd0031?style=flat-square&logo=angular" alt="Angular Version"></a>
  <a href="https://angular.dev/guide/signals"><img src="https://img.shields.io/badge/Signals-Native-007acc?style=flat-square&logo=typescript" alt="Signals Native"></a>
  <a href="https://stackblitz.com/github/ngx-axon/core"><img src="https://img.shields.io/badge/Open%20in-StackBlitz-1389FD?style=flat-square&logo=stackblitz&logoColor=white" alt="StackBlitz"></a>
</p>

---

**Axon** is a lightweight, signal-native Finite State Machine (FSM) engineered for **Angular 22+**. It eliminates bloated state management patterns in favor of deterministic, mathematically predictable state pathways.

---

## 📋 Table of Contents

- [Key Features](#-key-features)
- [The Axon Edge (Comparison)](#-the-axon-edge-comparison)
- [Installation](#-installation)
- [Quick Start](#-quick-start)
- [Core Concepts & Advanced Usage](#-core-concepts--advanced-usage)
  - [Logic Guards](#1-logic-guards)
  - [Debugging & Pathway Tracing](#2-debugging--pathway-tracing)
  - [Memory Management & Teardown](#3-memory-management--teardown)
- [Architectural Recipes](#-architectural-recipes)
  - [1. HTTP Requests & Async Lifecycles](#1-http-requests--async-lifecycles)
  - [2. Entity & Collection Management (Row-Level Micro-Stores)](#2-entity--collection-management-row-level-micro-stores)
  - [3. Form State Integration & Guarded Submissions](#3-form-state-integration--guarded-submissions)
- [License](#-license)

---

## ✨ Key Features

- **⚡ Signal-Native:** Built specifically for Angular's zoneless future with zero RxJS overhead.
- **🛡️ Typestate Safety:** Mathematically eliminates impossible UI states at the architectural layer.
- **🔄 Multi-Instance Ready:** Instantly manage independent state for 1,000+ table rows or canvas nodes.
- **🎯 Reactive Transition Proxies:** `can` proxies automatically evaluate and disable UI triggers.
- **🔒 Automatic Memory Cleanup:** Seamlessly integrates with Angular's `DestroyRef` to prevent memory leaks.
- **📦 Micro-Footprint:** Less than 2KB gzipped with zero external dependencies.

---

## 📊 The Axon Edge (Comparison)

| Feature                 | **ngx-axon**                      | **NgRx / Redux**       | **XState**          |
| :---------------------- | :-------------------------------- | :--------------------- | :------------------ |
| **Learning Curve**      | **Minutes**                       | Weeks                  | Days                |
| **Boilerplate**         | **Ultra-Low**                     | High / Extreme         | Moderate            |
| **Performance**         | **$O(1)$ Signal Updates**         | $O(n)$ Selector Checks | Event-Bus Overhead  |
| **Multi-Instance**      | **Native** (`Axon.create()`)      | Complex Factories      | Complex Actor Model |
| **Angular Integration** | **Native Signals & `DestroyRef`** | RxJS Adapters          | Custom Wrappers     |

---

## 📦 Installation

```bash
npm install @ngx-axon/core
```

---

## 🚀 Quick Start

### 1. Define your Graph

```typescript
import { AxonGraph } from '@ngx-axon/core';

export enum FileState {
  Idle = 'Idle',
  Uploading = 'Uploading',
  Success = 'Success',
  Error = 'Error',
}

export const fileGraph: AxonGraph<FileState, { progress: number }> = {
  [FileState.Idle]: [FileState.Uploading],
  [FileState.Uploading]: [FileState.Success, FileState.Error],
  [FileState.Error]: [FileState.Uploading, FileState.Idle],
  [FileState.Success]: [FileState.Idle],
};
```

### 2. Initialize in your Component

```typescript
import { Component } from '@angular/core';
import { Axon } from '@ngx-axon/core';
import { FileState, fileGraph } from './file.graph';

@Component({
  selector: 'app-uploader',
  standalone: true,
  templateUrl: './uploader.component.html',
})
export class UploaderComponent {
  readonly axon = Axon.create(FileState.Idle, { progress: 0 }, fileGraph);

  startUpload(): void {
    if (this.axon.go(FileState.Uploading)) {
      // Execute upload logic...
    }
  }
}
```

### 3. Bind to the Reactive UI

```html
<!-- The 'can' proxy reactively checks valid transitions -->
<button [disabled]="!axon.can.Uploading()" (click)="startUpload()">Start Upload</button>

<p>Status: <strong>{{ axon.state() }}</strong></p>
```

> [!TIP]
> **How does `axon.can.Uploading()` work?**
> The `can` property uses a JavaScript Proxy to map status transitions to cached Angular `Signal<boolean>` computations. It automatically evaluates state graph rules and logic guards without triggering unnecessary change detection cycles.

---

## 🛠️ Core Concepts & Advanced Usage

### 1. Logic Guards

In addition to state topology, transitions can be restricted using context-aware guard functions.

```typescript
import { AxonGraph } from '@ngx-axon/core';

export interface PostContext {
  title: string;
  content: string;
}

export const postGraph: AxonGraph<'Draft' | 'Published', PostContext> = {
  Draft: [
    {
      to: 'Published',
      // Transition is allowed ONLY if content is non-empty
      guard: (ctx) => ctx.content.trim().length > 0,
    },
  ],
};
```

---

### 2. Debugging & Pathway Tracing

Axon includes built-in, color-coded transition tracing to help you visualize reactive signal flow without cluttering production builds.

```typescript
import { Axon } from '@ngx-axon/core';

const store = Axon.create(OrderState.Idle, { orderId: 'ORD-101', total: 49.99 }, orderGraph, {
  debug: true, // Enables color-coded console logs
  name: 'RowStore-101', // Custom identifier tag
  historyLimit: 20, // Undo/redo stack boundary
});

store.go(OrderState.Processing);
```

**Console Output:**

```text
[ngx-axon: RowStore-101] Idle ──> Processing | Context: { orderId: 'ORD-101', total: 49.99 }
```

#### Global Debug Configuration

```typescript
import { configureAxon } from '@ngx-axon/core';
import { environment } from '../environments/environment';

if (!environment.production) {
  configureAxon({ debug: true });
}
```

> [!NOTE]
> Debug loggers check Angular's `ngDevMode` flag and are completely tree-shaken in production builds.

---

### 3. Memory Management & Teardown

Dynamically created micro-stores (e.g., inside service collections or table loops) are automatically garbage-collected when created inside an Angular Injection Context.

```typescript
// Inside a Component or Directive: DestroyRef automatically hooks up cleanup
readonly store = Axon.create(State.Idle, context, graph);

// Inside a Root Service or Dynamic Array: Explicitly release references
removeRow(id: string): void {
  const store = this.rowMap.get(id);
  if (store) {
    store.destroy(); // Clears cached signals & severs graph closures
    this.rowMap.delete(id);
  }
}
```

---

## 📐 Architectural Recipes

### 1. HTTP Requests & Async Lifecycles

Eliminate impossible UI states (e.g., displaying a loading spinner and an error banner simultaneously) by modeling API lifecycles explicitly.

```typescript
import { Component } from '@angular/core';
import { Axon, AxonGraph } from '@ngx-axon/core';

export type ApiState = 'Idle' | 'Loading' | 'Success' | 'Error';

export interface User {
  readonly id: string;
  readonly name: string;
}

export interface FetchContext<T> {
  readonly data: T | null;
  readonly error: string | null;
  readonly attempts: number;
}

const apiGraph: AxonGraph<ApiState, FetchContext<User>> = {
  Idle: ['Loading'],
  Loading: ['Success', 'Error'],
  Error: ['Loading', 'Idle'],
  Success: ['Loading', 'Idle'],
};

@Component({
  selector: 'app-user-profile',
  standalone: true,
  template: `
    @if (axon.is('Loading')) {
      <p>Loading user profile (Attempt {{ axon.context().attempts }})...</p>
    }

    @if (axon.is('Success')) {
      <p>Welcome, {{ axon.context().data?.name }}!</p>
      <button (click)="fetchUser('123')">Refresh</button>
    }

    @if (axon.is('Error')) {
      <p class="error">{{ axon.context().error }}</p>
      <button (click)="fetchUser('123')">Retry</button>
    }
  `,
})
export class UserProfileComponent {
  readonly axon = Axon.create<ApiState, FetchContext<User>>(
    'Idle',
    { data: null, error: null, attempts: 0 },
    apiGraph,
    { name: 'UserProfileStore' },
  );

  async fetchUser(userId: string): Promise<void> {
    const transitioned = this.axon.go('Loading', (ctx) => ({
      ...ctx,
      attempts: ctx.attempts + 1,
      error: null,
    }));

    if (!transitioned) return; // Disallows concurrent duplicate calls

    try {
      const user = await this.mockApiCall(userId);
      this.axon.go('Success', (ctx) => ({ ...ctx, data: user }));
    } catch (err: unknown) {
      const error = err instanceof Error ? err.message : 'Failed to fetch user';
      this.axon.go('Error', (ctx) => ({ ...ctx, error }));
    }
  }

  private mockApiCall(id: string): Promise<User> {
    return new Promise((resolve) =>
      setTimeout(() => resolve({ id, name: 'Alex Developer' }), 1000),
    );
  }
}
```

---

### 2. Entity & Collection Management (Row-Level Micro-Stores)

Avoid re-rendering heavy table components by assigning an independent, lightweight state machine to each row item.

```typescript
import { Injectable } from '@angular/core';
import { Axon, AxonGraph } from '@ngx-axon/core';

export type RowState = 'Read' | 'Editing' | 'Saving' | 'Error';

export interface OrderRowContext {
  readonly id: string;
  readonly quantity: number;
  readonly price: number;
}

const rowGraph: AxonGraph<RowState, OrderRowContext> = {
  Read: ['Editing'],
  Editing: [
    'Read',
    {
      to: 'Saving',
      guard: (ctx) => ctx.quantity > 0 && ctx.price >= 0,
    },
  ],
  Saving: ['Read', 'Error'],
  Error: ['Editing', 'Read'],
};

export type RowAxon = Axon<RowState, OrderRowContext>;

@Injectable({ providedIn: 'root' })
export class OrderTableService {
  private readonly rows = new Map<string, RowAxon>();

  createRowStore(initial: OrderRowContext): RowAxon {
    const store = Axon.create<RowState, OrderRowContext>('Read', initial, rowGraph, {
      name: `OrderRow-${initial.id}`,
    });
    this.rows.set(initial.id, store);
    return store;
  }

  removeRow(id: string): void {
    const store = this.rows.get(id);
    if (store) {
      store.destroy(); // Safely disconnects signals and clears GC references
      this.rows.delete(id);
    }
  }

  clearAll(): void {
    for (const store of this.rows.values()) {
      store.destroy();
    }
    this.rows.clear();
  }
}
```

---

### 3. Form State Integration & Guarded Submissions

Decouple business transition rules from template validation by binding Angular Reactive Forms directly to an Axon state graph.

```typescript
import { Component } from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule, Validators } from '@angular/forms';
import { Axon, AxonGraph } from '@ngx-axon/core';

export type FormState = 'Pristine' | 'Editing' | 'Submitting' | 'Submitted' | 'Error';

export interface CheckoutContext {
  readonly email: string;
  readonly agreeToTerms: boolean;
}

const checkoutGraph: AxonGraph<FormState, CheckoutContext> = {
  Pristine: ['Editing'],
  Editing: [
    'Editing',
    {
      to: 'Submitting',
      guard: (ctx) => ctx.agreeToTerms && ctx.email.includes('@'),
    },
  ],
  Submitting: ['Submitted', 'Error'],
  Error: ['Editing'],
  Submitted: ['Pristine'],
};

@Component({
  selector: 'app-checkout-form',
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="submitCheckout()">
      <input type="email" formControlName="email" (input)="onFieldChange()" placeholder="Email" />

      <label>
        <input type="checkbox" formControlName="agreeToTerms" (change)="onFieldChange()" />
        I agree to terms
      </label>

      <button type="submit" [disabled]="!axon.can.Submitting()">
        @if (axon.is('Submitting')) {
          Processing...
        } @else {
          Complete Checkout
        }
      </button>
    </form>
  `,
})
export class CheckoutFormComponent {
  readonly form = new FormGroup({
    email: new FormControl('', {
      nonNullable: true,
      validators: [Validators.required, Validators.email],
    }),
    agreeToTerms: new FormControl(false, {
      nonNullable: true,
      validators: [Validators.requiredTrue],
    }),
  });

  readonly axon = Axon.create<FormState, CheckoutContext>(
    'Pristine',
    { email: '', agreeToTerms: false },
    checkoutGraph,
    { name: 'CheckoutForm' },
  );

  onFieldChange(): void {
    const raw = this.form.getRawValue();
    this.axon.go('Editing', (ctx) => ({ ...ctx, ...raw }));
  }

  async submitCheckout(): Promise<void> {
    if (!this.axon.go('Submitting')) return;

    try {
      await this.fakeApiCall();
      this.axon.go('Submitted');
    } catch {
      this.axon.go('Error');
    }
  }

  private fakeApiCall(): Promise<void> {
    return new Promise((resolve) => setTimeout(resolve, 1000));
  }
}
```

---

## 📄 License

MIT © 2026 [Marco Buschini](mailto:marco.buschini@gmail.com). Built for the future of Angular.

````

---

### 2. Automated Doc Snippet Check Script

#### `scripts/verify-doc-snippets.ts`

```typescript
import * as fs from 'node:fs';
import * as os from 'node:os';
import * as path from 'node:path';
import * as ts from 'typescript';

interface ExtractedSnippet {
  readonly file: string;
  readonly index: number;
  readonly line: number;
  readonly code: string;
}

const DOC_FILES = [
  'README.md',
  'projects/axon/README.md',
  'docs/index.md',
] as const;

const PREAMBLE = `
import { Signal, signal, computed, inject, DestroyRef } from '@angular/core';
import {
  Axon,
  AxonGraph,
  AxonTransition,
  AxonOptions,
  AxonGlobalConfig,
  configureAxon,
  resetAxonGlobalConfig,
} from '@ngx-axon/core';

declare enum OrderState {
  Idle = 'Idle',
  Processing = 'Processing',
}

declare const orderGraph: AxonGraph<
  OrderState,
  { orderId: string; total: number }
>;

declare enum State {
  Idle = 'Idle',
}

declare const context: { readonly id: string };
declare const graph: AxonGraph<State, { readonly id: string }>;

declare const environment: { readonly production: boolean };
`.trim();

function extractTsSnippets(repoRoot: string, relFile: string): ExtractedSnippet[] {
  const fullPath = path.join(repoRoot, relFile);
  const content = fs.readFileSync(fullPath, 'utf8');
  const lines = content.split(/\r?\n/);

  const snippets: ExtractedSnippet[] = [];
  let inFence = false;
  let isTsFence = false;
  let fenceStartLine = 0;
  let snippetIndex = 0;
  let buffer: string[] = [];

  for (let i = 0; i < lines.length; i++) {
    const line = lines[i] ?? '';
    const trimmed = line.trim();

    if (trimmed.startsWith('```')) {
      if (!inFence) {
        inFence = true;
        const lang = trimmed.slice(3).trim().toLowerCase();
        isTsFence = lang === 'ts' || lang === 'typescript';
        fenceStartLine = i + 2;
        buffer = [];
      } else {
        if (isTsFence) {
          snippetIndex += 1;
          snippets.push({
            file: relFile,
            index: snippetIndex,
            line: fenceStartLine,
            code: buffer.join('\n'),
          });
        }
        inFence = false;
        isTsFence = false;
        buffer = [];
      }
      continue;
    }

    if (inFence && isTsFence) {
      buffer.push(line);
    }
  }

  return snippets;
}

function normalizeSnippetForTypecheck(code: string): string {
  const lines = code.split(/\r?\n/);
  const hasTopLevelDeclaration = lines.some((line) =>
    /^\s*(export\s+)?(class|interface|enum|type|function|const|let|var)\b/.test(line)
  );

  if (hasTopLevelDeclaration) {
    return `${PREAMBLE}\n\n${code}\n`;
  }

  // Wrap bare statement/property fragments inside a helper scope for typechecking
  const indented = lines.map((line) => `  ${line}`).join('\n');
  return `${PREAMBLE}\n\nfunction __snippetScope(): void {\n${indented}\n}\nvoid __snippetScope;\n`;
}

function main(): void {
  const repoRoot = process.cwd();
  const allSnippets = DOC_FILES.flatMap((file) => extractTsSnippets(repoRoot, file));

  if (allSnippets.length === 0) {
    console.error('No TypeScript documentation snippets found to verify.');
    process.exitCode = 1;
    return;
  }

  const tempDir = fs.mkdtempSync(path.join(os.tmpdir(), 'ngx-axon-doc-snippets-'));

  try {
    const fileMap = new Map<string, { snippet: ExtractedSnippet; virtualPath: string }>();
    const rootNames: string[] = [];

    for (const snippet of allSnippets) {
      const safeName = `${snippet.file.replace(/[\\/]/g, '_')}_snippet_${snippet.index}.ts`;
      const virtualPath = path.join(tempDir, safeName);
      fs.writeFileSync(virtualPath, normalizeSnippetForTypecheck(snippet.code), 'utf8');
      fileMap.set(virtualPath, { snippet, virtualPath });
      rootNames.push(virtualPath);
    }

    const axonEntry = path.resolve(repoRoot, 'projects/axon/src/public-api.ts');
    const compilerOptions: ts.CompilerOptions = {
      target: ts.ScriptTarget.ES2022,
      module: ts.ModuleKind.ES2022,
      moduleResolution: ts.ModuleResolutionKind.Bundler,
      strict: true,
      noImplicitOverride: true,
      noPropertyAccessFromIndexSignature: true,
      noImplicitReturns: true,
      noFallthroughCasesInSwitch: true,
      skipLibCheck: true,
      experimentalDecorators: true,
      useDefineForClassFields: false,
      paths: {
        '@ngx-axon/core': [axonEntry],
        '@ngx-axon/core/*': [path.resolve(repoRoot, 'projects/axon/src/*')],
      },
      baseUrl: repoRoot,
    };

    const program = ts.createProgram(rootNames, compilerOptions);
    const diagnostics = [
      ...program.getSyntacticDiagnostics(),
      ...program.getSemanticDiagnostics(),
    ].filter((diag) => {
      if (!diag.file) return false;
      return fileMap.has(path.resolve(diag.file.fileName));
    });

    if (diagnostics.length > 0) {
      console.error(`Found ${diagnostics.length} issue(s) in documentation TypeScript snippets:\n`);
      for (const diag of diagnostics) {
        const resolvedFile = diag.file ? path.resolve(diag.file.fileName) : '';
        const entry = fileMap.get(resolvedFile);
        const message = ts.flattenDiagnosticMessageText(diag.messageText, '\n');

        if (entry && diag.file && typeof diag.start === 'number') {
          const { line, character } = diag.file.getLineAndCharacterOfPosition(diag.start);
          const docLine = entry.snippet.line + line;
          console.error(
            `  ${entry.snippet.file}:${docLine}:${character + 1} (snippet #${entry.snippet.index}) - ${message}`
          );
        } else {
          console.error(`  ${message}`);
        }
      }
      process.exitCode = 1;
      return;
    }

    console.log(
      `Verified ${allSnippets.length} TypeScript documentation snippets across ${DOC_FILES.length} files with 0 errors.`
    );
  } finally {
    fs.rmSync(tempDir, { recursive: true, force: true });
  }
}

main();
```

---

### 3. Package Script & CI Workflow

#### `package.json`

```json
{
  "name": "@ngx-axon/core",
  "version": "0.1.5",
  "author": "Marco Buschini <marco.buschini@gmail.com>",
  "license": "MIT",
  "scripts": {
    "ng": "ng",
    "start": "npm run build:lib && ng serve axon-demo",
    "build:lib": "ng build axon",
    "build:demo": "ng build axon-demo",
    "watch:lib": "ng build axon --watch",
    "test": "ng test --coverage",
    "lint": "ng lint",
    "docs:check": "node --experimental-strip-types scripts/verify-doc-snippets.ts",
    "commit": "cz",
    "prepare": "husky"
  },
  "private": true,
  "packageManager": "npm@11.12.1",
  "dependencies": {
    "@angular/common": "^22.0.8",
    "@angular/compiler": "^22.0.8",
    "@angular/core": "^22.0.8",
    "@angular/forms": "^22.0.8",
    "@angular/platform-browser": "^22.0.8",
    "@angular/router": "^22.0.8",
    "rxjs": "~7.8.0",
    "tslib": "^2.3.0"
  },
  "devDependencies": {
    "@angular/build": "^22.0.8",
    "@angular/cli": "^22.0.8",
    "@angular/compiler-cli": "^22.0.8",
    "@commitlint/cli": "^20.5.0",
    "@commitlint/config-conventional": "^20.5.0",
    "@eslint/js": "^10.0.1",
    "@vitest/coverage-v8": "^4.1.4",
    "angular-eslint": "22.1.0",
    "commitizen": "^4.3.1",
    "cz-conventional-changelog": "^3.3.0",
    "eslint": "^10.0.3",
    "git-cz": "^4.9.0",
    "husky": "^9.1.7",
    "jsdom": "^29.0.0",
    "lint-staged": "^16.4.0",
    "ng-packagr": "^22.0.2",
    "prettier": "^3.8.1",
    "typescript": "~6.0.3",
    "typescript-eslint": "8.58.2",
    "vitest": "^4.0.8"
  },
  "config": {
    "commitizen": {
      "path": "./node_modules/cz-conventional-changelog"
    }
  }
}
```

#### `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

# This is the secret sauce for free tier optimization:
# It cancels any previous runs on the same branch if you push a new commit.
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test-and-build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v6

      - name: Setup Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 24
          cache: 'npm' # Automatically caches node_modules based on package-lock.json

      - name: Install Dependencies
        run: npm ci # Faster and more reliable than 'npm install'

      - name: Lint
        run: npm run lint
        # If linting fails, the rest won't run, saving time.
        # Ensure you have a 'lint' script in package.json.

      - name: Build Library
        run: npm run build:lib
        # Building the library makes sure that the library itself can be found by the tests, which is crucial for a monorepo setup.

      - name: Verify Documentation Snippets
        run: npm run docs:check

      - name: Run Tests
        run: npm run test axon -- --watch=false
        # Since you're using Vitest, --watch=false is required for CI.

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v6
        with:
          token: ${{ secrets.CODECOV_TOKEN }} # Only needed if your repo is private, but recommended
          directory: ./coverage/
          fail_ci_if_error: true
```

---

### Verify & Edge Cases

* **Commands to run:**
  * `npm run lint`
  * `npm run build:lib`
  * `npm run docs:check`
  * `npm run test axon -- --watch=false`
* **Edge cases & integration points to check:**
  * **Root vs. package README copy step:** `deploy.sh` copies `README.md` into `projects/axon/README.md` before `npm run build:lib`, so keep both files aligned whenever updating docs.
  * **Non-`ts` blocks & HTML templates:** `scripts/verify-doc-snippets.ts` currently checks fenced `ts` and `typescript` blocks; `html` blocks (`@if`, `[disabled]`) and `bash` blocks are not Angular-template-compiled by this script.
  * **Runtime/CI availability:** `node --experimental-strip-types` is supported on Node 22.18+/24+, matching `.github/workflows/ci.yml` (`node-version: 24`).
````
