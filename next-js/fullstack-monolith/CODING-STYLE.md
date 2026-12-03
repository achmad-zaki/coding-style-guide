# CODING STYLE — Next.js Fullstack Monolith

**Versi 1.0 · 1 Desember 2026**

Standar teknis reusable untuk pengembangan manual, OpenCode, dan Codex. Berlaku untuk Next.js App Router dengan TypeScript, REST API internal, Prisma, dan shadcn/ui. Dokumen ini tidak menetapkan fitur produk, desain visual, atau database provider tertentu.

## 1. Development Principles

- KISS & YAGNI: pilih implementasi paling sederhana yang memenuhi kebutuhan saat ini.
- DRY: ekstrak duplikasi yang memiliki tanggung jawab sama, bukan kemiripan sintaks semata.
- Single Responsibility: setiap layer mempunyai tanggung jawab jelas.
- Reuse First: periksa kode dan komponen yang sudah tersedia.
- Minimal Changes: jangan mengubah kode di luar scope.
- Security by Default: validasi dan otorisasi di server.
- Performance by Default: gunakan optimasi framework; ukur sebelum menambah kompleksitas.

Jangan mengarang kebutuhan bisnis, membuat placeholder untuk fitur yang diklaim selesai, atau menambahkan abstraksi tanpa manfaat nyata.

Istilah wajib berarti aturan default yang harus dipenuhi; opsional berarti digunakan berdasarkan kebutuhan. Pengecualian harus mempunyai alasan teknis yang jelas. PRD.md menetapkan kebutuhan produk, DESIGN.md menetapkan desain, AGENTS.md menetapkan workflow agent; dokumen ini menetapkan cara implementasi.

## 2. Technology Stack

| Teknologi                             | Tanggung jawab         | Status                                |
| ------------------------------------- | ---------------------- | ------------------------------------- |
| Next.js App Router, React, TypeScript | Framework fullstack    | Standar                               |
| Tailwind CSS, shadcn/ui, Lucide React | UI                     | Standar                               |
| Prisma                                | ORM                    | Standar untuk project dengan database |
| Better Auth                           | Authentication         | Jika membutuhkan auth                 |
| Zod                                   | Validasi               | Standar                               |
| Native fetch                          | HTTP client            | Standar                               |
| TanStack Query                        | Client server state    | Untuk data interaktif                 |
| React Hook Form + Zod resolver        | Form                   | Untuk form input                      |
| Sonner                                | Feedback               | Untuk notifikasi                      |
| CVA                                   | Component variants     | Jika diperlukan                       |
| Zustand, next-themes                  | Global state, theme    | Opsional                              |
| Vitest, Playwright                    | Automated testing      | Berdasarkan risiko                    |
| Pino, Sentry, Redis                   | Observability, caching | Opsional                              |
| npm, ESLint, Prettier                 | Tooling                | Standar                               |

Gunakan Node.js LTS yang kompatibel dan versi dependency yang terkunci. Database provider, driver adapter, versi framework, hosting dan konfigurasi OAuth ditentukan per project. Jangan mengasumsikan PostgreSQL atau MySQL sebagai satu-satunya pilihan.

## 3. Project Architecture

```text
Server Component → Service → Prisma → Database
Client Component → Custom Hook → API Layer (fetch)
→ Route Handler → Service → Prisma → Database
```

| Layer         | Tanggung jawab                    | Larangan                            |
| ------------- | --------------------------------- | ----------------------------------- |
| Component     | UI, interaksi, feedback           | Query database langsung             |
| Hook          | Query, mutation, cache            | Business logic, toast default       |
| API Layer     | HTTP request, response parsing    | Prisma, session server              |
| Route Handler | HTTP, auth, validation, status    | Business logic kompleks             |
| Service       | Business rules, ownership, Prisma | NextResponse, toast                 |
| Validation    | Schema dan tipe input             | Akses database                      |
| Lib           | Integrasi dan konfigurasi bersama | Menjadi tempat semua business logic |

Monolith satu aplikasi; tidak membuat microservice, controller, repository, atau handler layer tambahan secara default. Server Component tidak melakukan HTTP request ke API internal sendiri. Pemeriksaan akses tetap wajib ketika service dipanggil langsung.

## 4. Folder Structure

```text
prisma/
├── schema.prisma
└── migrations/
src/
├── app/
│   ├── layout.tsx
│   ├── globals.css
│   ├── (public)/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── products/[id]/page.tsx
│   ├── (auth)/
│   │   ├── layout.tsx
│   │   └── login/page.tsx
│   ├── (dashboard)/
│   │   ├── layout.tsx
│   │   └── dashboard/products/
│   │   │   ├── page.tsx
│   │   │   └── _components/
│   │   │   │   ├── product-table-section.tsx
│   │   │   │   └── product-form.tsx
│   └── api/
│   ├── auth/[...all]/route.ts
│   └── products/
│   │   │   ├── route.ts
│   │   │   └── [id]/route.ts
├── api/product.api.ts
├── components/
│   ├── ui/
│   ├── shared/
│   ├── layouts/
│   └── products/
├── hooks/use-products.ts
├── services/product.service.ts
├── validations/product.schema.ts
├── types/product.types.ts
├── constants/pagination.constants.ts
├── utils/format.ts
├── lib/
│   ├── auth.ts
│   ├── auth-client.ts
│   ├── prisma.ts
│   ├── api-response.ts
│   └── utils.ts
├── providers/query-provider.tsx
└── stores/ # Optional
tests/ # Optional
.env.example
package.json
package-lock.json
CODING-STYLE.md
```

Struktur merupakan referensi, bukan kewajiban membuat folder kosong. src/api adalah HTTP client per domain, src/app/api adalah endpoint server. Folder providers merupakan usulan penempatan konfigurasi provider.

## 5. Naming Conventions

| Elemen                        | Format                         | Contoh                                                                  |
| ----------------------------- | ------------------------------ | ----------------------------------------------------------------------- |
| File dan folder               | kebab-case                     | product-category.service.ts                                             |
| Service/schema/type/API       | suffix domain                  | product.service.ts, product.schema.ts, product.types.ts, product.api.ts |
| Hook                          | use-\*.ts                      | use-products.ts                                                         |
| Component dan type            | PascalCase                     | ProductCard, ProductCardProps                                           |
| Function, variable, schema    | camelCase                      | getProducts, createProductSchema                                        |
| Global configuration constant | UPPER_SNAKE_CASE               | MAX_PAGE_SIZE                                                           |
| Prisma model                  | singular PascalCase            | ProductCategory                                                         |
| Database table/column         | plural snake_case / snake_case | product_categories, created_at                                          |
| Enum                          | PascalCase / UPPER_SNAKE_CASE  | Role.ADMIN                                                              |

