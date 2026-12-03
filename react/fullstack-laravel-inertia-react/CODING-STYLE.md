# Personal Coding Style — Laravel, Inertia.js & React

**Versi 1.0 · 3 Desember 2026**

## 1. Tujuan dan ruang lingkup

Dokumen ini menetapkan standar pengembangan aplikasi monolith Laravel + Inertia.js + React + TypeScript. Berlaku untuk kode baru dan perubahan kode oleh developer maupun AI coding agent (Codex, OpenCode). Versi dependency mengikuti project yang bersangkutan; jangan melakukan upgrade tanpa persetujuan.

Kata **wajib** berarti aturan yang harus dipenuhi; **opsional** berarti digunakan jika kebutuhan nyata membenarkannya. Contoh menggunakan fitur Product sebagai ilustrasi, bukan kebutuhan produk.

### 1.1 Prinsip utama

- Utamakan readability, maintainability, type safety, keamanan, dan kesederhanaan.
- Terapkan KISS, YAGNI, DRY secara proporsional; jangan membuat abstraction hanya untuk menghilangkan sedikit duplikasi.
- Gunakan konvensi native framework sebelum menambah dependency.
- Pisahkan tanggung jawab, bukan sekadar memecah file.
- Jangan melakukan refactor di luar scope pekerjaan tanpa alasan dan persetujuan.
- Jangan membuat REST API untuk menduplikasi fungsi Inertia.

## 2. Technology stack

| Teknologi                    | Penggunaan                                      |
| ---------------------------- | ----------------------------------------------- |
| Laravel                      | Backend, routing, authentication, authorization |
| Inertia.js                   | Navigasi, page props, form, partial reload      |
| React + TypeScript           | Frontend dengan strict mode                     |
| Tailwind CSS                 | Styling                                         |
| shadcn/ui                    | Komponen UI                                     |
| Sonner                       | Toast notification                              |
| Zustand                      | Opsional untuk global client state kompleks     |
| Eloquent                     | ORM utama                                       |
| Pest                         | Feature dan unit test                           |
| Pint, Larastan               | Formatting dan static analysis PHP              |
| ESLint, Prettier, TypeScript | Kualitas kode frontend                          |

Database engine, versi framework, deployment, dan CI/CD mengikuti kebutuhan project, bukan ditetapkan oleh dokumen ini.

## 3. Architecture

Gunakan MVC + Service Layer dalam satu aplikasi Laravel. Backend dikelompokkan berdasarkan fitur di dalam struktur bawaan framework. Frontend menggunakan hybrid structure.

```text
Browser / React + Inertia
        ↓ request
Routes → Middleware → Form Request / Authorization
        ↓
Controller → Service (jika diperlukan) → Eloquent → Database
        ↓
Resource / explicit props → Inertia Response → React Page
```

| Layer        | Tanggung jawab                                       | Batasan                                          |
| ------------ | ---------------------------------------------------- | ------------------------------------------------ |
| Route        | URL, middleware, route name                          | Tidak berisi business logic                      |
| Controller   | Orkestrasi HTTP, query/CRUD sederhana, response      | Tidak menampung business logic kompleks          |
| Form Request | Validasi input dan authorization jika relevan        | Tidak melakukan mutasi bisnis                    |
| Service      | Business logic kompleks, transaksi, koordinasi model | Tidak bergantung pada HTTP response atau Inertia |
| Model        | Relasi, cast, scope, persistence                     | Tidak menjadi tempat seluruh business workflow   |
| Resource     | Transformasi data untuk client                       | Tidak melakukan mutasi atau query tersembunyi    |
| Page         | Komposisi UI, props, navigasi                        | Tidak menduplikasi business rules server         |
| Component    | Rendering dan interaksi UI                           | Tidak mengambil alih tanggung jawab backend      |

## 4. Struktur folder

### 4.1 Backend — Group by Feature

```text
app/
├── Enums/
│   └── UserRole.php
├── Http/
│   ├── Controllers/
│   │   └── Product/
│   │       └── ProductController.php
│   ├── Middleware/
│   ├── Requests/
│   │   └── Product/
│   │       ├── StoreProductRequest.php
│   │       └── UpdateProductRequest.php
│   └── Resources/
│       └── Product/
│           └── ProductResource.php
├── Models/
│   └── Product.php
├── Policies/
│   └── ProductPolicy.php
├── Queries/                     # opsional
│   └── Product/
├── Services/                    # jika diperlukan
│   └── Product/
└── Providers/
bootstrap/
database/
├── factories/
├── migrations/
└── seeders/
routes/
├── web.php
├── admin.php
├── user.php
├── public.php
├── auth.php
└── console.php
tests/
├── Feature/
│   └── Product/
└── Unit/
```

