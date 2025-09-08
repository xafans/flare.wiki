# Getting Started

## 📦 Installation

```bash
npm install flare
# or
yarn add flare
# or
pnpm add flare
````

## 🚀 Quick Start

```ts
import { flare } from "flare";

// Register a handler
flare.catch("userLogin", (user) => {
  console.log(`User logged in: ${user.name}`);
});

// Fire an event
flare.fire("userLogin", { id: "123", name: "Alice" });
```