Gunakan bahasa Inggris untuk identifier, komentar, dan commit. Nama fungsi service eksplisit: getProducts, getProductById, createProduct, updateProduct, deleteProduct; bukan getAll atau handleData yang ambigu.

## 6. TypeScript Standards

- Aktifkan strict mode. Gunakan type secara default; interface jika membutuhkan kemampuan khusus seperti declaration merging.
- Gunakan z.infer, z.input, dan generated Prisma types; jangan menduplikasi bentuk yang sama.
- Hindari any, gunakan unknown dan narrowing. Jangan menggunakan assertion untuk menyembunyikan error tipe.
- Gunakan alias @/ lintas folder, relative import untuk file satu folder, import type untuk tipe. Kelompokkan external lalu internal imports. Hindari barrel export default.
- Named export default untuk modul biasa; default export untuk file khusus Next.js.
- Guard clause dengan braces, failure first, success path terakhir. Hindari nested ternary.
- Komentar bahasa Inggris menjelaskan alasan, bukan mengulang kode. Hindari commented-out code dan JSDoc yang tidak menambah informasi.

```ts
import { z } from "zod";

import type { Product } from "@/types/product.types";

export function getName(product: Product | null) {
  if (!product) {
    return "Unknown";
  }
  return product.name;
}
```

Gunakan async/await; Promise.all untuk operasi independen, sequential untuk dependensi, transaction untuk atomicity. Hindari async forEach, parallelism tanpa batas, dan await yang tidak perlu.

## 7. Backend Architecture

Gunakan Route Handler + object Service. Route menggunakan function declaration, service menggunakan object dengan async method. Parameter sederhana positional, parameter kompleks object.

```ts
export const productService = {
  async getProductById(id: string) {
    return prisma.product.findUnique({ where: { id }, select: productSelect });
  },
  async getProducts(input: GetProductsInput) {
    // Implement filtering and pagination here.
  },
};
```

Contoh bentuk di atas hanya ilustrasi; implementasi lengkap ada di bagian 42. Service mengembalikan data atau null untuk resource yang tidak ditemukan, bukan HTTP response. Jangan membuat class, repository, atau controller untuk CRUD sederhana.

## 8. REST API Standards

| Method | Endpoint           | Hasil normal        |
| ------ | ------------------ | ------------------- |
| GET    | /api/products      | 200                 |
| POST   | /api/products      | 201                 |
| GET    | /api/products/[id] | 200                 |
| PATCH  | /api/products/[id] | 200                 |
| DELETE | /api/products/[id] | 200 dengan envelope |

PUT untuk penggantian penuh jika dibutuhkan. Resource plural lowercase kebab-case. Tidak menggunakan /api/v1, /getProducts, atau /delete-product. Better Auth mengikuti endpoint library.

| Status | Makna                       |
| ------ | --------------------------- |
| 400    | Input atau JSON tidak valid |
| 401    | Belum terautentikasi        |
| 403    | Tidak memiliki izin         |
| 404    | Resource tidak ditemukan    |
| 409    | Konflik data                |
| 429    | Rate limit                  |
| 500    | Unexpected server error     |

Dynamic params pada App Router modern di-await: const { id } = await params; dengan tipe Promise<{ id: string }>.

## 9. API Response

**src/lib/api-response.ts**

```ts
import { NextResponse } from "next/server";

export const apiResponse = {
  success<T>(data: T, message = "Success", status = 200) {
    return NextResponse.json({ success: true, message, data }, { status });
  },
  error(message: string, status = 500) {
    return NextResponse.json(
      { success: false, message, data: null },
      { status },
    );
  },
};
```

Gunakan envelope konsisten pada endpoint milik aplikasi. Jangan membungkus response Better Auth. Jangan mengirim status 200 untuk kegagalan atau menggunakan 204 dengan JSON body.

## 10. Validation

Schema per domain di src/validations/. Gunakan safeParse dan pesan issue pertama untuk response 400. Schema frontend dapat digunakan bersama backend jika kontrak sama. Backend tetap wajib memvalidasi. Gunakan .partial() untuk PATCH jika sesuai dan tolak update kosong. Validasi params, query, dan body; jangan menganggap TypeScript memvalidasi data runtime.

```ts
const { searchParams } = new URL(request.url);
const result = getProductsSchema.safeParse(Object.fromEntries(searchParams));
if (!result.success) {
  return apiResponse.error(result.error.issues[0].message, 400);
}
```

Untuk repeated keys gunakan getAll. Hindari coercion boolean langsung dari string "false". JSON malformed harus menjadi 400, bukan 500; tangani SyntaxError dari parsing body secara terpisah.

## 11. Error Handling

Try/catch langsung di setiap route. Tidak membuat AppError atau centralized error handler secara default. Service mengembalikan null untuk missing resource. Route memetakan known Prisma error (misalnya P2025 → 404 untuk mutation target, P2002 → 409 untuk unique conflict). Unexpected error dicatat dengan konteks aman, client menerima pesan generik. Jangan menelan error atau membocorkan stack trace.

```ts
try {
  // Execute operation.
} catch (error) {
  console.error(
    "[POST /api/products] Unexpected error",
    error instanceof Error ? error.name : "Unknown",
  );
  return apiResponse.error("Internal server error", 500);
}
```

## 12. Authentication — Better Auth

Gunakan src/lib/auth.ts, Prisma adapter, email/password bila diperlukan, Google OAuth opsional. Contoh berikut memakai provider PostgreSQL hanya sebagai ilustrasi; sesuaikan provider dan adapter dengan project.

```ts
import { betterAuth } from "better-auth";
import { prismaAdapter } from "better-auth/adapters/prisma";

import { prisma } from "@/lib/prisma";

export const auth = betterAuth({
  database: prismaAdapter(prisma, { provider: "postgresql" }),
  emailAndPassword: { enabled: true },
  secret: process.env.BETTER_AUTH_SECRET,
  baseURL: process.env.BETTER_AUTH_URL,
  // Add socialProviders.google only when Google OAuth is enabled.
});
```

**src/app/api/auth/[...all]/route.ts**

```ts
import { toNextJsHandler } from "better-auth/next-js";
import { auth } from "@/lib/auth";

export const { GET, POST } = toNextJsHandler(auth);
```

**src/lib/auth-client.ts**

```ts
import { createAuthClient } from "better-auth/react";

export const authClient = createAuthClient();
```

Gunakan authClient.signIn.email, authClient.signUp.email, authClient.signOut, authClient.useSession, authClient.signIn.social langsung. Jangan destructure menjadi named exports atau membuat wrapper tanpa manfaat. Google callback: /api/auth/callback/google; daftarkan origin dan callback URL yang tepat pada Google Cloud. Gunakan process.env.GOOGLE_CLIENT_ID dan process.env.GOOGLE_CLIENT_SECRET hanya ketika fitur aktif.