Jangan membuat folder kosong untuk mengantisipasi kebutuhan yang belum ada. Model, Enum dan Policy mengikuti konvensi Laravel. Jika satu fitur memiliki controller berbeda untuk admin dan publik, gunakan nama yang jelas seperti AdminProductController dan PublicProductController di folder fitur yang sama.

### 4.2 Frontend — Hybrid Structure

```text
resources/js/
├── components/
│   ├── ui/                      # shadcn/ui
│   └── shared/                  # lintas fitur
├── features/
│   └── products/
│       ├── components/
│       │   ├── product-form.tsx
│       │   ├── product-table.tsx
│       │   └── product-filter.tsx
│       ├── hooks/
│       └── types/
│           └── product.ts
├── hooks/                       # lintas fitur
├── layouts/
│   ├── admin-layout.tsx
│   └── public-layout.tsx
├── lib/
│   └── utils.ts
├── pages/
│   ├── admin/
│   │   └── products/
│   │       ├── index.tsx
│   │       ├── create.tsx
│   │       └── edit.tsx
│   ├── user/
│   ├── auth/
│   ├── public/
│   └── errors/
├── types/                       # tipe global
└── app.tsx
```

- Page berdasarkan akses; komponen khusus berdasarkan fitur; komponen global berdasarkan jenis.
- Gunakan alias `@/` jika dikonfigurasi pada Vite dan TypeScript.
- Hindari circular dependency; komponen global tidak boleh bergantung pada fitur tertentu.
- Jangan menerapkan Atomic Design secara wajib. Pecah komponen berdasarkan tanggung jawab, kompleksitas dan reuse.

## 5. Naming convention

| Jenis                          | Standar                     | Contoh                          |
| ------------------------------ | --------------------------- | ------------------------------- |
| PHP class dan file             | PascalCase                  | `ProductService.php`            |
| PHP method dan variabel        | camelCase                   | `createProduct`, `$productName` |
| PHP Enum case                  | UPPER_SNAKE_CASE            | `ADMIN`                         |
| Database table                 | plural snake_case           | `product_categories`            |
| Database column                | snake_case                  | `category_id`                   |
| React file/folder              | kebab-case                  | `product-card.tsx`              |
| React component/type/interface | PascalCase                  | `ProductCard`, `Product`        |
| Hook                           | camelCase dengan prefix use | `useProductFilter`              |
| Function/variable TS           | camelCase                   | `handleSubmit`                  |
| Konstanta global               | UPPER_SNAKE_CASE            | `MAX_FILE_SIZE`                 |
| URL                            | kebab-case                  | `/admin/product-categories`     |
| Named route                    | dot notation                | `admin.products.index`          |

Gunakan bahasa Inggris untuk identifier. UI copy mengikuti bahasa produk. Nama props yang berasal dari server harus sesuai kontrak data; atribut database snake_case boleh dipertahankan pada payload dan tipe TS, tanpa transformasi casing yang tidak diperlukan.

## 6. Backend coding standards

### 6.1 Controller — Pragmatic Thin Controller

Gunakan resource method standar (`index`, `create`, `store`, `show`, `edit`, `update`, `destroy`) jika relevan. Gunakan route model binding, parameter type dan return type. CRUD sederhana boleh langsung menggunakan Eloquent.

```php
<?php

namespace App\Http\Controllers\Product;

use App\Http\Controllers\Controller;
use App\Http\Requests\Product\StoreProductRequest;
use App\Models\Product;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\Gate;
use Inertia\Inertia;
use Inertia\Response;

class ProductController extends Controller
{
    public function index(): Response
    {
        Gate::authorize('viewAny', Product::class);

        $products = Product::query()
            ->select(['id', 'name', 'price'])
            ->latest()
            ->paginate(15)
            ->withQueryString();

        return Inertia::render('admin/products/index', [
            'products' => $products,
        ]);
    }

    public function store(StoreProductRequest $request): RedirectResponse
    {
        Product::create($request->validated());

        return to_route('admin.products.index')
            ->with('success', 'Product created successfully.');
    }
}
```

