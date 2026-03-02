---
name: doc
description: |-
  Gera documentação técnica do projeto: README, arquitetura, decisões técnicas e endpoints de API em formato Swagger/OpenAPI.
  Use quando for documentar uma feature, endpoint, serviço ou decisão arquitetural.
  Exemplos:
  - user: "documenta esse endpoint" → gera documentação Swagger/OpenAPI
  - user: "cria o README do projeto" → gera README estruturado em Markdown
  - user: "documenta a arquitetura" → gera ADR ou diagrama descritivo
---

# Documentar

## Idioma

- **Código e Swagger/OpenAPI** → inglês (campos, schemas, operationId)
- **README e decisões arquiteturais** → inglês
- **Comentários inline** → nunca (seguir skill `clean-code`)

---

## 1. README

Estrutura obrigatória para todo projeto:

```markdown
# Nome do Projeto

> Descrição curta e objetiva do que o projeto faz.

## Tecnologias

- Vue 3 + TypeScript
- C# / .NET Core
- ...

## Pré-requisitos

- Node.js >= 18
- .NET SDK >= 8
- ...

## Instalação

```bash
# clonar o repositório
git clone https://github.com/org/projeto

# instalar dependências
bun install

# copiar variáveis de ambiente
cp .env.example .env
```

## Como rodar

```bash
bun dev
```

## Variáveis de Ambiente

| Variável | Descrição | Obrigatória |
|---|---|---|
| `VITE_API_URL` | URL base da API | ✅ |
| `VITE_API_KEY` | Chave de autenticação | ✅ |

## Estrutura de Pastas

```
src/
├── components/   # Componentes Vue reutilizáveis
├── composables/  # Lógica reutilizável (Composition API)
├── services/     # Chamadas de API
├── views/        # Páginas da aplicação
└── types/        # Tipagens TypeScript
```

## Licença

MIT
```

---

## 2. Endpoints de API — Swagger / OpenAPI

### Formato obrigatório (YAML)

```yaml
/orders/{id}:
  get:
    tags:
      - Orders
    summary: Get order by ID
    operationId: getOrderById
    parameters:
      - name: id
        in: path
        required: true
        schema:
          type: string
          format: uuid
    responses:
      "200":
        description: Order found
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/OrderResponse"
      "404":
        description: Order not found
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/ErrorResponse"
      "401":
        description: Unauthorized
```

### Regras
- `operationId` em camelCase descritivo (`getOrderById`, `createUser`, `deleteProduct`)
- `summary` em inglês, curto e no infinitivo (`Get`, `Create`, `Delete`, `Update`, `List`)
- Sempre documentar respostas de erro: `400`, `401`, `403`, `404`, `422`, `500`
- Schemas sempre referenciados via `$ref` — nunca inline quando reutilizáveis
- Usar `tags` para agrupar endpoints por domínio

### Schema padrão de erro

```yaml
components:
  schemas:
    ErrorResponse:
      type: object
      properties:
        code:
          type: string
          example: "ORDER_NOT_FOUND"
        message:
          type: string
          example: "The requested order was not found."
      required:
        - code
        - message
```

---

## 3. Arquitetura e Decisões Técnicas (ADR)

Usar o formato **ADR (Architecture Decision Record)** para registrar decisões importantes.
Salvar em `docs/adr/` com nomenclatura `NNN-titulo-curto.md`.

```markdown
# NNN — Título da decisão

**Data:** YYYY-MM-DD
**Status:** Proposta | Aceita | Depreciada | Substituída por [ADR-NNN]

## Contexto

Descreva o problema ou situação que motivou esta decisão.
Quais eram as restrições, requisitos ou forças em jogo?

## Decisão

Descreva claramente a decisão tomada.
Use linguagem direta: "Decidimos usar X porque Y."

## Alternativas consideradas

- **Opção A** — breve descrição e por que foi descartada
- **Opção B** — breve descrição e por que foi descartada

## Consequências

### Positivas
- ...

### Negativas / trade-offs
- ...

## Referências
- [Link ou documento relevante]
```

### Exemplo

```markdown
# 001 — Uso de Pinia como gerenciador de estado

**Data:** 2024-03-15
**Status:** Aceita

## Contexto
O projeto Vue 3 precisava de um gerenciador de estado global para compartilhar
dados de autenticação e carrinho entre componentes distantes na árvore.

## Decisão
Decidimos usar Pinia porque é a solução oficial recomendada para Vue 3,
tem suporte nativo a TypeScript e integração com DevTools.

## Alternativas consideradas
- **Vuex 4** — descartado por API verbosa e sem suporte nativo a TypeScript
- **Estado local + provide/inject** — descartado por dificuldade de rastreabilidade

## Consequências

### Positivas
- API simples e tipada
- DevTools integrado

### Negativas
- Curva de aprendizado para quem vem do Vuex
```

---

## Checklist antes de entregar documentação

- [ ] README cobre instalação, variáveis de ambiente e como rodar?
- [ ] Todos os endpoints têm `summary`, `operationId`, `tags` e respostas de erro?
- [ ] Schemas reutilizáveis estão em `components/schemas`?
- [ ] Decisões arquiteturais registradas em ADR com contexto e alternativas?
- [ ] Idioma correto conforme o tipo de documento?