Server Component: await auth.api.getSession({ headers: await headers() }) dari next/headers; redirect jika tidak memiliki session. Route Handler: await auth.api.getSession({ headers: request.headers }) langsung.

Instalasi dan generate schema Better Auth mengikuti dokumentasi versi terpasang; jangan menebak CLI command atau menimpa schema existing. Review perubahan schema sebelum Prisma migration. Konfigurasi role, email verification, reset password, dan session policy sesuai PRD. Jangan menganggap role otomatis tersedia pada session tanpa konfigurasi.

## 13. Authorization

Authentication bukan authorization. Route memeriksa session dan role; service menjaga ownership dan business rules. Server Component yang memanggil service langsung harus melakukan pemeriksaan yang setara. Gunakan identity dari session, bukan userId atau role yang dikirim client. UI permission hanya untuk UX. Untuk mutation resource milik pengguna, sertakan ownerId pada predicate mutation atau gunakan mekanisme atomic yang sesuai; jangan hanya mengandalkan pre-check yang dapat berubah. Return 403 atau 404 sesuai kebijakan pengungkapan resource.

## 14. Database Standards

```prisma
model Product {
  id String @id @default(cuid())
  name String
  price Int
  description String?
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  @@index([createdAt, id])
  @@map("products")
}
```

CUID untuk business models; model Better Auth mengikuti kompatibilitas ID/schema library. Model singular PascalCase, field camelCase, table plural snake_case, column snake_case dengan @map bila berbeda. Enum PascalCase dan nilai UPPER_SNAKE_CASE. Hard delete default; soft delete hanya bila kebutuhan bisnis jelas, dengan filter aktif konsisten, kebijakan unique constraint, retention dan privacy deletion. Jangan menetapkan cascade sembarangan. Index berdasarkan query aktual, foreign key dan composite sort/filter bila berguna; jangan menduplikasi index primary/unique. Gunakan EXPLAIN bila diperlukan.

Harga Int di contoh berarti rupiah bulat nonnegatif, bukan standar semua domain keuangan. Pilih representasi uang sesuai kebutuhan.

## 15. Prisma Query Standards

Gunakan singleton src/lib/prisma.ts, satu instance bersama, cache development melalui globalThis. Jangan instantiate per request atau disconnect setiap request.

```ts
// Import PrismaClient from the configured generated client.
const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};
export const prisma =
  globalForPrisma.prisma ?? new PrismaClient(/_ adapter if required _/);
if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = prisma;
}
```

Snippet singleton adalah pola, bukan konfigurasi siap jalan; import dan constructor adapter bergantung versi Prisma dan database. Jaga modul server-only; perhatikan kompatibilitas CLI.

- Explicit select untuk field yang dibutuhkan; include relasi hanya bila perlu dan batasi field relasi.
- Destructure dan mapping eksplisit pada create/update. Jangan data: requestBody.
- Filter dengan if eksplisit, gunakan !== undefined untuk angka/boolean.
- Offset pagination default page 1, limit 10, max 100; stable order dengan tie-breaker ID. Return { items, pagination: { page, limit, total, totalPages } }.
- Cursor untuk infinite scroll atau data besar: { items, nextCursor, hasMore }; cursor/order harus konsisten dan unik, ambil limit+1 untuk menentukan hasMore.
- Update/delete cek keberadaan dengan select ID, return null bila tidak ada; tangani P2025 akibat race. Ownership harus tetap aman pada mutation.
- Single CRUD tidak perlu transaction tambahan. Array $transaction untuk operasi independen yang harus atomic; interactive transaction untuk operasi dependent. Gunakan tx pada seluruh operasi terkait, jaga singkat, jangan melakukan network call di dalam transaction.
- Hindari N+1, unbounded findMany, dan raw SQL tidak terparameterisasi. Case sensitivity search bergantung provider/collation; jangan menambahkan mode: "insensitive" tanpa memastikan dukungan.

## 16. Database Migration

```bash
npx prisma migrate dev --name create_products
npx prisma generate

# Production deployment

npx prisma migrate deploy
```

Migration sejak awal, commit prisma/migrations, nama snake_case. Review SQL dan risiko kehilangan data. Jangan mengubah migration yang sudah diterapkan; buat migration baru. Jangan menggunakan db push atau migrate reset pada production. Untuk database existing, lakukan baseline sesuai kebutuhan. Generate client pada proses build sesuai konfigurasi versi. Contoh command berlaku untuk provider yang mendukung Prisma Migrate.

## 17. Environment Variables

Akses process.env langsung, tanpa env.ts atau library validasi tambahan. Pastikan konfigurasi wajib tersedia sebelum aplikasi berjalan; non-null assertion bukan validasi runtime. Kelompokkan .env dan .env.example berdasarkan layanan.

```dotenv
# Application

NEXT_PUBLIC_APP_URL=http://localhost:3000

# Database

DATABASE_URL=

# Better Auth

BETTER_AUTH_SECRET=
BETTER_AUTH_URL=http://localhost:3000

# Google OAuth (optional)

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
```

Hanya masukkan variabel fitur yang digunakan. Commit template tanpa credential, ignore file rahasia, atur production melalui deployment platform. NEXT_PUBLIC hanya untuk data yang aman dipublikasikan. Jangan log secret.

## 18. Frontend Architecture

Server Component default; gunakan "use client" hanya pada boundary yang membutuhkan interaksi, hook, atau browser API. Halaman publik dan konten SEO menggunakan server fetching langsung ke service. Dashboard dan interaksi menggunakan TanStack Query melalui REST API. Server data privat tidak boleh masuk cache publik. Props lintas boundary harus serializable. Jangan import Prisma/auth server ke client bundle.

## 19. API Layer

Native fetch, tanpa Axios atau custom HTTP client global. src/api/product.api.ts berisi object per domain dengan method eksplisit. Periksa response.ok, parse envelope, throw Error untuk kegagalan, tangani response non-JSON secara aman. Gunakan Content-Type JSON untuk body JSON, encode path/query, dan teruskan AbortSignal dari queryFn jika tersedia. Jangan menyimpan token secara manual jika session cookie Better Auth sudah menangani autentikasi. Contoh lengkap di bagian 42.

## 20. Data Fetching

TanStack Query untuk client server state. Pasang QueryClientProvider melalui Client Component pada layout yang relevan. Instance browser stabil, jangan berbagi cache server lintas request. Pilih staleTime/retry berdasarkan kebutuhan, bukan angka universal. Jangan retry 401/403 secara membabi buta. Untuk data SEO, Server Component tetap mengambil data langsung. Hydration/prefetch hanya bila bermanfaat.