Contoh store mengandalkan authorization pada Form Request berikut. Jangan menghilangkan pemeriksaan tersebut.

### 6.2 Dedicated Form Request

Setiap operasi yang membutuhkan validasi memiliki Form Request tersendiri. Gunakan `validated()` atau `safe()`; jangan menggunakan `$request->all()` untuk mass assignment. Validasi input, file, filter, dan sorting yang diterima server.

```php
<?php

namespace App\Http\Requests\Product;

use App\Models\Product;
use Illuminate\Foundation\Http\FormRequest;

class StoreProductRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()?->can('create', Product::class) ?? false;
    }

    public function rules(): array
    {
        return [
            'name' => ['required', 'string', 'max:255'],
            'price' => ['required', 'integer', 'min:0'],
        ];
    }
}
```

Contoh price menggunakan integer rupiah. Representasi uang pada project lain harus ditentukan secara eksplisit. Untuk update dengan unique rule, gunakan model yang sudah di-resolve oleh route binding, bukan ID bebas dari input.

### 6.3 Service Layer

Buat Service ketika operasi melibatkan beberapa model, transaksi, business rules kompleks, integrasi eksternal atau workflow yang dipakai ulang. Jangan membuat Service untuk setiap CRUD sederhana. Gunakan dependency injection dan hindari static service tanpa alasan.

```php
namespace App\Services\Order;

use App\Models\Order;
use App\Models\User;
use Illuminate\Support\Facades\DB;

class OrderService
{
    public function create(User $user, array $items): Order
    {
        return DB::transaction(function () use ($user, $items): Order {
            $order = $user->orders()->create(['status' => 'pending']);

            $order->items()->createMany($items);

            return $order;
        });
    }
}
```

Ilustrasi transaksi saja: items harus telah dinormalisasi dan diperiksa terhadap aturan bisnis, harga/stock dihitung dari sumber tepercaya, dan authorization dilakukan sebelum pemanggilan. Untuk operasi bersamaan yang memperebutkan stok, gunakan locking atau atomic update sesuai kebutuhan. Jangan melakukan network call lambat di dalam transaksi; dispatch pekerjaan eksternal setelah commit bila diperlukan.

### 6.4 Model dan Eloquent

- Gunakan Eloquent sebagai ORM utama, relationship eksplisit, casts dan `$fillable` yang sesuai.
- Query sederhana boleh di Controller/Service; query berulang menggunakan local scope; query kompleks dapat dipisahkan ke Query Class.
- Gunakan eager loading untuk menghindari N+1; pilih kolom yang diperlukan termasuk foreign key yang dibutuhkan relasi.
- Gunakan pagination untuk daftar besar; jangan mengambil semua data tanpa batas.
- Gunakan binding query dan allowlist untuk kolom sorting; hindari raw SQL dari input pengguna.
- Repository Pattern tidak wajib dan hanya diperkenalkan jika ada kebutuhan yang jelas.

```php
use Illuminate\Database\Eloquent\Builder;

public function scopeActive(Builder $query): Builder
{
    return $query->where('is_active', true);
}
```

Gunakan konvensi scope dan cast yang kompatibel dengan versi Laravel project.

### 6.5 Data transformation — Pragmatic Resource

Kirim hanya data yang dibutuhkan client. Gunakan array atau atribut eksplisit untuk data sederhana; Resource untuk kontrak kompleks atau reusable.

```php
return Inertia::render('admin/products/edit', [
    'product' => $product->only(['id', 'name', 'price']),
]);
```

```php
return Inertia::render('admin/products/index', [
    'products' => ProductResource::collection(
        Product::query()->with('category')->paginate(15)
    ),
]);
```

Resource harus mendefinisikan field secara eksplisit, menggunakan `whenLoaded()` untuk relasi bila sesuai. Bentuk paginator Resource dapat berbeda dari paginator Eloquent langsung; verifikasi kontrak `data`, `links`, dan `meta` melalui test sebelum mendefinisikan tipe frontend. Jangan mengirim password hash, token, secret, atau data internal yang tidak dibutuhkan.

## 7. Routing — Group by Access

`routes/web.php` menjadi entry point untuk file route web tambahan. Daftarkan file yang benar-benar tersedia dan jangan mendaftarkan route dua kali.

