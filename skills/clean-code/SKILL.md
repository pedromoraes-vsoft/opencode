---
name: clean-code
description: Aplica princípios de clean code em Vue 3, TypeScript e C#/.NET. Use ao escrever, refatorar ou revisar código. Sem comentários, sem variáveis intermediárias desnecessárias, estados como strings semânticas.
---

# Clean Code

## Princípios Fundamentais

### 1. Código sem comentários
Nunca adicione comentários para explicar o que o código faz.
Se precisar de um comentário, é sinal de que o código precisa ser reescrito.
Nomes de funções, variáveis e tipos devem ser autoexplicativos.

```ts
// ❌ Errado
// Verifica se o usuário está autenticado
if (user.token && user.expiresAt > Date.now()) { ... }

// ✅ Certo
if (isUserSessionValid(user)) { ... }
```

---

### 2. Sem variáveis intermediárias desnecessárias
Prefira comparações diretas com strings de estado descritivas.
Use literais de string semânticas no lugar de variáveis booleanas ou numéricas temporárias.

```ts
// ❌ Errado
const isStepNone = step === null
const isStepStart = step === "start"
if (isStepNone || isStepStart) { ... }

// ✅ Certo
if (step === "none" || step === "start") { ... }
```

```ts
// ❌ Errado
const step1 = validateForm()
const step2 = sanitizeData(step1)
saveToDatabase(step2)

// ✅ Certo
saveToDatabase(sanitizeData(validateForm()))
```

---

### 3. Estados como strings semânticas
Use strings descritivas para representar estado: `"none"`, `"start"`, `"loading"`, `"success"`, `"error"`, `"idle"`.
Em TypeScript, sempre tipar com union types.

```ts
// ✅ Certo
type UploadStatus = "idle" | "uploading" | "success" | "error"
const status = ref<UploadStatus>("idle")

if (status.value === "uploading") { ... }
```

```csharp
// ✅ Certo em C#
return order.Status switch {
    "pending" => ProcessPending(order),
    "paid"    => ProcessPaid(order),
    _         => throw new InvalidOperationException()
};
```

---

### 4. Nomes descritivos e intencionais
Nomes devem revelar intenção. Evite abreviações, exceto as universalmente conhecidas (`id`, `url`, `dto`).

```ts
// ❌ Errado
const d = new Date()
const u = users.filter(x => x.active)

// ✅ Certo
const createdAt = new Date()
const activeUsers = users.filter(user => user.isActive)
```

---

### 5. Funções com uma responsabilidade
Uma função deve fazer uma coisa apenas.
Se o nome precisar de "e" (`validateAndSave`), separe em duas.

```ts
// ❌ Errado
function validateAndSaveUser(user: User) { ... }

// ✅ Certo
function validateUser(user: User) { ... }
function saveUser(user: User) { ... }
```

---

### 6. Early return / Guard clauses
Evite aninhamento profundo. Retorne cedo quando a condição não for satisfeita.

```ts
// ❌ Errado
function processOrder(order: Order) {
  if (order) {
    if (order.items.length > 0) {
      if (order.isPaid) {
        // lógica principal
      }
    }
  }
}

// ✅ Certo
function processOrder(order: Order) {
  if (!order) return
  if (order.items.length === 0) return
  if (!order.isPaid) return

  // lógica principal
}
```

---

### 7. Vue 3 — Composition API
Prefira `<script setup>` sempre.
Extraia lógica para composables quando o bloco setup ficar grande.
Nomes de composables: `use` + substantivo descritivo (`useOrderFlow`, `useAuthSession`).

---

### 8. C# / .NET Core
Use pattern matching e expressões `switch` modernas.
Nomes de métodos em PascalCase, variáveis em camelCase.
Prefira expressões ao invés de variáveis intermediárias.