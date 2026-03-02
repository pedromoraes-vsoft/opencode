---
name: git
description: |-
  Gerencia fluxo Git completo: commits semânticos, push e criação de PRs com template obrigatório.
  Use quando for fazer commit, push ou abrir PR.
  Exemplos:
  - user: "faz o commit das alterações" → commit semântico + push
  - user: "abre um PR" → cria PR preenchendo template obrigatório
  - user: "commita e sobe" → commit + push automático
---

# Git Workflow

## 1. Commits

Sempre usar **Conventional Commits**:

```
<type>(<scope>): <descrição curta no imperativo>
```

### Tipos permitidos

| Tipo | Quando usar |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `refactor` | Refatoração sem mudança de comportamento |
| `style` | Formatação, sem mudança de lógica |
| `docs` | Documentação |
| `test` | Adição ou correção de testes |
| `chore` | Tarefas de build, configs, dependências |
| `perf` | Melhoria de performance |

### Regras
- Descrição em **inglês**, no imperativo (`adiciona`, `corrige`, `remove`)
- Máximo 72 caracteres na primeira linha
- Sem ponto final
- Scope opcional, mas use quando ajudar a localizar (`feat(auth):`, `fix(cart):`)

```bash
# ✅ Correto
git commit -m "feat(auth): adiciona autenticação via OAuth2"
git commit -m "fix(cart): corrige cálculo de desconto para cupons expirados"
git commit -m "refactor(user): extrai lógica de validação para composable"

# ❌ Errado
git commit -m "ajustes"
git commit -m "WIP"
git commit -m "corrigindo bug"
```

---

## 2. Push

Sempre verificar a branch atual antes do push:

```bash
git status
git push origin <branch-atual>
```

- Nunca fazer push direto na `main` ou `master`
- Branch de feature deve seguir o padrão: `<type>/<descricao-curta>`

```bash
# ✅ Exemplos de nomes de branch
feat/oauth2-authentication
fix/cart-discount-calculation
refactor/user-validation-composable
```

---

## 3. Pull Request

### OBRIGATÓRIO — usar exatamente este template:

```markdown
# <título claro e objetivo do PR>

# Descrição
<!-- Por favor, inclua um resumo do que foi alterado e qual é o objetivo das mudanças. -->

# Tipo de Mudança
<!-- Marque com um 'x' as opções que se aplicam: -->
- [ ] Bugfix
- [ ] Nova funcionalidade
- [ ] Melhorias
- [ ] Refatoração
- [ ] Documentação
- [ ] Outros (especifique)

# Como foi testado?
<!-- Descreva os testes realizados para verificar as mudanças. Liste os passos para que possamos reproduzir. -->

# Checklist:
<!-- Marque com um 'x' as opções que se aplicam: -->
- [ ] Meu código segue as guidelines do projeto.
- [ ] Eu fiz uma auto-revisão do meu código.
- [ ] Eu comentei meu código, especialmente em áreas difíceis de entender.
- [ ] Eu fiz as mudanças correspondentes na documentação.
- [ ] Eu adicionei testes que provam que minha correção é eficaz ou que minha funcionalidade funciona.
- [ ] Testes novos e existentes passaram.
- [ ] Foi realizado o merge da master para o branch do desenvolvimento.

# Informações Adicionais
<!-- Adicione qualquer outra informação que seja relevante para o entendimento deste pull request. -->
```

### Regras do PR
- O **título** deve ser claro e resumir o que foi feito (não usar o nome da branch)
- Marcar com `x` apenas os itens do checklist que realmente se aplicam: `- [x]`
- Preencher **todos** os campos com conteúdo real, não deixar apenas os comentários HTML
- Seção "Como foi testado?" deve ter passos concretos e reproduzíveis

### Exemplo preenchido

```markdown
# Adiciona autenticação via OAuth2 com Google

# Descrição
Implementa fluxo de login com Google usando OAuth2. O usuário pode agora
autenticar sem precisar criar uma senha. O token é armazenado via cookie
httpOnly com expiração de 7 dias.

# Tipo de Mudança
- [ ] Bugfix
- [x] Nova funcionalidade
- [ ] Melhorias
- [ ] Refatoração
- [ ] Documentação
- [ ] Outros (especifique)

# Como foi testado?
1. Acessar a tela de login
2. Clicar em "Entrar com Google"
3. Autenticar com uma conta Google válida
4. Verificar redirecionamento para o dashboard
5. Verificar que o token foi salvo corretamente no cookie

# Checklist:
- [x] Meu código segue as guidelines do projeto.
- [x] Eu fiz uma auto-revisão do meu código.
- [ ] Eu comentei meu código, especialmente em áreas difíceis de entender.
- [ ] Eu fiz as mudanças correspondentes na documentação.
- [ ] Eu adicionei testes que provam que minha correção é eficaz ou que minha funcionalidade funciona.
- [ ] Testes novos e existentes passaram.
- [x] Foi realizado o merge da master para o branch do desenvolvimento.

# Informações Adicionais
Depende da configuração das variáveis GOOGLE_CLIENT_ID e GOOGLE_CLIENT_SECRET no .env.
```