```php
// routes/web.php
require __DIR__.'/public.php';
require __DIR__.'/auth.php';
require __DIR__.'/admin.php';
require __DIR__.'/user.php';
```

```php
// routes/admin.php
use App\Http\Controllers\Product\ProductController;
use Illuminate\Support\Facades\Route;

Route::middleware(['auth', 'can:access-admin'])
    ->prefix('admin')
    ->name('admin.')
    ->group(function (): void {
        Route::resource('products', ProductController::class)
            ->only(['index', 'store']);
    });
```

Contoh membatasi resource pada method yang tersedia di contoh Controller. Definisikan Gate `access-admin` sebelum digunakan. Gunakan named routes; di frontend utamakan route helper yang sudah tersedia pada project (Wayfinder atau Ziggy), tanpa memasang keduanya secara otomatis. Jika belum ada helper, URL eksplisit diperbolehkan. Gunakan HTTP verb yang sesuai; GET tidak boleh mengubah state server.

## 8. Authentication dan authorization

- Gunakan session authentication bawaan Laravel, CSRF protection, Middleware, Gates, Policies, dan PHP Enum untuk role tetap.
- Gunakan starter kit/auth flow yang tersedia; jangan membuat mekanisme password/session sendiri.
- Gate untuk akses umum; Policy untuk akses resource dan kepemilikan data.
- Lakukan authorization setiap operasi yang relevan di backend. Route model binding bukan pengganti authorization.
- Batasi query berdasarkan tenant atau kepemilikan apabila project membutuhkannya.
- Inertia Shared Props hanya mengirim informasi user dan permission yang diperlukan UI. Menyembunyikan tombol bukan pengamanan backend.
- Jangan menggunakan package permission tambahan secara default.

```php
enum UserRole: string
{
    case ADMIN = 'admin';
    case USER = 'user';
}
```

```php
public function update(User $user, Product $product): bool
{
    return $user->role === UserRole::ADMIN;
}
```

Contoh Policy mengasumsikan semua admin boleh mengubah semua produk dan role telah di-cast ke UserRole. Aturan ownership/tenant harus ditambahkan jika dibutuhkan. Jangan menyalin contoh sebagai aturan akses universal.

## 9. React dan TypeScript

### 9.1 TypeScript Strict Mode

Aktifkan `strict: true` di tsconfig. Gunakan tipe props eksplisit, tipe domain reusable, union untuk status terbatas, dan `unknown` disertai narrowing untuk data yang belum diketahui. Hindari `any`, assertion paksa, dan `@ts-ignore` untuk menutupi kesalahan. Gunakan inference untuk variabel lokal yang sudah jelas.

```tsx
// features/products/types/product.ts
export interface Product {
  id: number;
  name: string;
  price: number;
}
```

### 9.2 Hybrid Export

Gunakan function declaration sebagai standar. Page Inertia menggunakan default export, komponen reusable menggunakan named export. Hook dan utility menggunakan named export. Pertahankan format asli komponen library/generated code jika diperlukan.

```tsx
// features/products/components/product-card.tsx
import type { Product } from "@/features/products/types/product";

interface Props {
  product: Product;
}

export function ProductCard({ product }: Props) {
  return <h2>{product.name}</h2>;
}
```

```tsx
// pages/admin/products/index.tsx
import { Head } from "@inertiajs/react";
import { ProductCard } from "@/features/products/components/product-card";
import type { Product } from "@/features/products/types/product";

interface Props {
  products: { data: Product[] };
}

export default function Index({ products }: Props) {
  return (
    <>
      <Head title="Products" />
      <h1>Products</h1>
      {products.data.map((product) => (
        <ProductCard key={product.id} product={product} />
      ))}
    </>
  );
}
```

Contoh page hanya menggunakan `data` dari paginator. Tambahkan tipe pagination ketika UI membutuhkannya.

### 9.3 Pragmatic Component Separation

Page bertanggung jawab menyusun tampilan. Pisahkan komponen jika memiliki tanggung jawab mandiri, logic yang cukup kompleks, atau dipakai ulang. Jangan membuat file tersendiri untuk setiap heading, wrapper, atau elemen sederhana. Hindari komponen yang menangani banyak workflow sekaligus. Gunakan props yang jelas; hindari prop drilling berlebihan, tetapi jangan menambah global state hanya untuk menghindari satu tingkat props.

