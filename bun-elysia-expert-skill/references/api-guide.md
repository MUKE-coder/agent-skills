# API Optimization Handbook

A comprehensive guide to building blazing fast REST APIs with Bun + Elysia.js.

Based on the principles from "The Ultimate Guide to Building Blazing Fast APIs" by MUKE JOHNBPATIST.

---

## Table of Contents

1. [Lean Create Payload (LCP)](#chapter-1-lean-create-payload-lcp)
2. [Patch-First Update (PFU)](#chapter-2-patch-first-update-pfu)
3. [Selective Get Optimization (SGO)](#chapter-3-selective-get-optimization-sgo)
4. [Safe Delete Strategy (SDS)](#chapter-4-safe-delete-strategy-sds)
5. [Modern Frontend Integration (MFI)](#chapter-5-modern-frontend-integration-mfi)
6. [Strategic API Versioning (SAV)](#chapter-6-strategic-api-versioning-sav)
7. [Intelligent Data Pagination (IDP)](#chapter-7-intelligent-data-pagination-idp)
8. [Strategic Caching Implementation (SCI)](#chapter-8-strategic-caching-implementation-sci)
9. [Endpoint Guardian Protocol (EGP)](#chapter-9-endpoint-guardian-protocol-egp)

---

## Chapter 1: Lean Create Payload (LCP)

### The Philosophy of Minimalist Creation

The initial **Create** operation should involve a minimal set of essential data, typically not exceeding five fields. Smaller payloads translate to faster network transfers, quicker server processing, and a more responsive application.

### Benefits of LCP

- **Enhanced Performance**: Reduced data size directly impacts network latency and server processing time
- **Improved User Experience**: Smaller initial input requirements reduce friction
- **Simplified API Design**: APIs become cleaner and more focused
- **Reduced Error Surface**: Fewer fields mean fewer opportunities for validation errors

### Implementation Strategy

1. **Identify Core Fields**: Determine the absolute minimum data required to uniquely identify and create an instance
2. **Staged Data Entry**: Design frontend to support staged data entry with subsequent Update operations
3. **API Response**: Return only the unique identifier (ID) of the created resource

### Elysia.js Example

```typescript
// Traditional (Less Optimized) - Requires many fields
app.post("/api/products", async ({ body }) => {
  const { name, description, price, category, stock, imageUrl, weight, dimensions } = body;
  const newProduct = await db.product.create({
    data: { name, description, price, category, stock, imageUrl, weight, dimensions }
  });
  return newProduct; // Returns full product object
}, {
  body: t.Object({
    name: t.String(),
    description: t.String(),
    price: t.Number(),
    category: t.String(),
    stock: t.Number(),
    imageUrl: t.String(),
    weight: t.Number(),
    dimensions: t.String()
  })
});

// LCP Optimized - Minimal fields, returns only ID
app.post("/api/products", async ({ body }) => {
  const { name, category, initialPrice } = body;
  const newProduct = await db.product.create({
    data: { name, category, price: initialPrice }
  });
  return { id: newProduct.id }; // Returns only the ID
}, {
  body: t.Object({
    name: t.String(),
    category: t.String(),
    initialPrice: t.Number()
  })
});

// Frontend usage after creation:
// const response = await api.post('/api/products', { name: 'Laptop', category: 'Electronics', initialPrice: 1200 });
// router.push(`/products/${response.data.id}/edit`);
```

---

## Chapter 2: Patch-First Update (PFU)

### The Precision of Partial Updates

Use **PATCH** requests for updates, focusing on sending only the fields that have been explicitly changed. When a user updates a resource, they are likely to modify only one or two fields at a time.

### Benefits of PFU

- **Optimized Network Usage**: Significantly reduced request payload sizes
- **Improved API Performance**: Less data to parse and process
- **Enhanced Concurrency**: Minimizes conflicts in multi-user scenarios
- **Smarter UI Development**: Enables independent field updates

### Implementation Strategy

1. **Use HTTP PATCH Method**: Configure API endpoints to accept PATCH requests
2. **Identify Changed Fields**: Track which fields have been modified on the frontend
3. **Backend Processing**: Intelligently apply partial updates to existing resources
4. **API Response**: Return the ID of the updated resource

### Elysia.js Example

```typescript
// Traditional (Less Optimized) with PUT - Requires all fields
app.put("/api/products/:id", async ({ params, body }) => {
  const { name, description, price, category, stock, imageUrl } = body;
  const updatedProduct = await db.product.update({
    where: { id: params.id },
    data: { name, description, price, category, stock, imageUrl }
  });
  return updatedProduct; // Returns full updated product
}, {
  params: t.Object({ id: t.String() }),
  body: t.Object({
    name: t.String(),
    description: t.String(),
    price: t.Number(),
    category: t.String(),
    stock: t.Number(),
    imageUrl: t.String()
  })
});

// PFU Optimized with PATCH - Only changed fields
app.patch("/api/products/:id", async ({ params, body }) => {
  const product = await db.product.findUnique({ where: { id: params.id } });
  if (!product) return error(404, { message: "Product not found" });

  const updatedProduct = await db.product.update({
    where: { id: params.id },
    data: body // Only updates provided fields
  });

  return { id: updatedProduct.id }; // Returns only the ID
}, {
  params: t.Object({ id: t.String() }),
  body: t.Partial(t.Object({
    name: t.String(),
    description: t.String(),
    price: t.Number(),
    category: t.String(),
    stock: t.Number(),
    imageUrl: t.String()
  }))
});

// Frontend usage - Only updating price:
// await api.patch("/api/products/123", { price: 1500 });
```

---

## Chapter 3: Selective Get Optimization (SGO)

### The Art of Fetching Only What You Need

Optimize your queries to retrieve only the necessary fields. This practice significantly reduces data transferred over the network.

### Benefits of SGO

- **Reduced Network Latency**: Smaller response payloads mean faster transmission
- **Lower Bandwidth Consumption**: Less data transferred
- **Improved Backend Performance**: Less time retrieving and serializing data
- **Faster Frontend Rendering**: Less data to process and display

### Implementation Strategy

1. **Identify Required Fields**: Define which fields are essential for the current view
2. **Utilize select Clauses**: Leverage database select features
3. **API Design for Selectivity**: Accept parameters for clients to specify desired fields

### Elysia.js Example with Prisma

```typescript
// Traditional (Less Optimized) - Fetches ALL fields
app.get("/api/products-homepage", async () => {
  const products = await prisma.product.findMany();
  return products; // Returns all fields including description, stock, reviews, etc.
});

// SGO Optimized - Fetches ONLY required fields
app.get("/api/products-homepage", async () => {
  const products = await prisma.product.findMany({
    select: {
      id: true,
      image: true,
      title: true,
      slug: true
    }
  });
  return products; // Much smaller payload
});

// Dynamic field selection via query params
app.get("/api/products", async ({ query }) => {
  const fields = query.fields?.split(',') || ['id', 'name', 'price'];
  const select = fields.reduce((acc, field) => ({ ...acc, [field]: true }), {});

  const products = await prisma.product.findMany({ select });
  return products;
}, {
  query: t.Object({
    fields: t.Optional(t.String())
  })
});
```

---

## Chapter 4: Safe Delete Strategy (SDS)

### The Prudence of Permanent Removal

Implement soft deletes and check resource dependencies before any permanent removal.

### Benefits of SDS

- **Data Integrity**: Prevents orphaned records and maintains consistency
- **Data Recovery**: Allows easy restoration of accidentally deleted data
- **Improved User Experience**: Informs users about dependencies
- **Auditability**: Maintains historical records for compliance

### Implementation Strategy

1. **Soft Deletes as Default**: Use `deletedAt` timestamp or `isDeleted` boolean
2. **Dependency Checks**: Check for linked data before deletion
3. **User Notification**: Inform users about dependencies and suggest alternatives
4. **Cascading Deletes**: Handle with explicit caution if needed

### Elysia.js Example with Prisma

```typescript
// Prisma Schema for soft deletes
// model Product {
//   id        String    @id @default(cuid())
//   name      String
//   isDeleted Boolean   @default(false)
//   deletedAt DateTime?
//   orders    Order[]
// }

// Soft Delete Implementation
app.delete("/api/products/:id", async ({ params, error }) => {
  const { id } = params;

  // Step 1: Check for dependencies
  const hasActiveOrders = await prisma.order.findFirst({
    where: {
      items: { some: { productId: id } },
      status: { not: "completed" }
    }
  });

  if (hasActiveOrders) {
    return error(400, {
      message: "Cannot delete product: It is associated with active orders. Consider deactivating instead."
    });
  }

  // Step 2: Perform soft delete
  const product = await prisma.product.update({
    where: { id },
    data: {
      isDeleted: true,
      deletedAt: new Date()
    }
  });

  return { id: product.id, message: "Product soft-deleted successfully." };
}, {
  params: t.Object({ id: t.String() })
});

// Middleware to exclude soft-deleted records from queries
// Add to Prisma client extension or use middleware
```

---

## Chapter 5: Modern Frontend Integration (MFI)

### Harmonizing Frontend and Backend

Use robust tools for API consumption: **axios** for HTTP requests and **React Query** (TanStack Query) for state management and caching.

### Benefits of MFI

- **Improved Developer Experience**: Reduces boilerplate code
- **Enhanced Performance**: Intelligent caching and background re-fetching
- **Robust Error Handling**: Centralized error management
- **Better User Experience**: Optimistic updates and automatic synchronization

### React Query Features

- **Caching**: Automatically caches fetched data
- **Background Re-fetching**: Keeps data fresh
- **Stale-While-Revalidate**: Shows cached data while re-fetching
- **Automatic Retries**: Configurable retries for failed requests
- **Deduping Requests**: Prevents duplicate requests
- **Optimistic Updates**: Immediate UI updates before server responds

### Elysia Eden Integration (Type-safe Alternative)

```typescript
// server.ts - Elysia with Eden Treaty
import { Elysia, t } from 'elysia';

const app = new Elysia()
  .get('/api/products', async () => {
    return await prisma.product.findMany({
      select: { id: true, name: true, price: true }
    });
  })
  .patch('/api/products/:id', async ({ params, body }) => {
    return await prisma.product.update({
      where: { id: params.id },
      data: body
    });
  }, {
    params: t.Object({ id: t.String() }),
    body: t.Partial(t.Object({
      name: t.String(),
      price: t.Number()
    }))
  })
  .listen(3000);

export type App = typeof app;

// client.tsx - React with Eden Treaty
import { treaty } from '@elysiajs/eden';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import type { App } from './server';

const api = treaty<App>('localhost:3000');

function ProductsList() {
  const { data: products, isLoading, error } = useQuery({
    queryKey: ['products'],
    queryFn: async () => {
      const { data } = await api.api.products.get();
      return data;
    }
  });

  if (isLoading) return <div>Loading products...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return (
    <ul>
      {products?.map(product => (
        <li key={product.id}>{product.name} - ${product.price}</li>
      ))}
    </ul>
  );
}

function ProductUpdateForm({ productId, currentPrice }) {
  const queryClient = useQueryClient();
  const [newPrice, setNewPrice] = useState(currentPrice);

  const updateMutation = useMutation({
    mutationFn: async (updatedFields) => {
      const { data } = await api.api.products({ id: productId }).patch(updatedFields);
      return data;
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['products'] });
    }
  });

  return (
    <form onSubmit={(e) => {
      e.preventDefault();
      updateMutation.mutate({ price: newPrice });
    }}>
      <input
        type="number"
        value={newPrice}
        onChange={(e) => setNewPrice(parseFloat(e.target.value))}
      />
      <button disabled={updateMutation.isPending}>
        {updateMutation.isPending ? 'Updating...' : 'Update Price'}
      </button>
    </form>
  );
}
```

---

## Chapter 6: Strategic API Versioning (SAV)

### Evolving Your API Gracefully

Maintain different versions of your API to ensure backward compatibility.

### Common Versioning Strategies

1. **URI Versioning** (Recommended): `/v1/products`, `/v2/products`
   - Pros: Simple, visible, easy to understand
   - Cons: URL proliferation

2. **Query Parameter**: `/products?version=1`
   - Pros: Clean URIs
   - Cons: Version info can be lost

3. **Header Versioning**: `X-API-Version: 1`
   - Pros: Clean URIs, content negotiation
   - Cons: Less discoverable

4. **Content Negotiation**: `Accept: application/vnd.example.v1+json`
   - Pros: RESTful
   - Cons: Complex to implement

### Best Practices

- Choose a strategy and stick to it
- Document thoroughly
- Support older versions for 6-12 months
- Communicate changes proactively
- Reserve breaking changes for major versions
- Deprecate, don't immediately remove

### Elysia.js Example - URI Versioning

```typescript
import { Elysia, t } from 'elysia';

// API Version 1
const v1 = new Elysia({ prefix: '/v1' })
  .get('/products', () => ([
    { id: 1, name: 'Laptop Pro', price: 1200 },
    { id: 2, name: 'Mechanical Keyboard', price: 150 }
  ]))
  .post('/products', ({ body }) => ({
    message: 'Product created in v1',
    product: { id: Date.now(), ...body }
  }), {
    body: t.Object({
      name: t.String(),
      price: t.Number()
    })
  });

// API Version 2 - includes category field
const v2 = new Elysia({ prefix: '/v2' })
  .get('/products', () => ([
    { id: 1, name: 'Laptop Pro', price: 1200, category: 'Electronics' },
    { id: 2, name: 'Mechanical Keyboard', price: 150, category: 'Peripherals' }
  ]))
  .post('/products', ({ body }) => ({
    status: 'success',
    data: { id: Date.now(), ...body },
    version: 'v2'
  }), {
    body: t.Object({
      name: t.String(),
      price: t.Number(),
      category: t.String() // New required field in v2
    })
  });

const app = new Elysia()
  .use(v1)
  .use(v2)
  .listen(3000);
```

---

## Chapter 7: Intelligent Data Pagination (IDP)

### The Necessity of Segmented Data Delivery

Never fetch entire datasets in a single request. Segment large datasets into manageable chunks.

### Benefits of IDP

- **Reduced Network Load**: Smaller response sizes
- **Improved Server Performance**: Less data to process
- **Enhanced Client-Side Performance**: Faster rendering
- **Scalability**: Handle growing data volumes
- **Better User Experience**: Faster perceived load times

### Pagination Strategies

**1. Offset-based (Page-based)**
- Parameters: `page`, `pageSize` or `offset`, `limit`
- Example: `/api/products?page=2&pageSize=10`
- Pros: Simple, easy to navigate to specific pages
- Cons: Inefficient for large datasets, prone to shifting issues

**2. Cursor-based (Keyset-based)**
- Parameters: `limit`, `after` (cursor)
- Example: `/api/products?limit=10&after=product_xyz`
- Pros: More efficient for large datasets, robust against insertions/deletions
- Cons: Cannot jump to specific pages

### Elysia.js Example - Offset Pagination

```typescript
app.get("/api/products", async ({ query }) => {
  const page = parseInt(query.page) || 1;
  const limit = Math.min(parseInt(query.limit) || 10, 100); // Max 100
  const skip = (page - 1) * limit;

  const [products, totalProducts] = await Promise.all([
    prisma.product.findMany({
      skip,
      take: limit,
      where: { isDeleted: false }
    }),
    prisma.product.count({ where: { isDeleted: false } })
  ]);

  const totalPages = Math.ceil(totalProducts / limit);

  return {
    data: products,
    pagination: {
      totalProducts,
      currentPage: page,
      totalPages,
      hasNextPage: page < totalPages,
      hasPreviousPage: page > 1
    }
  };
}, {
  query: t.Object({
    page: t.Optional(t.String()),
    limit: t.Optional(t.String())
  })
});
```

### Elysia.js Example - Cursor Pagination

```typescript
app.get("/api/products", async ({ query }) => {
  const limit = Math.min(parseInt(query.limit) || 10, 100);
  const cursor = query.after;

  const products = await prisma.product.findMany({
    take: limit + 1, // Fetch one extra to check if there's more
    ...(cursor && {
      cursor: { id: cursor },
      skip: 1 // Skip the cursor itself
    }),
    where: { isDeleted: false },
    orderBy: { createdAt: 'desc' }
  });

  const hasNextPage = products.length > limit;
  const data = hasNextPage ? products.slice(0, -1) : products;
  const nextCursor = hasNextPage ? data[data.length - 1]?.id : null;

  return {
    data,
    pagination: {
      hasNextPage,
      nextCursor
    }
  };
}, {
  query: t.Object({
    limit: t.Optional(t.String()),
    after: t.Optional(t.String())
  })
});
```

---

## Chapter 8: Strategic Caching Implementation (SCI)

### Accelerating Data Delivery with Smart Storage

Store frequently accessed data in a faster, more accessible location (cache).

### Benefits of SCI

- **Dramatic Performance Improvement**: Faster response times
- **Reduced Database Load**: Offloads read requests
- **Improved Scalability**: Handle higher request volumes
- **Cost Efficiency**: Optimize database usage
- **Enhanced User Experience**: More responsive applications

### Caching Strategies

1. **In-Memory Caching**: Fast but limited to single instance
2. **Distributed Caching**: Redis/Memcached for multi-instance apps
3. **Database Caching**: Built-in database mechanisms
4. **CDN Caching**: For static assets and public responses

### Cache Invalidation Strategies

- **Time-to-Live (TTL)**: Data expires after set period
- **Write-Through**: Write to cache and database simultaneously
- **Write-Back**: Write to cache first, async to database
- **Cache-Aside**: Application manages cache and database separately

### Elysia.js Example with Bun Native Redis

```typescript
import { Elysia } from 'elysia';
import { redis } from 'bun';

const CACHE_TTL = 3600; // 1 hour in seconds

// Cache middleware
const withCache = (keyPrefix: string, ttl = CACHE_TTL) => {
  return new Elysia()
    .derive(async ({ request }) => {
      const url = new URL(request.url);
      const cacheKey = `${keyPrefix}:${url.pathname}${url.search}`;
      return { cacheKey };
    })
    .onBeforeHandle(async ({ cacheKey, set }) => {
      const cached = await redis.get(cacheKey);
      if (cached) {
        set.headers['X-Cache'] = 'HIT';
        return JSON.parse(cached);
      }
      set.headers['X-Cache'] = 'MISS';
    });
};

const app = new Elysia()
  .get("/api/products", async ({ cacheKey }) => {
    // This only runs on cache miss
    const products = await prisma.product.findMany({
      select: { id: true, name: true, price: true }
    });

    // Store in cache
    await redis.set(cacheKey, JSON.stringify(products), 'EX', CACHE_TTL);

    return products;
  }, {
    beforeHandle: [withCache('products').handle]
  })

  // Single product with caching
  .get("/api/products/:id", async ({ params }) => {
    const cacheKey = `product:${params.id}`;

    // Check cache first
    const cached = await redis.get(cacheKey);
    if (cached) return JSON.parse(cached);

    // Fetch from database
    const product = await prisma.product.findUnique({
      where: { id: params.id }
    });

    if (product) {
      await redis.set(cacheKey, JSON.stringify(product), 'EX', CACHE_TTL);
    }

    return product;
  }, {
    params: t.Object({ id: t.String() })
  })

  // Invalidate cache on update
  .patch("/api/products/:id", async ({ params, body }) => {
    const product = await prisma.product.update({
      where: { id: params.id },
      data: body
    });

    // Invalidate related caches
    await redis.del(`product:${params.id}`);
    await redis.del('products:*'); // Clear list cache

    return { id: product.id };
  })
  .listen(3000);
```

---

## Chapter 9: Endpoint Guardian Protocol (EGP)

### The Shield of API Security

Every API endpoint must have a protective layer to ensure only authorized users can access your resources.

### Benefits of EGP

- Prevents unauthorized access to sensitive data
- Protects against API abuse and excessive usage costs
- Maintains system performance by controlling access patterns
- Provides audit trails for compliance
- Enables monetization through controlled access
- Facilitates usage analytics

### Security Strategies

1. **API Key Authentication**: Unique keys for each client
2. **Rate Limiting**: Control request frequency
3. **Usage Tracking**: Monitor and log interactions
4. **Key Expiration**: Automatic rotation policies
5. **Request Validation**: Verify all incoming data
6. **Error Masking**: Prevent information leakage
7. **HTTPS Enforcement**: Encrypted communications
8. **CORS Configuration**: Control cross-origin access

### Elysia.js Example - API Key Authentication with Rate Limiting

```typescript
import { Elysia, t } from 'elysia';
import { rateLimit } from 'elysia-rate-limit';

// Prisma Schema for API keys
// model ApiKey {
//   id         String    @id @default(cuid())
//   key        String    @unique
//   name       String
//   userId     String
//   user       User      @relation(fields: [userId], references: [id])
//   isActive   Boolean   @default(true)
//   rateLimit  Int       @default(1000)
//   usageCount Int       @default(0)
//   lastUsed   DateTime?
//   createdAt  DateTime  @default(now())
//   expiresAt  DateTime?
// }

// API Key validation middleware
const validateApiKey = new Elysia()
  .derive(async ({ headers, error }) => {
    const apiKey = headers['x-api-key'];

    if (!apiKey) {
      return error(401, {
        error: 'API key required',
        message: 'Include X-API-Key header with your request'
      });
    }

    const keyRecord = await prisma.apiKey.findUnique({
      where: { key: apiKey },
      include: { user: true }
    });

    if (!keyRecord || !keyRecord.isActive) {
      return error(401, { error: 'Invalid or inactive API key' });
    }

    // Check expiration
    if (keyRecord.expiresAt && keyRecord.expiresAt < new Date()) {
      return error(401, { error: 'API key has expired' });
    }

    // Rate limiting check
    const oneHourAgo = new Date(Date.now() - 60 * 60 * 1000);
    if (keyRecord.lastUsed && keyRecord.lastUsed >= oneHourAgo) {
      if (keyRecord.usageCount >= keyRecord.rateLimit) {
        return error(429, {
          error: 'Rate limit exceeded',
          resetTime: new Date(keyRecord.lastUsed.getTime() + 60 * 60 * 1000)
        });
      }
    }

    // Update usage tracking
    await prisma.apiKey.update({
      where: { id: keyRecord.id },
      data: {
        usageCount: { increment: 1 },
        lastUsed: new Date()
      }
    });

    return { user: keyRecord.user, apiKey: keyRecord };
  });

const app = new Elysia()
  .use(rateLimit({
    max: 100, // 100 requests per window
    duration: 60 * 1000 // 1 minute window
  }))
  .use(validateApiKey)
  .get('/api/products', async ({ user, apiKey }) => {
    const products = await prisma.product.findMany({
      where: { deletedAt: null },
      select: { id: true, name: true, price: true, category: true }
    });

    return {
      data: products,
      meta: {
        apiKeyUsage: apiKey.usageCount,
        rateLimit: apiKey.rateLimit
      }
    };
  })
  .listen(3000);
```

---

## Quick Reference Summary

| Principle | Acronym | Key Action |
|-----------|---------|------------|
| Lean Create Payload | LCP | Minimal fields on create, return only ID |
| Patch-First Update | PFU | Use PATCH, send only changed fields |
| Selective Get Optimization | SGO | Select only needed fields |
| Safe Delete Strategy | SDS | Soft delete, check dependencies |
| Modern Frontend Integration | MFI | Use React Query + Eden Treaty |
| Strategic API Versioning | SAV | URI versioning `/v1/`, `/v2/` |
| Intelligent Data Pagination | IDP | Always paginate, use cursor for large datasets |
| Strategic Caching Implementation | SCI | Cache hot data with Redis |
| Endpoint Guardian Protocol | EGP | API keys, rate limiting, validation |

---

## Installation Commands

```bash
# Core dependencies
bun add elysia @elysiajs/swagger @elysiajs/cors

# Eden for type-safe client
bun add @elysiajs/eden

# Rate limiting
bun add elysia-rate-limit

# Prisma ORM
bun add prisma @prisma/client
bun add -d prisma

# React Query (for frontend)
bun add @tanstack/react-query axios
```