```tsx
"use client";
import { useState, type ReactNode } from "react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

export function QueryProvider({ children }: { children: ReactNode }) {
  const [client] = useState(() => new QueryClient());
  return <QueryClientProvider client={client}>{children}</QueryClientProvider>;
}
```

Jika menggunakan Suspense yang dapat membuang initial render, gunakan pola provider yang direkomendasikan versi TanStack Query terpasang.

## 21. Query & Mutation

Query Key Factory berada dalam file custom hook. Array key mencakup semua filter, search, pagination dan scope yang memengaruhi hasil. Gunakan prefix list/detail agar invalidation tepat. Jangan gunakan key sama untuk query biasa dan infinite query. Bersihkan cache privat ketika identitas berubah/logout. Gunakan useMutation untuk perubahan, invalidation dalam hook setelah sukses; return promise invalidation jika pending perlu menunggu refresh. Toast di component. Optimistic update hanya jika diperlukan, dengan cancel, snapshot, rollback dan reconciliation. Hindari reload halaman.

## 22. Form Handling

React Hook Form + zodResolver, schema bersama jika kontrak sama. Untuk schema transform gunakan tipe input/output yang sesuai (z.input dan z.output). Gunakan shadcn/ui Field atau pola form yang tersedia pada versi project, label dan pesan error terkait input. Submit melalui useMutation, disable saat pending, reset/close setelah sukses bila diperlukan. Validasi server tetap wajib. Jangan membuat generic form builder tanpa kebutuhan.

## 23. State Management

| State                       | Pilihan                              |
| --------------------------- | ------------------------------------ |
| UI lokal                    | useState                             |
| Lokal kompleks              | useReducer                           |
| Form                        | React Hook Form                      |
| Server data                 | TanStack Query                       |
| Session                     | Better Auth                          |
| Filter yang dapat dibagikan | URL Search Params                    |
| Shared sederhana            | React Context                        |
| Global kompleks             | Zustand opsional, stores/\*.store.ts |
| Theme                       | next-themes jika dibutuhkan          |

Jangan menduplikasi server data/session ke Zustand. Hindari Redux sebagai dependency default. Jangan menyimpan derived state yang dapat dihitung langsung.

## 24. Component Structure

components/ui untuk primitive shadcn; shared untuk lintas domain; layouts untuk navigasi; components/[domain] untuk domain lintas halaman; app/\*\*/\_components untuk komponen khusus route. Jangan mengekstrak komponen reusable sebelum dibutuhkan. Hindari folder components tanpa pengelompokan.

## 25. React Coding Standards

```tsx
type ProductCardProps = { name: string; onDelete: () => void };

export function ProductCard({ name, onDelete }: ProductCardProps) {
  return <button onClick={onDelete}>{name}</button>;
}
```

Function declaration, PascalCase, props type dengan suffix Props sebelum component, destructuring, named export. Tidak menggunakan React.FC default. Inline event untuk operasi sederhana (onClick={() => setOpen(true)}); named function handleSubmit untuk beberapa langkah, sebelum return. Callback prop prefix on. Hindari nested ternary, conditional hooks, useCallback tanpa alasan. Jangan menulis ulang komponen generated shadcn hanya demi gaya deklarasi.

## 26. Loading, Error & Empty State

Partial loading dengan data component terpisah. Header, toolbar, navigasi tetap tampil. Skeleton sesuai bentuk data. Initial loading gunakan isPending untuk query aktif; background isFetching tidak menghilangkan data yang sudah tersedia. Untuk disabled query bedakan pending dan fetching. Error tanpa data tampilkan retry; background error pertahankan data bila aman. Empty state setelah sukses dan items kosong. Gunakan keepPreviousData untuk pagination jika sesuai. Server Component dapat memakai Suspense pada bagian data. Hindari loading.tsx pada level yang mengganti seluruh halaman tanpa kebutuhan.

## 27. Toast & Feedback

Sonner dari shadcn/ui; Toaster satu kali pada root layout. Toast pada component, invalidation pada hook. Gunakan success/error untuk mutation, toast.promise opsional untuk proses panjang. Jangan toast GET sukses, jangan menggandakan feedback, gunakan inline error untuk validasi form. Jangan tampilkan pesan internal database.

## 28. Styling Standards

Tailwind static class langsung, cn untuk conditional/merge, CVA untuk reusable variants.

```tsx
<div
  className={cn(
    "rounded-lg border p-4",
    isActive && "border-primary",
    className,
  )}
/>
```

Gunakan semantic tokens bg-background, text-foreground, bg-card, text-muted-foreground; jangan hardcode warna jika token tersedia. Mobile-first, hindari @apply berlebihan dan inline style kecuali nilai dinamis. Jangan membangun class dinamis yang tidak dapat dideteksi Tailwind; mapping ke string class lengkap. Prettier Tailwind plugin untuk sorting.

```ts
const cardVariants = cva("rounded-lg border", {
  variants: { size: { sm: "p-2", md: "p-4" } },
  defaultVariants: { size: "md" },
});
```

## 29. shadcn/ui Standards

Composition: pertahankan primitive, modifikasi global hanya untuk design system. Gunakan komponen tersedia sebelum membuat sendiri. Jangan memasukkan business logic ke ui atau membuat wrapper yang sekadar meneruskan props. Lucide React default. Pertahankan keyboard navigation, focus, accessible label dan semantics. Install komponen sesuai kebutuhan. Desain tidak harus terlihat seperti default shadcn.

## 30. Utility Functions

src/utils/format.ts, string.ts, atau product.utils.ts berdasarkan kebutuhan. src/lib/utils.ts tetap untuk cn. Pure function bila memungkinkan, function declaration, named export, camelCase. Utamakan Intl sebelum library tambahan. Tidak ada database query, HTTP request, atau business rules dalam utility. Jangan ekstrak operasi sederhana sekali pakai.

```ts
export function formatCurrency(value: number) {
  return new Intl.NumberFormat("id-ID", {
    style: "currency",
    currency: "IDR",
  }).format(value);
}
```

## 31. Constants

Global constants di src/constants/\*.constants.ts, lokal dekat pemakaian. UPPER_SNAKE_CASE, as const untuk literal type. Jangan duplikasi enum Prisma, menyimpan credential, atau mengekstrak semua literal tanpa alasan.

```ts
export const DEFAULT_PAGE = 1;
export const DEFAULT_PAGE_SIZE = 10;
export const MAX_PAGE_SIZE = 100;
```

## 32. Route Groups & Layout

(public), (auth), (dashboard) sesuai area aplikasi; jangan membuat group kosong. Nama group tidak menjadi URL. Root layout untuk provider/font/metadata; nested layout untuk navigasi. API terpisah. Dynamic route [id]/[slug], not-found.tsx dan error.tsx sesuai kebutuhan. Layout bukan satu-satunya auth boundary. Gunakan next/link untuk navigasi internal. Hindari konflik URL antar group.