Urutan penulisan yang disarankan: imports, types, constants, component, helper lokal. Di dalam komponen: hooks, derived values, event handlers, early return, JSX. Patuhi Rules of Hooks. Gunakan stable key dari ID data, bukan index untuk daftar yang berubah. Jangan menggunakan effect untuk menghitung nilai yang dapat diturunkan langsung dari props/state. Gunakan memoization jika ada kebutuhan terukur.

### 9.4 UI dan styling

Gunakan shadcn/ui dan Tailwind CSS. Komponen UI dasar berada di `components/ui/`, komponen lintas fitur di `components/shared/`. Gunakan `cn()` jika tersedia untuk menggabungkan class kondisional. Ikuti design system project; jangan menetapkan warna atau visual baru dari dokumen coding style. Gunakan semantic HTML, label form, keyboard navigation, focus state, dan accessible name. Tombol non-submit dalam form harus menggunakan `type="button"`.

## 10. State management dan data fetching

| Kebutuhan                                  | Standar                       |
| ------------------------------------------ | ----------------------------- |
| Server data                                | Inertia page props            |
| Auth user                                  | Inertia Shared Props          |
| Form                                       | Inertia useForm atau Form     |
| Dialog dan state lokal                     | useState                      |
| State lokal kompleks                       | useReducer                    |
| Filter/pagination yang perlu dipertahankan | URL query parameters          |
| Global client state kompleks               | Zustand jika diperlukan       |
| Navigasi                                   | Inertia Link/router           |
| Refresh sebagian data                      | Partial Reload                |
| Data berat nonkritis                       | Deferred Props                |
| Autocomplete/polling khusus                | JSON endpoint bila diperlukan |

Jangan menyalin seluruh server props ke Zustand atau local state tanpa alasan. Jangan menggunakan TanStack Query sebagai dependency default. JSON endpoint tetap wajib memiliki validation, authorization, rate limit jika relevan, dan kontrak data yang jelas. Tangani request yang sudah tidak relevan pada autocomplete agar hasil lama tidak menimpa hasil baru.

Partial reload hanya digunakan untuk page component yang sama. Gunakan `only` untuk props yang diperlukan dan evaluasi props mahal secara lazy/deferred pada server jika sesuai.

```tsx
router.get(
  "/admin/products",
  { search },
  {
    only: ["products", "filters"],
    preserveState: true,
    preserveScroll: true,
    replace: true,
  },
);
```

Contoh mengasumsikan props `filters` tersedia pada server. Gunakan debounce untuk pencarian otomatis; pertahankan filter pada pagination dengan `withQueryString()`.

## 11. Form handling

Gunakan Inertia `useForm` atau `Form` sesuai versi yang terpasang. Form Request merupakan sumber utama validasi. Validasi frontend ringan untuk UX diperbolehkan, tetapi tidak menggantikan server dan tidak menduplikasi seluruh business rules. Tampilkan field error, cegah submit ganda, dan reset form hanya setelah sukses jika relevan.

```tsx
import { useForm } from "@inertiajs/react";
import type { FormEvent } from "react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";

export function ProductForm() {
  const { data, setData, post, processing, errors } = useForm({
    name: "",
    price: "",
  });

  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    post("/admin/products");
  }

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div>
        <Label htmlFor="name">Product name</Label>
        <Input
          id="name"
          value={data.name}
          onChange={(event) => setData("name", event.target.value)}
          aria-invalid={Boolean(errors.name)}
          aria-describedby={errors.name ? "name-error" : undefined}
        />
        {errors.name && <p id="name-error">{errors.name}</p>}
      </div>
      <div>
        <Label htmlFor="price">Price</Label>
        <Input
          id="price"
          type="number"
          min="0"
          step="1"
          value={data.price}
          onChange={(event) => setData("price", event.target.value)}
          aria-invalid={Boolean(errors.price)}
          aria-describedby={errors.price ? "price-error" : undefined}
        />
        {errors.price && <p id="price-error">{errors.price}</p>}
      </div>
      <Button type="submit" disabled={processing}>
        {processing ? "Saving..." : "Save product"}
      </Button>
    </form>
  );
}
```

