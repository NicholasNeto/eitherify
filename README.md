# 🌀 Eitherify Utility (TypeScript)

Uma implementação **simples, segura e fortemente tipada** do padrão funcional `Either`, inspirada em linguagens como Haskell, Rust (`Result`) e Kotlin (`Result<T>`).  
Feita para TypeScript moderno, com foco em **clareza**, **segurança de tipo** e **previsibilidade**.

---

## 📘 Motivação

Em vez de usar `throw` e `try/catch` em todos os lugares, o `Either` permite representar **sucesso ou erro** de forma explícita e tipada:

- `Left` → representa um **erro** ou falha  
- `Right` → representa um **resultado válido** ou sucesso  

---

## 🧩 API

| Função / Tipo | Descrição |
|----------------|-----------|
| `Left<T>` / `Right<U>` | Estruturas básicas do `Either` |
| `Either<T, U>` | União tipada (`Left<T>` \| `Right<U>`) |
| `makeLeft(value)` | Cria um valor do tipo `Left` |
| `makeRight(value)` | Cria um valor do tipo `Right` |
| `isLeft(e)` | Type guard → `true` se o valor é `Left` |
| `isRight(e)` | Type guard → `true` se o valor é `Right` |
| `unwrapEither(e)` | Retorna o valor contido (ou lança erro se estiver inconsistente) |

---

## 💻 Exemplo básico

```ts
import {
  makeLeft,
  makeRight,
  isLeft,
  isRight,
  unwrapEither,
  Either,
} from "typed-either"

// Criação
const success = makeRight("Usuário criado com sucesso!")
const failure = makeLeft(new Error("Falha ao criar usuário"))

// Uso
if (isRight(success)) {
  console.log(success.right) // "Usuário criado com sucesso!"
}

if (isLeft(failure)) {
  console.error(failure.left.message) // "Falha ao criar usuário"
}

// Desembrulhar diretamente
console.log(unwrapEither(success)) // "Usuário criado com sucesso!"
```

---

## ⚙️ Exemplo prático com classes de erro personalizadas

### 🧱 Definindo erros

```ts
// errors.ts
export class InvalidFileFormat extends Error {
  constructor() {
    super("Invalid file format")
    this.name = "InvalidFileFormat"
  }
}

export class UploadError extends Error {
  constructor() {
    super("Failed to upload file")
    this.name = "UploadError"
  }
}
```

---

### 📦 Função que retorna Either

```ts
// uploadImage.ts
import { Either, makeLeft, makeRight } from "typed-either"
import { InvalidFileFormat, UploadError } from "./errors"

type UploadParams = {
  fileName: string
  contentType: string
  contentStream: Buffer
}

export async function uploadImage({
  fileName,
  contentType,
  contentStream,
}: UploadParams): Promise<Either<Error, string>> {
  if (!contentType.startsWith("image/")) {
    return makeLeft(new InvalidFileFormat())
  }

  try {
    const imageUrl = `https://cdn.example.com/${fileName}`
    return makeRight(imageUrl)
  } catch {
    return makeLeft(new UploadError())
  }
}
```

---

### 🚀 Consumindo o resultado (exemplo Fastify)

```ts
// controller.ts
import { uploadImage } from "./uploadImage"
import { isRight, unwrapEither } from "typed-either"
import { InvalidFileFormat, UploadError } from "./errors"

export async function handleUpload(request, reply) {
  const uploadedFile = request.file()

  const result = await uploadImage({
    fileName: uploadedFile.filename,
    contentType: uploadedFile.type,
    contentStream: uploadedFile.file,
  })

  if (isRight(result)) {
    return reply.status(201).send({ url: result.right })
  }

  const error = unwrapEither(result)

  switch (true) {
    case error instanceof InvalidFileFormat:
      return reply.status(400).send({ message: error.message })

    case error instanceof UploadError:
      return reply.status(500).send({ message: "Erro ao enviar arquivo" })

    default:
      return reply.status(500).send({ message: "Erro inesperado" })
  }
}
```

---

### 🧠 Saída esperada

| Cenário | Tipo retornado | HTTP | Resposta |
|----------|----------------|------|-----------|
| Upload válido | `Right<string>` | `201` | `{ "url": "https://cdn.example.com/imagem.jpg" }` |
| Arquivo inválido | `Left<InvalidFileFormat>` | `400` | `{ "message": "Invalid file format" }` |
| Falha no upload | `Left<UploadError>` | `500` | `{ "message": "Erro ao enviar arquivo" }` |

---

## 🧩 Outro exemplo simples: validação de dados

```ts
type User = { name: string; email: string }

function validateUser(user: Partial<User>): Either<string, User> {
  if (!user.name) return makeLeft("Nome é obrigatório")
  if (!user.email) return makeLeft("E-mail é obrigatório")

  return makeRight(user as User)
}

const result = validateUser({ name: "Alice" })

if (isLeft(result)) {
  console.error("Erro:", result.left)
} else {
  console.log("Usuário válido:", result.right)
}
```

---

## 🧠 Boas práticas

✅ **Evite `throw` em fluxos normais** → prefira retornar `makeLeft(new Error(...))`  
✅ **Use `unwrapEither` apenas em pontos controlados** (como boundaries de API)  
✅ **Crie classes de erro distintas** para cada tipo de falha previsível  
✅ **Use `isLeft` / `isRight`** para garantir segurança de tipo no código  

---

## 📦 Instalação (quando publicar no npm)

```bash
npm install typed-either
# ou
yarn add typed-either
```

---

## 🧭 Futuro / Extensões possíveis

- `map`, `mapLeft`, `flatMap`  
- `fold` (executa funções diferentes para Left e Right)  
- Integração com libs funcionais (`fp-ts`, `remeda`, etc.)

Exemplo:
```ts
const fold = <L, R, O>(
  e: Either<L, R>,
  onLeft: (l: L) => O,
  onRight: (r: R) => O
): O => (isLeft(e) ? onLeft(e.left) : onRight(e.right))
```

---

## ✨ Autor

**Nicholas Neto**  
🔗 [github.com/NicholasNeto](https://github.com/NicholasNeto)  
💬 Mantido como base funcional para projetos TypeScript modernos