## 33. Security

- Validasi seluruh input eksternal, autentikasi dan otorisasi setiap akses terlindungi, ownership atomic bila diperlukan.
- Jangan mass assignment, jangan expose password/token/secret, batasi select.
- Gunakan server-only pada modul sensitif bila kompatibel dengan tooling; jangan melemahkan boundary demi CLI.
- Lindungi mutation cookie-based dari CSRF dengan pemeriksaan origin/CSRF yang sesuai; SameSite bukan satu-satunya pertahanan. Jangan mengasumsikan Better Auth melindungi endpoint custom otomatis.
- Rate limiting untuk endpoint sensitif, sesuai deployment (shared store bila multi-instance).
- Hindari raw SQL tidak terparameterisasi, sanitasi HTML jika benar-benar menerima rich text, jangan render HTML tidak tepercaya.
- Jangan log credential atau data pribadi sensitif. Jangan commit secret.
- Jangan membuat security layer tambahan tanpa kebutuhan nyata.

## 34. Performance

Gunakan next/image, next/font, next/link, Server Component, pagination, explicit select, index sesuai query. Debounce search bila perlu, dynamic import untuk komponen berat, virtualization untuk list besar. Jangan memoize otomatis. Redis hanya jika kebutuhan terukur. Caching sesuai freshness dan isolation pengguna; invalidasi cache yang relevan. Ukur dengan Lighthouse, React Profiler, database EXPLAIN dan metrik nyata sebelum/sesudah.

## 35. SEO & Metadata

Native Metadata API, root title template dan description, static metadata pada halaman statis, generateMetadata untuk dynamic page. sitemap.ts/robots.ts untuk situs publik, canonical dan Open Graph sesuai kebutuhan, JSON-LD bila relevan. Dashboard/private noindex bukan mekanisme keamanan. Semantic HTML dan konten utama server-rendered. Jangan expose data privat pada metadata.

```ts
import type { Metadata } from "next";
export const metadata: Metadata = {
  title: { default: "My Application", template: "%s | My Application" },
  description: "Application description",
};
```

## 36. Logging

Native console awal, console.error untuk unexpected error dan console.warn untuk warning. Sertakan endpoint/operation dan konteks aman. Jangan log seluruh request body, cookie, token atau credential. Pino untuk structured logging jika diperlukan, Sentry untuk monitoring jika diperlukan. Audit log terpisah dari application log. Hapus debug log yang tidak diperlukan.

## 37. Code Quality

ESLint + Prettier, strict TypeScript, 2 spaces, double quotes, semicolon, trailing comma, printWidth 80 sebagai target. Jangan disable rule untuk menyembunyikan error. Jangan format file unrelated.

```json
{
  "semi": true,
  "singleQuote": false,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 80,
  "arrowParens": "always",
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "typecheck": "tsc --noEmit"
  }
}
```

Sesuaikan ESLint config Next.js dan Tailwind plugin dengan versi project, termasuk stylesheet Tailwind bila diperlukan. Exclude generated artifacts, build output, dan file yang tidak seharusnya diformat.

## 38. Testing

Testing berbasis risiko. Lint, typecheck, build wajib. Vitest untuk validation, utility dan business logic; integration test untuk service/database; Playwright untuk auth dan critical flow. Manual untuk responsive dan visual. Database test terpisah dari production. Prioritaskan invalid input, unauthorized, forbidden, ownership, conflict, empty state, mutation failure dan race yang relevan. Jangan mengejar coverage tanpa manfaat. Laporkan test yang tidak dijalankan.

```ts
it("rejects negative prices", () => {
  expect(
    createProductSchema.safeParse({ name: "Product", price: -1 }).success,
  ).toBe(false);
});
```

## 39. Package Management

npm dan package-lock.json; commit lockfile. npm ci pada CI/CD. Pisahkan dependencies/devDependencies. Jangan campur package manager atau menambah dependency tanpa kebutuhan. Review breaking changes sebelum major upgrade. Gunakan Node.js LTS kompatibel.

## 40. Git Standards

Conventional Commits: <type>(<scope>): <description>; scope opsional, bahasa Inggris, lowercase type/scope, imperative.

```text
feat(auth): add Google OAuth
fix(product): reject invalid price
refactor(product): simplify service layer
docs: update coding style
```

Type: feat, fix, refactor, style (formatting tanpa perubahan perilaku), docs, test, chore, perf, build, ci, revert. Satu commit satu perubahan logis. Jangan commit secret. Husky, commitlint, lint-staged opsional. Agent tidak commit/push tanpa instruksi.

## 41. Anti-Patterns

| Hindari                                    | Gunakan                      |
| ------------------------------------------ | ---------------------------- |
| Prisma langsung di Client Component        | API → service                |
| Server Component fetch API sendiri         | Service langsung dengan auth |
| Controller/repository untuk CRUD sederhana | Route + service              |
| data: requestBody                          | Mapping field eksplisit      |
| findMany tanpa batas                       | Pagination                   |
| Mengembalikan seluruh user record          | Explicit select              |
| 200 untuk error                            | HTTP status sesuai           |
| useEffect untuk seluruh server state       | TanStack Query               |
| Reload setelah mutation                    | Cache invalidation           |
| Toast dalam hook                           | Feedback pada component      |
| Full page loading untuk tabel              | Partial skeleton             |
| Global store untuk semua state             | State sesuai kebutuhan       |
| Wrapper tanpa manfaat                      | Composition                  |
| Memoization di semua component             | Optimasi terukur             |
| Menonaktifkan lint/typecheck               | Perbaiki penyebab            |
| Menganggap hidden button sebagai auth      | Server authorization         |

## 42. Implementation Reference — CRUD Products

Contoh integrasi ilustratif, bukan project siap deploy. Asumsi: Product model bagian 14, produk publik untuk read, mutation hanya ADMIN, harga rupiah bulat. Role Better Auth harus dikonfigurasi dan bertipe sesuai project. Contoh ini memakai import Prisma generated client @/generated/prisma/client sebagai usulan; sesuaikan generator. Helper response, auth, prisma, provider dan constants mengikuti bagian sebelumnya. Import UI dan feedback sesuai komponen yang telah diinstal.

### 42.1 Validation

**src/validations/product.schema.ts**