Contoh menggunakan string untuk input numerik agar nilai kosong tetap dapat direpresentasikan. Laravel memvalidasi integer dan persistence/cast memastikan tipe keluaran sesuai kontrak. Untuk file upload gunakan dukungan FormData Inertia; validasi ukuran dan tipe file di server.

## 12. Error handling dan notification

Gunakan exception handling Laravel secara terpusat. Jangan membungkus semua Controller/Service dengan try-catch. Tangkap exception hanya jika dapat ditangani, dipulihkan, atau diterjemahkan ke domain error yang bermakna. Jangan menelan exception atau mengirim stack trace ke client.

| Kondisi                             | Penanganan                               |
| ----------------------------------- | ---------------------------------------- |
| Mutasi berhasil                     | Flash success + Sonner                   |
| Business error yang dapat ditangani | Pesan aman, error toast atau field error |
| Validasi gagal                      | Inline field error dari Inertia          |
| Forbidden/not found                 | Error page 403/404                       |
| CSRF/session kedaluwarsa            | Pesan dan pemulihan session yang aman    |
| Server error                        | Error page 500 + logging                 |
| Maintenance                         | Error page 503                           |
| Penghapusan                         | Alert Dialog + processing state          |

Bagikan flash melalui Inertia Shared Props (atau fasilitas flash native pada versi yang mendukungnya). Pasang Toaster sekali pada root/layout; konsumsi flash sekali per kejadian agar tidak muncul berulang akibat rerender atau history navigation. Gunakan identitas pesan jika diperlukan. Jangan gunakan toast sebagai satu-satunya indikator error field. Konfigurasikan error response Inertia sesuai versi Laravel dan adapter, pertahankan HTTP status asli, serta sediakan fallback untuk request non-Inertia. Jangan log password, token, atau data sensitif.

## 13. Loading dan navigation

Gunakan persistent layout yang benar-benar didaftarkan pada page Inertia (bukan sekadar membungkus JSX dengan layout). Pertahankan sidebar/header ketika navigasi antarpage yang memakai layout sama. Gunakan `Link` untuk navigasi internal, prefetch secara selektif, deferred props untuk data berat, skeleton lokal, partial reload, dan processing state pada tombol.

```tsx
// Contoh persistent layout pada page
Index.layout = (page: React.ReactNode) => <AdminLayout>{page}</AdminLayout>;
```

Contoh mengasumsikan `Index` dan `AdminLayout` sudah diimpor/didefinisikan, serta layout menerima children. Gunakan mekanisme persistent layout yang kompatibel dengan versi Inertia project.

```php
return Inertia::render('admin/dashboard', [
    'summary' => $summary,
    'reports' => Inertia::defer(fn () => $reportService->getReports()),
]);
```

```tsx
<Deferred data="reports" fallback={<ReportSkeleton />}>
  <ReportTable reports={reports ?? []} />
</Deferred>
```

`Deferred` diimpor dari adapter React Inertia; contoh mengasumsikan props dan komponen tersedia. Fitur deferred/prefetch memerlukan versi Inertia yang mendukungnya. Jangan menunda data penting untuk akses atau konten utama tanpa alasan. Persistent layout tidak menjamin page baru tampil sebelum respons awal diterima; kurangi latency server dan gunakan prefetch/deferred sesuai kebutuhan. Jangan memblokir seluruh layar ketika hanya tabel atau form yang sedang diproses. Sediakan empty state, error state dan feedback loading yang proporsional.

## 14. Database dan keamanan

- Gunakan migration untuk perubahan schema; jangan mengedit migration yang sudah diterapkan pada lingkungan bersama tanpa strategi migrasi.
- Gunakan foreign key, unique constraint dan index sesuai integritas data dan pola query.
- Gunakan factory untuk test dan seeder untuk data awal/demo; jangan memasukkan credential produksi ke repository.
- Gunakan transaksi untuk perubahan terkait yang harus atomik; perhatikan concurrency dan idempotency jika relevan.
- Simpan secret pada environment/config; jangan mengirim secret melalui Inertia atau variabel frontend Vite.
- Gunakan `config()` di kode aplikasi, `env()` di file konfigurasi Laravel.
- Hindari `dangerouslySetInnerHTML` kecuali konten telah disanitasi secara tepat.
- Validasi upload, batasi akses file privat, dan gunakan nama file/storage path yang aman.
- Jangan menonaktifkan CSRF, authorization, atau validasi untuk mengatasi error development.

