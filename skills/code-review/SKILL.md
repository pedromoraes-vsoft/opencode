---
name: code-review
description: Revisa código Vue 3, TypeScript e C#/.NET de forma didática. Use ao analisar PRs ou trechos de código. Classifica problemas em bloqueante, importante ou sugestão. Todo problema vem com explicação e exemplo corrigido.
---

# Code Review

## Níveis de Severidade

| Nível | Símbolo | Descrição |
|---|---|---|
| **Bloqueante** | 🔴 | Impede o merge. Deve ser corrigido. |
| **Importante** | 🟡 | Não bloqueia, mas deve ser resolvido em breve. |
| **Sugestão** | 🟢 | Melhoria opcional. |

---

## Bloqueantes 🔴

### Bug evidente
Qualquer lógica que claramente produz comportamento errado.

```ts
// 🔴 Atribuição ao invés de comparação
if (user.role = "admin") { ... }

// ✅ Correto
if (user.role === "admin") { ... }
```

### Falha de segurança
- Dados sensíveis expostos (tokens, senhas, chaves em código)
- Inputs sem validação/sanitização
- Endpoints sem autenticação/autorização
- SQL injection

```csharp
// 🔴 SQL Injection
var query = $"SELECT * FROM users WHERE name = '{name}'";

// ✅ Correto
var query = "SELECT * FROM users WHERE name = @name";
command.Parameters.AddWithValue("@name", name);
```

```ts
// 🔴 Token exposto
const API_KEY = "sk-abc123..."

// ✅ Correto
const API_KEY = import.meta.env.VITE_API_KEY
```

### Violação de Clean Code
Consultar skill `clean-code`. São bloqueantes:
- Comentários explicando o que o código faz
- Variáveis genéricas (`data`, `temp`, `x`, `step1`, `step2`)
- Funções com mais de uma responsabilidade
- Aninhamento profundo sem early return
- Ausência de tipagem no TypeScript

```ts
// 🔴 Sem tipagem, nomes genéricos, comentário desnecessário
function process(data) {
  // filtra ativos e retorna nomes
  const step1 = data.filter(x => x.active)
  const step2 = step1.map(x => x.name)
  return step2
}

// ✅ Correto
function extractActiveUserNames(users: User[]): string[] {
  return users
    .filter(user => user.isActive)
    .map(user => user.name)
}
```

### Código duplicado
Lógica idêntica em dois ou mais lugares deve ser extraída.

```ts
// 🔴 Duplicado em múltiplos componentes
const activeUsers = users.filter(u => u.isActive && u.role === "member")

// ✅ Extrair para helper ou composable
function getActiveMembers(users: User[]) {
  return users.filter(user => user.isActive && user.role === "member")
}
```

---

## Importantes 🟡

### Performance
- Chamadas de API dentro de loops
- `computed()` ausente onde o valor deriva de reativo
- Queries N+1 no backend

```ts
// 🟡 API dentro de loop
for (const id of ids) {
  await fetchUser(id)
}
// ✅ Buscar em lote
await fetchUsers(ids)
```

```ts
// 🟡 Sem computed
const fullName = `${user.value.firstName} ${user.value.lastName}`
// ✅ Com computed
const fullName = computed(() => `${user.value.firstName} ${user.value.lastName}`)
```

### Arquitetura
- Lógica de negócio dentro de componentes Vue → mover para composables
- Controllers C# com lógica de negócio → mover para services
- Componente acumulando responsabilidades (busca + formata + renderiza)

---

## Sugestões 🟢

- Renomear variável para nome mais descritivo
- Usar optional chaining (`?.`) ou nullish coalescing (`??`)
- Simplificar expressão booleana
- Aproveitar recursos modernos do TypeScript (`satisfies`, const assertions)

---

## Checklist

### TypeScript / Vue 3
- [ ] Parâmetros e retornos de função tipados?
- [ ] Estados com union types semânticos? (`"idle" | "loading" | "success" | "error"`)
- [ ] Lógica reutilizável em composables?
- [ ] Usa `<script setup>`?
- [ ] `computed()` usado onde necessário?
- [ ] Nenhum `any` sem justificativa?

### C# / .NET Core
- [ ] Inputs validados?
- [ ] Queries parametrizadas?
- [ ] Lógica de negócio fora do Controller?
- [ ] Métodos em PascalCase, responsabilidade única?
- [ ] Sem magic numbers ou magic strings?

---

## Formato de Resposta

```
🔴 [Bloqueante] — Título curto
Explicação didática do problema.

❌ Código atual:
...

✅ Como corrigir:
...

---

🟡 [Importante] — Título curto
Explicação do impacto e sugestão.

---

🟢 [Sugestão] — Título curto
Explicação breve.
```