```ts
import { z } from "zod";
import {
  DEFAULT_PAGE,
  DEFAULT_PAGE_SIZE,
  MAX_PAGE_SIZE,
} from "@/constants/pagination.constants";

export const createProductSchema = z.object({
  name: z.string().trim().min(1).max(200),
  price: z.number().int().min(0).max(2147483647),
  description: z.string().max(2000).nullable().optional(),
});
export const updateProductSchema = createProductSchema
  .partial()
  .refine((data) => Object.keys(data).length > 0, {
    message: "At least one field is required",
  });
export const getProductsSchema = z.object({
  page: z.coerce.number().int().min(1).max(100000).default(DEFAULT_PAGE),
  limit: z.coerce
    .number()
    .int()
    .min(1)
    .max(MAX_PAGE_SIZE)
    .default(DEFAULT_PAGE_SIZE),
  search: z.string().trim().max(200).optional(),
});
export type CreateProductInput = z.infer<typeof createProductSchema>;
export type UpdateProductInput = z.infer<typeof updateProductSchema>;
export type GetProductsInput = z.infer<typeof getProductsSchema>;
```

### 42.2 Service

**src/services/product.service.ts**

```ts
import "server-only";
import type { Prisma } from "@/generated/prisma/client";
import { prisma } from "@/lib/prisma";
import type {
  CreateProductInput,
  UpdateProductInput,
  GetProductsInput,
} from "@/validations/product.schema";

const productSelect = {
  id: true,
  name: true,
  price: true,
  description: true,
  createdAt: true,
  updatedAt: true,
} satisfies Prisma.ProductSelect;

export const productService = {
  async getProducts({ page, limit, search }: GetProductsInput) {
    const where: Prisma.ProductWhereInput = {};
    if (search) {
      where.name = { contains: search };
    }
    const [items, total] = await Promise.all([
      prisma.product.findMany({
        where,
        select: productSelect,
        orderBy: [{ createdAt: "desc" }, { id: "desc" }],
        skip: (page - 1) * limit,
        take: limit,
      }),
      prisma.product.count({ where }),
    ]);
    return {
      items,
      pagination: { page, limit, total, totalPages: Math.ceil(total / limit) },
    };
  },
  async getProductById(id: string) {
    return prisma.product.findUnique({ where: { id }, select: productSelect });
  },
  async createProduct(data: CreateProductInput) {
    const { name, price, description } = data;
    return prisma.product.create({
      data: { name, price, description: description ?? null },
      select: productSelect,
    });
  },
  async updateProduct(id: string, data: UpdateProductInput) {
    const existing = await prisma.product.findUnique({
      where: { id },
      select: { id: true },
    });
    if (!existing) {
      return null;
    }
    const { name, price, description } = data;
    const changes: Prisma.ProductUpdateInput = {};
    if (name !== undefined) {
      changes.name = name;
    }
    if (price !== undefined) {
      changes.price = price;
    }
    if (description !== undefined) {
      changes.description = description;
    }
    return prisma.product.update({
      where: { id },
      data: changes,
      select: productSelect,
    });
  },
  async deleteProduct(id: string) {
    const existing = await prisma.product.findUnique({
      where: { id },
      select: { id: true },
    });
    if (!existing) {
      return null;
    }
    return prisma.product.delete({ where: { id }, select: { id: true } });
  },
};
```

Count dan list paralel tidak menjamin snapshot identik saat concurrent writes; gunakan isolation yang sesuai jika bisnis membutuhkan konsistensi snapshot.

### 42.3 Collection Route

**src/app/api/products/route.ts**

```ts
import { Prisma } from "@/generated/prisma/client";
import { auth } from "@/lib/auth";
import { apiResponse } from "@/lib/api-response";
import { productService } from "@/services/product.service";
import {
  createProductSchema,
  getProductsSchema,
} from "@/validations/product.schema";

export async function GET(request: Request) {
  try {
    const { searchParams } = new URL(request.url);
    const result = getProductsSchema.safeParse(
      Object.fromEntries(searchParams),
    );
    if (!result.success) {
      return apiResponse.error(result.error.issues[0].message, 400);
    }
    return apiResponse.success(await productService.getProducts(result.data));
  } catch (error) {
    console.error(
      "[GET /api/products]",
      error instanceof Error ? error.name : "Unknown",
    );
    return apiResponse.error("Internal server error", 500);
  }
}

export async function POST(request: Request) {
  try {
    const session = await auth.api.getSession({ headers: request.headers });
    if (!session) {
      return apiResponse.error("Unauthorized", 401);
    }
    if (session.user.role !== "ADMIN") {
      return apiResponse.error("Forbidden", 403);
    }
    // Example same-origin policy for cookie-authenticated mutations.
    if (request.headers.get("origin") !== process.env.BETTER_AUTH_URL) {
      return apiResponse.error("Forbidden origin", 403);
    }
    let body: unknown;
    try {
      body = await request.json();
    } catch (error) {
      if (error instanceof SyntaxError) {
        return apiResponse.error("Invalid JSON", 400);
      }
      throw error;
    }
    const result = createProductSchema.safeParse(body);
    if (!result.success) {
      return apiResponse.error(result.error.issues[0].message, 400);
    }
    return apiResponse.success(
      await productService.createProduct(result.data),
      "Product created",
      201,
    );
  } catch (error) {
    if (
      error instanceof Prisma.PrismaClientKnownRequestError &&
      error.code === "P2002"
    ) {
      return apiResponse.error("Product already exists", 409);
    }
    console.error(
      "[POST /api/products]",
      error instanceof Error ? error.name : "Unknown",
    );
    return apiResponse.error("Internal server error", 500);
  }
}
```

Origin policy ilustratif mengasumsikan BETTER_AUTH_URL adalah origin persis tanpa trailing slash dan request browser same-origin. Sesuaikan allowlist terpercaya dan CSRF policy untuk deployment, proxy, atau non-browser client. Rate limiting perlu konfigurasi nyata sebelum production.

### 42.4 Detail Route

**src/app/api/products/[id]/route.ts**

