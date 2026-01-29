# Prisma ORM Guide for Bun + Elysia.js

Complete guide for setting up Prisma with PostgreSQL using the latest Bun-optimized client, including common queries and performance optimizations.

> **Note**: Prisma requires Node.js to be installed for certain CLI generation commands. Make sure Node.js is available in your environment when running `bunx prisma` commands.

---

## Table of Contents

1. [Setup and Installation](#1-setup-and-installation)
2. [Schema Definition](#2-schema-definition)
3. [Database Adapters](#3-database-adapters)
4. [Prisma Client Setup](#4-prisma-client-setup)
5. [Integration with Elysia.js](#5-integration-with-elysiajs)
6. [Common CRUD Operations](#6-common-crud-operations)
7. [Relations and Nested Queries](#7-relations-and-nested-queries)
8. [Query Optimizations](#8-query-optimizations)
9. [Migrations and Seeding](#9-migrations-and-seeding)

---

## 1. Setup and Installation

### Create a New Project

```bash
# Create and initialize project
mkdir bun-prisma-app
cd bun-prisma-app
bun init -y

# Or with Elysia
bun create elysia elysia-prisma
cd elysia-prisma
```

### Install Dependencies

```bash
# Core Prisma packages
bun add -d prisma
bun add @prisma/client

# PostgreSQL adapter
bun add @prisma/adapter-pg pg

# For Prisma Postgres (managed database)
bun add @prisma/extension-accelerate

# For Elysia TypeBox schema generation (optional but recommended)
bun add prismabox
```

**Other Database Adapters:**

```bash
# SQLite/LibSQL
bun add @prisma/adapter-libsql

# MySQL
bun add @prisma/adapter-planetscale
```

### Initialize Prisma

```bash
# Initialize with PostgreSQL
bunx --bun prisma init --datasource-provider postgresql

# Initialize with Prisma Postgres (managed database)
bunx --bun prisma init --db

# Initialize with SQLite
bunx --bun prisma init --datasource-provider sqlite

# With custom output directory
bunx --bun prisma init --db --output ../src/generated/prisma
```

> **Important**: Always use the `--bun` flag with `bunx` to ensure Prisma runs with the Bun runtime instead of falling back to Node.js.

---

## 2. Schema Definition

### Bun-Optimized Schema

The new Prisma client for Bun uses `prisma-client` provider with Bun-specific optimizations:

```prisma
// prisma/schema.prisma

generator client {
  provider   = "prisma-client"
  output     = "./generated"
  engineType = "client"
  runtime    = "bun"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String?
  password  String
  role      Role     @default(USER)
  posts     Post[]
  profile   Profile?
  orders    Order[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([email])
  @@index([createdAt])
}

model Profile {
  id     Int     @id @default(autoincrement())
  bio    String?
  avatar String?
  userId Int     @unique
  user   User    @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model Post {
  id        Int        @id @default(autoincrement())
  title     String
  content   String?
  published Boolean    @default(false)
  authorId  Int
  author    User       @relation(fields: [authorId], references: [id], onDelete: Cascade)
  categories Category[]
  createdAt DateTime   @default(now())
  updatedAt DateTime   @updatedAt

  @@index([authorId])
  @@index([published, createdAt])
}

model Category {
  id    Int    @id @default(autoincrement())
  name  String @unique
  posts Post[]
}

model Product {
  id          Int              @id @default(autoincrement())
  name        String
  description String?
  price       Decimal          @db.Decimal(10, 2)
  stock       Int              @default(0)
  categoryId  Int?
  category    ProductCategory? @relation(fields: [categoryId], references: [id])
  orderItems  OrderItem[]
  isDeleted   Boolean          @default(false)
  deletedAt   DateTime?
  createdAt   DateTime         @default(now())
  updatedAt   DateTime         @updatedAt

  @@index([categoryId])
  @@index([isDeleted])
  @@index([name])
}

model ProductCategory {
  id       Int       @id @default(autoincrement())
  name     String    @unique
  products Product[]
}

model Order {
  id        Int         @id @default(autoincrement())
  userId    Int
  user      User        @relation(fields: [userId], references: [id])
  items     OrderItem[]
  status    OrderStatus @default(PENDING)
  total     Decimal     @db.Decimal(10, 2)
  createdAt DateTime    @default(now())
  updatedAt DateTime    @updatedAt

  @@index([userId])
  @@index([status])
  @@index([createdAt])
}

model OrderItem {
  id        Int     @id @default(autoincrement())
  orderId   Int
  order     Order   @relation(fields: [orderId], references: [id], onDelete: Cascade)
  productId Int
  product   Product @relation(fields: [productId], references: [id])
  quantity  Int
  price     Decimal @db.Decimal(10, 2)

  @@index([orderId])
  @@index([productId])
}

enum Role {
  USER
  ADMIN
  MODERATOR
}

enum OrderStatus {
  PENDING
  PROCESSING
  SHIPPED
  DELIVERED
  CANCELLED
}
```

### Schema with Prismabox (for Elysia TypeBox Validation)

```prisma
// prisma/schema.prisma

generator client {
  provider   = "prisma-client"
  output     = "../src/generated/prisma"
  engineType = "client"
  runtime    = "bun"
}

// Generates TypeBox schemas for Elysia validation
generator prismabox {
  provider                    = "prismabox"
  typeboxImportDependencyName = "elysia"
  typeboxImportVariableName   = "t"
  inputModel                  = true
  output                      = "../src/generated/prismabox"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model Todo {
  id        Int      @id @default(autoincrement())
  title     String
  completed Boolean  @default(false)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

---

## 3. Database Adapters

### PostgreSQL Adapter

```typescript
// src/lib/prisma.ts
import { PrismaClient } from "./generated/prisma/client";
import { PrismaPg } from "@prisma/adapter-pg";

const connectionString = process.env.DATABASE_URL;

if (!connectionString) {
  throw new Error("DATABASE_URL is not set");
}

const adapter = new PrismaPg({ connectionString });
export const prisma = new PrismaClient({ adapter });
```

### Prisma Postgres (Managed) with Accelerate

```typescript
// src/lib/prisma.ts
import { PrismaClient } from "./generated/prisma/client";
import { withAccelerate } from "@prisma/extension-accelerate";

export const prisma = new PrismaClient().$extends(withAccelerate());
```

### SQLite/LibSQL Adapter

```typescript
// src/lib/prisma.ts
import { PrismaClient } from "./generated/prisma/client";
import { PrismaLibSQL } from "@prisma/adapter-libsql";

const adapter = new PrismaLibSQL({
  url: process.env.DATABASE_URL || "file:./dev.db"
});
export const prisma = new PrismaClient({ adapter });
```

---

## 4. Prisma Client Setup

### Environment Configuration

```bash
# .env
DATABASE_URL="postgresql://user:password@localhost:5432/mydb?schema=public"

# For Prisma Postgres (get from dashboard)
DATABASE_URL="prisma+postgres://accelerate.prisma-data.net/?api_key=..."
```

### Generate Client and Run Migrations

```bash
# Create and apply migration
bunx --bun prisma migrate dev --name init

# Generate Prisma Client (also runs after migrate)
bunx --bun prisma generate

# Push schema without migration (development)
bunx --bun prisma db push

# View data in Prisma Studio
bunx --bun prisma studio
```

### Prisma Config File

```typescript
// prisma.config.ts
import { defineConfig, env } from 'prisma/config';

export default defineConfig({
  schema: 'prisma/schema.prisma',
  migrations: {
    path: 'prisma/migrations',
    seed: 'bun run prisma/seed.ts'
  },
  datasource: {
    url: env('DATABASE_URL'),
  },
});
```

> **Note**: Unlike Node.js, Bun automatically loads `.env` files, so `import 'dotenv/config'` is not needed.

---

## 5. Integration with Elysia.js

### Basic Setup

```typescript
// src/lib/prisma.ts
import { PrismaClient } from "../generated/prisma/client";
import { PrismaPg } from "@prisma/adapter-pg";

const databaseUrl = process.env.DATABASE_URL;

if (!databaseUrl) {
  throw new Error("DATABASE_URL is not set");
}

const adapter = new PrismaPg({ connectionString: databaseUrl });
export const prisma = new PrismaClient({ adapter });
```

### Complete Elysia App with Prismabox Validation

```typescript
// src/index.ts
import { Elysia, t } from "elysia";
import { prisma } from "./lib/prisma";
import {
  TodoPlain,
  TodoPlainInputCreate,
  TodoPlainInputUpdate,
} from "./generated/prismabox/Todo";

const app = new Elysia()
  // Health check
  .get("/", () => ({ message: "Hello Elysia with Prisma!" }))

  // Get all todos
  .get("/todos", async () => {
    const todos = await prisma.todo.findMany({
      orderBy: { createdAt: "desc" },
    });
    return todos;
  }, {
    response: t.Array(TodoPlain),
  })

  // Get a single todo by ID
  .get("/todos/:id", async ({ params, set }) => {
    const id = Number(params.id);
    const todo = await prisma.todo.findUnique({
      where: { id },
    });

    if (!todo) {
      set.status = 404;
      return { error: "Todo not found" };
    }

    return todo;
  }, {
    params: t.Object({ id: t.Numeric() }),
    response: {
      200: TodoPlain,
      404: t.Object({ error: t.String() }),
    },
  })

  // Create a new todo
  .post("/todos", async ({ body }) => {
    const todo = await prisma.todo.create({
      data: { title: body.title },
    });
    return todo;
  }, {
    body: TodoPlainInputCreate,
    response: TodoPlain,
  })

  // Update a todo
  .put("/todos/:id", async ({ params, body, set }) => {
    const id = Number(params.id);

    try {
      const todo = await prisma.todo.update({
        where: { id },
        data: {
          title: body.title,
          completed: body.completed,
        },
      });
      return todo;
    } catch {
      set.status = 404;
      return { error: "Todo not found" };
    }
  }, {
    params: t.Object({ id: t.Numeric() }),
    body: TodoPlainInputUpdate,
    response: {
      200: TodoPlain,
      404: t.Object({ error: t.String() }),
    },
  })

  // Toggle todo completion
  .patch("/todos/:id/toggle", async ({ params, set }) => {
    const id = Number(params.id);

    const todo = await prisma.todo.findUnique({ where: { id } });

    if (!todo) {
      set.status = 404;
      return { error: "Todo not found" };
    }

    const updated = await prisma.todo.update({
      where: { id },
      data: { completed: !todo.completed },
    });

    return updated;
  }, {
    params: t.Object({ id: t.Numeric() }),
    response: {
      200: TodoPlain,
      404: t.Object({ error: t.String() }),
    },
  })

  // Delete a todo
  .delete("/todos/:id", async ({ params, set }) => {
    const id = Number(params.id);

    try {
      const todo = await prisma.todo.delete({
        where: { id },
      });
      return todo;
    } catch {
      set.status = 404;
      return { error: "Todo not found" };
    }
  }, {
    params: t.Object({ id: t.Numeric() }),
    response: {
      200: TodoPlain,
      404: t.Object({ error: t.String() }),
    },
  })

  .listen(3000);

console.log(`Server running at http://localhost:${app.server?.port}`);
```

### Simple Setup (Without Prismabox)

```typescript
// src/index.ts
import { Elysia, t } from "elysia";
import { PrismaClient } from "./generated/prisma/client";
import { PrismaPg } from "@prisma/adapter-pg";

const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL! });
const prisma = new PrismaClient({ adapter });

const app = new Elysia()
  .decorate("prisma", prisma)

  .get("/users", async ({ prisma }) => {
    return prisma.user.findMany({
      select: { id: true, email: true, name: true },
    });
  })

  .post("/users", async ({ prisma, body }) => {
    const user = await prisma.user.create({
      data: { email: body.email, name: body.name, password: body.password },
    });
    return { id: user.id };
  }, {
    body: t.Object({
      email: t.String({ format: "email" }),
      name: t.String(),
      password: t.String({ minLength: 8 }),
    }),
  })

  .onStop(async () => {
    await prisma.$disconnect();
  })

  .listen(3000);
```

---

## 6. Common CRUD Operations

### Create Operations

```typescript
// Simple create
const user = await prisma.user.create({
  data: {
    email: "user@example.com",
    name: "John Doe",
    password: hashedPassword,
  },
});

// Create with relations
const userWithProfile = await prisma.user.create({
  data: {
    email: "user@example.com",
    name: "John Doe",
    password: hashedPassword,
    profile: {
      create: {
        bio: "Software developer",
        avatar: "https://example.com/avatar.jpg",
      },
    },
  },
  include: { profile: true },
});

// Create many
const users = await prisma.user.createMany({
  data: [
    { email: "user1@example.com", name: "User 1", password: "hash1" },
    { email: "user2@example.com", name: "User 2", password: "hash2" },
  ],
  skipDuplicates: true,
});

// Upsert (create or update)
const user = await prisma.user.upsert({
  where: { email: "user@example.com" },
  update: { name: "Updated Name" },
  create: {
    email: "user@example.com",
    name: "New User",
    password: hashedPassword,
  },
});
```

### Read Operations

```typescript
// Find unique
const user = await prisma.user.findUnique({
  where: { id: userId },
});

// Find unique or throw
const user = await prisma.user.findUniqueOrThrow({
  where: { email: "user@example.com" },
});

// Find first
const firstAdmin = await prisma.user.findFirst({
  where: { role: "ADMIN" },
  orderBy: { createdAt: "asc" },
});

// Find many with filtering
const users = await prisma.user.findMany({
  where: {
    AND: [
      { role: "USER" },
      { email: { contains: "@example.com" } },
    ],
  },
  orderBy: { createdAt: "desc" },
  take: 10,
  skip: 0,
});

// Select specific fields (SGO principle)
const userEmails = await prisma.user.findMany({
  select: {
    id: true,
    email: true,
    name: true,
  },
});

// Include relations
const userWithPosts = await prisma.user.findUnique({
  where: { id: userId },
  include: {
    posts: {
      where: { published: true },
      orderBy: { createdAt: "desc" },
      take: 5,
    },
    profile: true,
  },
});
```

### Update Operations

```typescript
// Simple update
const user = await prisma.user.update({
  where: { id: userId },
  data: { name: "Updated Name" },
});

// Update with increment/decrement
const product = await prisma.product.update({
  where: { id: productId },
  data: {
    stock: { increment: 10 },
    // stock: { decrement: 1 },
  },
});

// Update many
const result = await prisma.user.updateMany({
  where: { role: "USER" },
  data: { role: "MODERATOR" },
});
console.log(`Updated ${result.count} users`);

// Update relations
const user = await prisma.user.update({
  where: { id: userId },
  data: {
    profile: {
      upsert: {
        create: { bio: "New bio" },
        update: { bio: "Updated bio" },
      },
    },
  },
});
```

### Delete Operations

```typescript
// Simple delete
const user = await prisma.user.delete({
  where: { id: userId },
});

// Delete many
const result = await prisma.user.deleteMany({
  where: {
    createdAt: { lt: new Date("2023-01-01") },
    role: "USER",
  },
});

// Soft delete (recommended - SDS principle)
const product = await prisma.product.update({
  where: { id: productId },
  data: {
    isDeleted: true,
    deletedAt: new Date(),
  },
});
```

---

## 7. Relations and Nested Queries

### One-to-One Relations

```typescript
// Create user with profile
const user = await prisma.user.create({
  data: {
    email: "user@example.com",
    name: "John",
    password: "hash",
    profile: {
      create: { bio: "Developer" },
    },
  },
  include: { profile: true },
});
```

### One-to-Many Relations

```typescript
// Create user with multiple posts
const user = await prisma.user.create({
  data: {
    email: "author@example.com",
    name: "Author",
    password: "hash",
    posts: {
      create: [
        { title: "Post 1", content: "Content 1" },
        { title: "Post 2", content: "Content 2" },
      ],
    },
  },
  include: { posts: true },
});

// Add post to existing user
const post = await prisma.post.create({
  data: {
    title: "New Post",
    content: "Content",
    author: { connect: { id: userId } },
  },
});

// Get user with filtered posts and count
const user = await prisma.user.findUnique({
  where: { id: userId },
  include: {
    posts: {
      where: { published: true },
      orderBy: { createdAt: "desc" },
      select: { id: true, title: true, createdAt: true },
    },
    _count: { select: { posts: true } },
  },
});
```

### Many-to-Many Relations

```typescript
// Create post with categories
const post = await prisma.post.create({
  data: {
    title: "TypeScript Guide",
    content: "Learn TypeScript...",
    authorId: userId,
    categories: {
      connect: [{ id: categoryId1 }, { id: categoryId2 }],
    },
  },
  include: { categories: true },
});

// Find posts by category
const posts = await prisma.post.findMany({
  where: {
    categories: {
      some: { name: "Programming" },
    },
  },
});
```

---

## 8. Query Optimizations

### Prevent N+1 Queries

```typescript
// BAD - N+1 Problem
const users = await prisma.user.findMany();
for (const user of users) {
  const posts = await prisma.post.findMany({
    where: { authorId: user.id },
  });
}

// GOOD - Single query with include
const users = await prisma.user.findMany({
  include: { posts: true },
});

// BETTER - Select only needed fields
const users = await prisma.user.findMany({
  select: {
    id: true,
    name: true,
    posts: {
      select: { id: true, title: true },
      where: { published: true },
    },
  },
});
```

### Efficient Pagination

```typescript
// Offset pagination
const page = 1;
const pageSize = 20;

const [products, total] = await prisma.$transaction([
  prisma.product.findMany({
    skip: (page - 1) * pageSize,
    take: pageSize,
    orderBy: { createdAt: "desc" },
    select: { id: true, name: true, price: true },
  }),
  prisma.product.count(),
]);

// Cursor pagination (faster for large datasets)
const products = await prisma.product.findMany({
  take: 20,
  cursor: lastProductId ? { id: lastProductId } : undefined,
  skip: lastProductId ? 1 : 0,
  orderBy: { createdAt: "desc" },
});
```

### Transactions

```typescript
// Sequential transaction
const [user, order] = await prisma.$transaction([
  prisma.user.update({
    where: { id: userId },
    data: { updatedAt: new Date() },
  }),
  prisma.order.create({
    data: {
      userId,
      total: 100,
      items: { create: orderItems },
    },
  }),
]);

// Interactive transaction
const result = await prisma.$transaction(async (tx) => {
  const product = await tx.product.findUnique({
    where: { id: productId },
  });

  if (!product || product.stock < quantity) {
    throw new Error("Insufficient stock");
  }

  await tx.product.update({
    where: { id: productId },
    data: { stock: { decrement: quantity } },
  });

  return tx.orderItem.create({
    data: { orderId, productId, quantity, price: product.price },
  });
});
```

### Aggregations

```typescript
// Count
const userCount = await prisma.user.count({
  where: { role: "USER" },
});

// Aggregate
const productStats = await prisma.product.aggregate({
  _count: { id: true },
  _sum: { stock: true },
  _avg: { price: true },
  _min: { price: true },
  _max: { price: true },
  where: { isDeleted: false },
});

// Group by
const ordersByStatus = await prisma.order.groupBy({
  by: ["status"],
  _count: { id: true },
  _sum: { total: true },
  orderBy: { _count: { id: "desc" } },
});
```

### Query Caching with Redis

```typescript
import { redis } from "bun";

const CACHE_TTL = 300; // 5 minutes

async function getProducts(categoryId?: number) {
  const cacheKey = `products:${categoryId || "all"}`;

  const cached = await redis.get(cacheKey);
  if (cached) return JSON.parse(cached);

  const products = await prisma.product.findMany({
    where: categoryId ? { categoryId, isDeleted: false } : { isDeleted: false },
    select: {
      id: true,
      name: true,
      price: true,
      category: { select: { name: true } },
    },
    orderBy: { createdAt: "desc" },
  });

  await redis.set(cacheKey, JSON.stringify(products), "EX", CACHE_TTL);
  return products;
}
```

---

## 9. Migrations and Seeding

### Migration Commands

```bash
# Create and apply migration
bunx --bun prisma migrate dev --name add_user_role

# Apply migrations in production
bunx --bun prisma migrate deploy

# Reset database (deletes all data)
bunx --bun prisma migrate reset

# Generate migration without applying
bunx --bun prisma migrate dev --create-only
```

### Seed Script

```typescript
// prisma/seed.ts
import { PrismaClient } from "../src/generated/prisma/client";
import { PrismaPg } from "@prisma/adapter-pg";

if (!process.env.DATABASE_URL) {
  throw new Error("DATABASE_URL is not set");
}

const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL });
const prisma = new PrismaClient({ adapter });

const todoData = [
  { title: "Learn Elysia" },
  { title: "Learn Prisma" },
  { title: "Build something awesome", completed: true },
];

async function main() {
  console.log("Start seeding...");

  for (const todo of todoData) {
    const created = await prisma.todo.create({ data: todo });
    console.log(`Created todo with id: ${created.id}`);
  }

  console.log("Seeding finished.");
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

### Run Seed

```bash
bunx --bun prisma db seed
```

---

## Quick Reference

### Common Commands

```bash
# Initialize Prisma
bunx --bun prisma init --datasource-provider postgresql

# Generate client
bunx --bun prisma generate

# Create migration
bunx --bun prisma migrate dev --name <name>

# Apply migrations (production)
bunx --bun prisma migrate deploy

# Push schema (development)
bunx --bun prisma db push

# Seed database
bunx --bun prisma db seed

# Open Prisma Studio
bunx --bun prisma studio
```

### Schema Generator Block (Bun-Optimized)

```prisma
generator client {
  provider   = "prisma-client"
  output     = "./generated"
  engineType = "client"
  runtime    = "bun"
}
```

### Database Adapters

| Database | Package | Adapter |
|----------|---------|---------|
| PostgreSQL | `@prisma/adapter-pg` | `PrismaPg` |
| SQLite/LibSQL | `@prisma/adapter-libsql` | `PrismaLibSQL` |
| MySQL (PlanetScale) | `@prisma/adapter-planetscale` | `PrismaPlanetScale` |
| Prisma Postgres | `@prisma/extension-accelerate` | `withAccelerate()` |

### Resources

- [Prisma Elysia Example](https://github.com/prisma/prisma-examples/tree/latest/generator-prisma-client/bun)
- [Prisma with Bun Documentation](https://www.prisma.io/docs/guides/other/bun)
- [Prismabox for TypeBox](https://github.com/m1212e/prismabox)