## 15. Testing — Pest + Feature Test First

Prioritaskan Feature Test untuk perilaku aplikasi dan Unit Test untuk business logic kompleks. Gunakan database testing terisolasi, factory dan `RefreshDatabase` sesuai konfigurasi. Jangan menjalankan test yang mereset database produksi.

| Area           | Cakupan minimum                                      |
| -------------- | ---------------------------------------------------- |
| Authentication | Login/akses guest sesuai fitur                       |
| Authorization  | Akses sah dan akses ditolak                          |
| CRUD utama     | Mutasi berhasil dan persistence benar                |
| Validation     | Input invalid ditolak, data tidak berubah            |
| Business logic | Happy path, edge case, failure/rollback jika relevan |
| Inertia Props  | Component dan kontrak data penting                   |
| React UI / E2E | Opsional, sesuai risiko dan kompleksitas             |

```php
use App\Enums\UserRole;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('allows admin to create a product', function (): void {
    $admin = User::factory()->create(['role' => UserRole::ADMIN]);

    $this->actingAs($admin)
        ->post(route('admin.products.store'), [
            'name' => 'Product A',
            'price' => 100000,
        ])
        ->assertRedirect(route('admin.products.index'));

    $this->assertDatabaseHas('products', ['name' => 'Product A']);
});

it('rejects invalid product data', function (): void {
    $admin = User::factory()->create(['role' => UserRole::ADMIN]);

    $this->actingAs($admin)
        ->post(route('admin.products.store'), ['name' => '', 'price' => -1])
        ->assertSessionHasErrors(['name', 'price']);
});

it('forbids regular users from creating products', function (): void {
    $user = User::factory()->create(['role' => UserRole::USER]);

    $this->actingAs($user)
        ->post(route('admin.products.store'), [
            'name' => 'Product A', 'price' => 100000,
        ])
        ->assertForbidden();
});
```

Contoh mengasumsikan Gate, Policy, Enum cast, migration dan factory telah tersedia. Jika RefreshDatabase sudah diterapkan secara global di Pest.php, jangan mendaftarkannya ulang. Test harus independen dan memeriksa perilaku, bukan detail implementasi yang tidak relevan.

## 16. Code quality dan formatting

| Tool         | Aturan                                                        |
| ------------ | ------------------------------------------------------------- |
| Laravel Pint | Preset Laravel, formatting PHP                                |
| Larastan     | Static analysis PHP; level disesuaikan dan ditetapkan project |
| ESLint       | React, TypeScript, Rules of Hooks                             |
| Prettier     | Formatting frontend                                           |
| TypeScript   | strict mode dan type checking                                 |
| Pest         | Automated testing                                             |

### 16.1 Aturan penulisan

- Indentasi 4 spasi; single quotes jika memungkinkan (JSX mengikuti formatter).
- Gunakan early return untuk mengurangi nesting; beri nama yang menjelaskan maksud.
- Gunakan parameter dan return type PHP; PHPDoc untuk generic/array shape jika diperlukan Larastan.
- Hindari magic number, hardcoded configuration, unused imports, dead code, dan debugging statements.
- Komentar menjelaskan alasan atau constraint, bukan mengulang kode.
- Jangan mematikan lint rule, mengabaikan type error atau menghapus test untuk membuat pemeriksaan lolos.
- Formatter adalah sumber kebenaran untuk detail whitespace dan quote style.

### 16.2 Quality gate

```bash
vendor/bin/pint --test
vendor/bin/phpstan analyse
npm run lint
npm run format:check
npm run types
php artisan test
npm run build
```

Nama script npm adalah standar usulan dan harus tersedia di package.json. Contoh pemetaan: `lint` → `eslint .`, `format:check` → `prettier --check resources/js`, `types` → `tsc --noEmit`, `build` → `vite build`. Sesuaikan cakupan dengan project. Jalankan formatter untuk memperbaiki format, lalu ulangi pemeriksaan. Jangan menyatakan semua check lulus bila belum dijalankan. CI/CD dan Git hooks opsional, bukan syarat default.

## 17. Workflow pengembangan dan aturan AI agent