```ts
import { Prisma } from "@/generated/prisma/client";
import { auth } from "@/lib/auth";
import { apiResponse } from "@/lib/api-response";
import { productService } from "@/services/product.service";
import { updateProductSchema } from "@/validations/product.schema";

type Context = { params: Promise<{ id: string }> };

export async function GET(_request: Request, { params }: Context) {
  try {
    const { id } = await params;
    const product = await productService.getProductById(id);
    if (!product) {
      return apiResponse.error("Product not found", 404);
    }
    return apiResponse.success(product);
  } catch (error) {
    console.error(
      "[GET product]",
      error instanceof Error ? error.name : "Unknown",
    );
    return apiResponse.error("Internal server error", 500);
  }
}

export async function PATCH(request: Request, { params }: Context) {
  try {
    const session = await auth.api.getSession({ headers: request.headers });
    if (!session) {
      return apiResponse.error("Unauthorized", 401);
    }
    if (session.user.role !== "ADMIN") {
      return apiResponse.error("Forbidden", 403);
    }
    if (request.headers.get("origin") !== process.env.BETTER_AUTH_URL) {
      return apiResponse.error("Forbidden origin", 403);
    }
    const { id } = await params;
    let body: unknown;
    try {
      body = await request.json();
    } catch (error) {
      if (error instanceof SyntaxError) {
        return apiResponse.error("Invalid JSON", 400);
      }
      throw error;
    }
    const result = updateProductSchema.safeParse(body);
    if (!result.success) {
      return apiResponse.error(result.error.issues[0].message, 400);
    }
    const product = await productService.updateProduct(id, result.data);
    if (!product) {
      return apiResponse.error("Product not found", 404);
    }
    return apiResponse.success(product, "Product updated");
  } catch (error) {
    if (error instanceof Prisma.PrismaClientKnownRequestError) {
      if (error.code === "P2025") {
        return apiResponse.error("Product not found", 404);
      }
      if (error.code === "P2002") {
        return apiResponse.error("Product already exists", 409);
      }
    }
    console.error(
      "[PATCH product]",
      error instanceof Error ? error.name : "Unknown",
    );
    return apiResponse.error("Internal server error", 500);
  }
}

export async function DELETE(request: Request, { params }: Context) {
  try {
    const session = await auth.api.getSession({ headers: request.headers });
    if (!session) {
      return apiResponse.error("Unauthorized", 401);
    }
    if (session.user.role !== "ADMIN") {
      return apiResponse.error("Forbidden", 403);
    }
    if (request.headers.get("origin") !== process.env.BETTER_AUTH_URL) {
      return apiResponse.error("Forbidden origin", 403);
    }
    const { id } = await params;
    const product = await productService.deleteProduct(id);
    if (!product) {
      return apiResponse.error("Product not found", 404);
    }
    return apiResponse.success(null, "Product deleted");
  } catch (error) {
    if (
      error instanceof Prisma.PrismaClientKnownRequestError &&
      error.code === "P2025"
    ) {
      return apiResponse.error("Product not found", 404);
    }
    console.error(
      "[DELETE product]",
      error instanceof Error ? error.name : "Unknown",
    );
    return apiResponse.error("Internal server error", 500);
  }
}
```

Untuk model yang menggunakan ownerId, tambahkan predicate ownership pada service mutation. Validasi format ID sesuai kontrak project bila diperlukan.

### 42.5 API Contract dan Native Fetch

**src/types/product.types.ts — DTO JSON berbeda dari Prisma Date.**

```ts
export type Product = {
  id: string;
  name: string;
  price: number;
  description: string | null;
  createdAt: string;
  updatedAt: string;
};
export type ProductPage = {
  items: Product[];
  pagination: {
    page: number;
    limit: number;
    total: number;
    totalPages: number;
  };
};
```

**src/api/product.api.ts**

```ts
import type { Product, ProductPage } from "@/types/product.types";
import type {
  CreateProductInput,
  UpdateProductInput,
  GetProductsInput,
} from "@/validations/product.schema";

// Local domain helper, not a global HTTP client.
async function readResponse<T>(response: Response): Promise<T> {
  const result = await response.json().catch(() => null);
  if (!response.ok || result?.success !== true) {
    throw new Error(
      typeof result?.message === "string" ? result.message : "Request failed",
    );
  }
  return result.data as T;
}

export const productApi = {
  async getProducts(filters: GetProductsInput, signal?: AbortSignal) {
    const query = new URLSearchParams({
      page: String(filters.page),
      limit: String(filters.limit),
    });
    if (filters.search) {
      query.set("search", filters.search);
    }
    return readResponse<ProductPage>(
      await fetch(`/api/products?${query}`, { signal }),
    );
  },
  async getProductById(id: string, signal?: AbortSignal) {
    return readResponse<Product>(
      await fetch(`/api/products/${encodeURIComponent(id)}`, { signal }),
    );
  },
  async createProduct(data: CreateProductInput) {
    return readResponse<Product>(
      await fetch("/api/products", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(data),
      }),
    );
  },
  async updateProduct({ id, data }: { id: string; data: UpdateProductInput }) {
    return readResponse<Product>(
      await fetch(`/api/products/${encodeURIComponent(id)}`, {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(data),
      }),
    );
  },
  async deleteProduct(id: string) {
    return readResponse<null>(
      await fetch(`/api/products/${encodeURIComponent(id)}`, {
        method: "DELETE",
      }),
    );
  },
};
```

Generic response assertion di atas mengasumsikan kontrak API internal terpercaya; bukan runtime validation atas data. Gunakan schema response bila kontrak tidak terpercaya atau membutuhkan jaminan runtime. Helper lokal hanya mengurangi duplikasi parsing pada domain ini.

### 42.6 Custom Hooks

**src/hooks/use-products.ts**

```ts
import {
  keepPreviousData,
  useMutation,
  useQuery,
  useQueryClient,
} from "@tanstack/react-query";
import { productApi } from "@/api/product.api";
import type { GetProductsInput } from "@/validations/product.schema";

export const productKeys = {
  all: ["products"] as const,
  lists: () => [...productKeys.all, "list"] as const,
  list: (filters: GetProductsInput) =>
    [...productKeys.lists(), filters] as const,
  detail: (id: string) => [...productKeys.all, "detail", id] as const,
};
export function useProducts(filters: GetProductsInput) {
  return useQuery({
    queryKey: productKeys.list(filters),
    queryFn: ({ signal }) => productApi.getProducts(filters, signal),
    placeholderData: keepPreviousData,
  });
}
export function useProduct(id: string) {
  return useQuery({
    queryKey: productKeys.detail(id),
    queryFn: ({ signal }) => productApi.getProductById(id, signal),
  });
}
export function useCreateProduct() {
  const client = useQueryClient();
  return useMutation({
    mutationFn: productApi.createProduct,
    onSuccess: () =>
      client.invalidateQueries({ queryKey: productKeys.lists() }),
  });
}
export function useUpdateProduct() {
  const client = useQueryClient();
  return useMutation({
    mutationFn: productApi.updateProduct,
    onSuccess: async (product) => {
      client.setQueryData(productKeys.detail(product.id), product);
      await client.invalidateQueries({ queryKey: productKeys.lists() });
    },
  });
}
export function useDeleteProduct() {
  const client = useQueryClient();
  return useMutation({
    mutationFn: productApi.deleteProduct,
    onSuccess: async (_data, id) => {
      await client.invalidateQueries({
        queryKey: productKeys.detail(id),
        exact: true,
      });
      await client.invalidateQueries({ queryKey: productKeys.lists() });
    },
  });
}
```

Setelah delete, component detail yang sedang terbuka perlu navigasi/close sesuai UX; jangan menampilkan data resource yang sudah dihapus.

### 42.7 Partial Loading dan Form

page.tsx tetap Server Component; autentikasi dashboard diperiksa pada server, bukan hanya layout. Contoh berikut mengasumsikan route khusus admin.

```tsx
import { headers } from "next/headers";
import { redirect } from "next/navigation";
import { auth } from "@/lib/auth";
import { ProductTableSection } from "./_components/product-table-section";
import { ProductForm } from "./_components/product-form";

export default async function ProductPage() {
  const session = await auth.api.getSession({ headers: await headers() });
  if (!session) {
    redirect("/login");
  }
  if (session.user.role !== "ADMIN") {
    redirect("/");
  }
  return (
    <main>
      <h1>Products</h1>
      <ProductForm />
      <ProductTableSection />
    </main>
  );
}
```

**\_components/product-table-section.tsx**

```tsx
"use client";
import { useState } from "react";
import { toast } from "sonner";
import { Button } from "@/components/ui/button";
import { Skeleton } from "@/components/ui/skeleton";
import { useProducts, useDeleteProduct } from "@/hooks/use-products";

export function ProductTableSection() {
  const [page, setPage] = useState(1);
  const { data, isPending, isError, isFetching, refetch } = useProducts({
    page,
    limit: 10,
  });
  const deletion = useDeleteProduct();
  function handleDelete(id: string) {
    if (!window.confirm("Delete this product?")) {
      return;
    }
    deletion.mutate(id, {
      onSuccess: () => toast.success("Product deleted"),
      onError: (error) => toast.error(error.message),
    });
  }
  if (isPending) {
    return <Skeleton className="h-40 w-full" />;
  }
  if (!data && isError) {
    return <Button onClick={() => refetch()}>Retry</Button>;
  }
  if (!data) {
    return null;
  }
  return (
    <section aria-busy={isFetching}>
      {isError && <p role="alert">Refresh failed. Showing previous data.</p>}
      {data.items.length === 0 && <p>No products found</p>}
      <ul>
        {data.items.map((product) => (
          <li key={product.id}>
            {product.name} — {product.price}
            <Button
              disabled={deletion.isPending}
              onClick={() => handleDelete(product.id)}
            >
              Delete
            </Button>
          </li>
        ))}
      </ul>
      <Button disabled={page === 1} onClick={() => setPage(page - 1)}>
        Previous
      </Button>
      <Button
        disabled={isFetching || page >= data.pagination.totalPages}
        onClick={() => setPage(page + 1)}
      >
        Next
      </Button>
    </section>
  );
}
```

**\_components/product-form.tsx**

```tsx
"use client";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { toast } from "sonner";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { useCreateProduct } from "@/hooks/use-products";
import {
  createProductSchema,
  type CreateProductInput,
} from "@/validations/product.schema";

export function ProductForm() {
  const creation = useCreateProduct();
  const form = useForm<CreateProductInput>({
    resolver: zodResolver(createProductSchema),
    defaultValues: { name: "", price: 0 },
  });
  function handleSubmit(data: CreateProductInput) {
    creation.mutate(data, {
      onSuccess: () => {
        toast.success("Product created");
        form.reset();
      },
      onError: (error) => toast.error(error.message),
    });
  }
  return (
    <form onSubmit={form.handleSubmit(handleSubmit)}>
      <label htmlFor="name">Name</label>
      <Input
        id="name"
        {...form.register("name")}
        aria-invalid={!!form.formState.errors.name}
        aria-describedby="name-error"
      />
      <p id="name-error">{form.formState.errors.name?.message}</p>
      <label htmlFor="price">Price</label>
      <Input
        id="price"
        type="number"
        {...form.register("price", { valueAsNumber: true })}
        aria-invalid={!!form.formState.errors.price}
        aria-describedby="price-error"
      />
      <p id="price-error">{form.formState.errors.price?.message}</p>
      <Button type="submit" disabled={creation.isPending}>
        {creation.isPending ? "Saving..." : "Save"}
      </Button>
    </form>
  );
}
```

UI contoh sengaja minimal: gunakan AlertDialog shadcn untuk confirmation production, Field sesuai versi, URL state untuk filter yang perlu dibagikan, dan tangani halaman kosong setelah delete. Update menggunakan useUpdateProduct dengan schema update dan pola feedback yang sama; editor update visual tidak dituliskan ulang. Seluruh endpoint dan client method CRUD tersedia di atas.

### 42.8 Public Server Component

```tsx
import { notFound } from "next/navigation";
import { productService } from "@/services/product.service";

export default async function PublicProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const product = await productService.getProductById(id);
  if (!product) {
    notFound();
  }
  return (
    <main>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
    </main>
  );
}
```

Contoh read publik hanya berlaku jika seluruh product memang boleh dipublikasikan; bila ada publication status, service harus memfilter resource publik.

## 43. Definition of Done

- [ ] Implementasi sesuai PRD, DESIGN, dan scope perubahan.
- [ ] Struktur layer, naming, import dan type sesuai standar.
- [ ] API status/envelope konsisten; malformed JSON dan invalid input ditangani.
- [ ] Authentication, role, ownership dan CSRF diperiksa pada server.
- [ ] Tidak ada credential, sensitive field, atau mass assignment.
- [ ] Prisma select, pagination, index dan migration ditinjau.
- [ ] UI loading parsial, error, empty, pending dan feedback tersedia.
- [ ] Cache invalidation sesuai resource; data privat terisolasi.
- [ ] Responsive dan accessibility diperiksa.
- [ ] Tidak ada placeholder, debug log atau dependency yang tidak perlu.
- [ ] npm run lint berhasil.
- [ ] npm run typecheck berhasil.
- [ ] npm run build berhasil.
- [ ] Pengujian relevan dijalankan dan hasil dilaporkan.
- [ ] Dokumentasi/config template diperbarui jika diperlukan.
- [ ] Blocker, asumsi, pengecualian, dan test yang belum dijalankan dilaporkan.

### 43.1 Batas workflow AI agent

Perubahan sederhana dapat langsung diimplementasikan. Fitur baru memerlukan planning; perubahan arsitektur/database, dependency baru, refactoring besar dan tindakan destruktif memerlukan persetujuan. Commit/push hanya berdasarkan instruksi. Detail workflow berada di AGENTS.md, bukan diduplikasi di sini.

### 43.2 Catatan penerapan

Dokumen ini merupakan standar lintas project, bukan hasil pengujian repository tertentu. Snippet tidak dikompilasi atau dijalankan. Konfigurasi Prisma generator/adapter, Better Auth CLI dan role, provider database, versi shadcn/Tailwind, CSRF dan rate limiting harus disesuaikan dan diverifikasi pada project aktual. Nama Product, role ADMIN, batas panjang field, batas page contoh, provider PostgreSQL pada snippet auth, dan folder providers merupakan ilustrasi teknis, bukan requirement produk baru. Contoh CRUD memakai beberapa baris ringkas untuk keterbacaan dokumen; formatter project tetap menjadi acuan akhir.