1. Baca CODING_STYLE.md, AGENTS.md (jika ada), dokumentasi project, dependency dan kode terkait.
2. Pahami scope, kontrak data, authorization, dan acceptance criteria sebelum mengubah kode.
3. Identifikasi file yang perlu diubah; gunakan struktur dan dependency yang sudah ada.
4. Implementasikan migration/model, validation, authorization, Controller/Service dan Resource sesuai kebutuhan fitur.
5. Implementasikan page, component, form, loading dan error state dengan Inertia First.
6. Tambahkan atau perbarui test untuk perilaku yang berubah.
7. Jalankan quality gate; perbaiki masalah dalam scope tanpa menyembunyikan kegagalan.
8. Laporkan perubahan, hasil test yang benar-benar dijalankan, dan blocker atau asumsi yang tersisa.

AI agent wajib mengikuti keputusan dalam dokumen ini, tidak membuat layer/fitur/dependency tambahan tanpa kebutuhan, tidak mengubah design system atau versi framework secara sepihak, tidak menghapus perubahan pengguna, dan tidak melakukan operasi destruktif tanpa persetujuan. Jika aturan project bertentangan dengan dokumen ini, jelaskan konflik dan minta keputusan bila berdampak material. Jangan mengklaim implementasi atau pengujian yang belum dilakukan.

## 18. Definition of Done

- [ ] Acceptance criteria fitur terpenuhi.
- [ ] Struktur folder, naming dan export mengikuti standar.
- [ ] Controller ringkas; Service hanya untuk kebutuhan nyata.
- [ ] Form Request, authorization dan data exposure diperiksa.
- [ ] Query tidak menyebabkan N+1 yang diketahui dan pagination diterapkan bila diperlukan.
- [ ] Tipe frontend sesuai kontrak backend; tidak ada any tanpa alasan terdokumentasi.
- [ ] Loading, empty, error dan success state tersedia sesuai kebutuhan.
- [ ] Navigasi tidak memblokir seluruh UI tanpa alasan.
- [ ] Test untuk perilaku utama dan kegagalan relevan tersedia dan lulus.
- [ ] Pint, Larastan, ESLint, Prettier, type check, test dan build lulus.
- [ ] Tidak ada secret, debugging statement, dead code atau perubahan di luar scope.
- [ ] Blocker dan pemeriksaan yang belum dapat dijalankan dilaporkan; fitur belum dinyatakan selesai jika quality gate wajib belum lulus.

## 19. Rekap keputusan wawancara

| No. | Aspek                  | Keputusan                                         |
| --- | ---------------------- | ------------------------------------------------- |
| 1   | Architecture           | B — MVC + Service Layer                           |
| 2   | Backend structure      | B — Group by Feature                              |
| 3   | Controller             | C — Pragmatic Thin Controller                     |
| 4   | Validation             | B — Dedicated Form Request                        |
| 5   | Routing                | C — Group by Access                               |
| 6   | Frontend structure     | C — Hybrid Structure                              |
| 7   | Frontend language      | B — TypeScript Strict Mode                        |
| 8   | Naming                 | C — kebab-case frontend                           |
| 9   | React export           | D — Hybrid Export (revisi final)                  |
| 10  | Component architecture | C — Pragmatic Component Separation (revisi final) |
| 11  | State                  | B — Pragmatic State Management                    |
| 12  | Data fetching          | B — Inertia First                                 |
| 13  | Form                   | B — Inertia First + Server-side Validation        |
| 14  | Query                  | C — Eloquent + Query Scope                        |
| 15  | Transformation         | C — Pragmatic Resource                            |
| 16  | Authorization          | B — Native Laravel Authorization                  |
| 17  | Error handling         | B — Centralized Error Handling + Toast            |
| 18  | Loading                | B — Persistent Layout + Partial Loading           |
| 19  | Testing                | C — Pest + Feature Test First                     |
| 20  | Quality                | C — Strict Code Quality                           |

## 20. Catatan penerapan

Seluruh keputusan wawancara di atas merupakan standar yang disetujui. Detail tambahan seperti penempatan Query Class, alias import, nama script npm, build check, urutan penulisan komponen, dan workflow agent merupakan usulan implementasi untuk konsistensi; sesuaikan jika project memiliki alasan yang terdokumentasi. Contoh kode bersifat ilustratif dan belum diuji terhadap repository tertentu. Konfigurasi formatter, linter, static analysis, testing, dan route helper perlu disiapkan pada masing-masing project. Dokumen ini bukan pengganti PRD, DESIGN.md, atau aturan bisnis project.
