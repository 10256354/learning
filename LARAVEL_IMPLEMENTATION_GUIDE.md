# Laravel 12 + Livewire 4 Implementation Guide

## Table of Contents
1. [Project Setup](#project-setup)
2. [Directory Structure](#directory-structure)
3. [Multi-Tenancy Implementation](#multi-tenancy-implementation)
4. [Module Development Pattern](#module-development-pattern)
5. [Livewire Components](#livewire-components)
6. [RBAC Implementation](#rbac-implementation)
7. [Theme System Implementation](#theme-system-implementation)
8. [Coding Standards](#coding-standards)
9. [Testing Strategy](#testing-strategy)

---

## Project Setup

### 1. Initial Laravel Installation

```bash
# Install Laravel 12
composer create-project laravel/laravel salonhub "^12.0"
cd salonhub

# Install dependencies
composer require stancl/tenancy
composer require spatie/laravel-permission
composer require livewire/livewire:^4.0
composer require laravel/cashier
composer require stripe/stripe-php
composer require intervention/image
composer require barryvdh/laravel-debugbar --dev

# Frontend
npm install
npm install -D tailwindcss@latest postcss@latest autoprefixer@latest
npm install alpinejs
```

### 2. Environment Configuration

**.env**
```env
APP_NAME=SalonHub
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://salonhub.test

# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=salonhub
DB_USERNAME=root
DB_PASSWORD=

# Redis
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

# Queue
QUEUE_CONNECTION=redis

# Stripe
STRIPE_KEY=your_stripe_key
STRIPE_SECRET=your_stripe_secret

# AWS S3
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=
AWS_USE_PATH_STYLE_ENDPOINT=false

# Mail
MAIL_MAILER=smtp
MAIL_HOST=mailhog
MAIL_PORT=1025

# SMS (Twilio)
TWILIO_SID=
TWILIO_TOKEN=
TWILIO_FROM=
```

### 3. Tenancy Configuration

**config/tenancy.php** (after publishing)
```php
<?php

return [
    'tenant_model' => \App\Models\Tenant::class,
    
    'database' => [
        'based_on' => null, // Use single database
        'prefix' => 'tenant_',
    ],
    
    'central_domains' => [
        'salonhub.test',
        'salonhub.com',
    ],
    
    'domain_model' => \Stancl\Tenancy\Database\Models\Domain::class,
    
    'features' => [
        // We'll use custom middleware instead of subdomain routing
    ],
];
```

---

## Directory Structure

```
salonhub/
├── app/
│   ├── Core/                          # Core system functionality
│   │   ├── Multitenancy/
│   │   │   ├── Scopes/
│   │   │   │   └── TenantScope.php
│   │   │   ├── Traits/
│   │   │   │   ├── BelongsToTenant.php
│   │   │   │   └── TenantOwned.php
│   │   │   ├── Middleware/
│   │   │   │   ├── InitializeTenancy.php
│   │   │   │   └── PreventAccessFromUniversalDomains.php
│   │   │   └── TenancyManager.php
│   │   ├── RBAC/
│   │   │   ├── Models/
│   │   │   │   ├── Role.php
│   │   │   │   ├── Permission.php
│   │   │   │   └── StaffPermission.php
│   │   │   ├── Traits/
│   │   │   │   └── HasRolesAndPermissions.php
│   │   │   └── PermissionRegistrar.php
│   │   ├── Payments/
│   │   │   ├── Services/
│   │   │   │   ├── StripeService.php
│   │   │   │   └── ManualPaymentService.php
│   │   │   └── PaymentManager.php
│   │   └── Themes/
│   │       ├── ThemeManager.php
│   │       ├── ThemeLoader.php
│   │       └── ThemeCustomizer.php
│   │
│   ├── Modules/                       # Business modules
│   │   ├── Bookings/
│   │   │   ├── Http/
│   │   │   │   ├── Controllers/
│   │   │   │   │   └── BookingController.php
│   │   │   │   └── Livewire/
│   │   │   │       ├── BookingCalendar.php
│   │   │   │       ├── CreateBooking.php
│   │   │   │       └── BookingList.php
│   │   │   ├── Models/
│   │   │   │   ├── Booking.php
│   │   │   │   └── BookingStatus.php
│   │   │   ├── Policies/
│   │   │   │   └── BookingPolicy.php
│   │   │   ├── Services/
│   │   │   │   ├── BookingService.php
│   │   │   │   └── BookingReminderService.php
│   │   │   ├── Events/
│   │   │   │   ├── BookingCreated.php
│   │   │   │   └── BookingCanceled.php
│   │   │   ├── Listeners/
│   │   │   │   └── SendBookingConfirmation.php
│   │   │   ├── routes/
│   │   │   │   └── web.php
│   │   │   ├── views/
│   │   │   │   └── livewire/
│   │   │   ├── Database/
│   │   │   │   ├── Migrations/
│   │   │   │   ├── Seeders/
│   │   │   │   └── Factories/
│   │   │   ├── Providers/
│   │   │   │   └── BookingsServiceProvider.php
│   │   │   ├── Tests/
│   │   │   │   ├── Feature/
│   │   │   │   └── Unit/
│   │   │   └── module.json
│   │   │
│   │   ├── POS/
│   │   │   ├── Http/
│   │   │   │   └── Livewire/
│   │   │   │       ├── POSInterface.php
│   │   │   │       ├── InvoiceGenerator.php
│   │   │   │       └── PaymentProcessor.php
│   │   │   ├── Models/
│   │   │   │   ├── Invoice.php
│   │   │   │   ├── InvoiceItem.php
│   │   │   │   └── Payment.php
│   │   │   └── ...
│   │   │
│   │   ├── StaffManagement/
│   │   ├── CustomerManagement/
│   │   ├── Inventory/
│   │   ├── Expenses/
│   │   ├── Sales/
│   │   ├── Reporting/
│   │   ├── Marketing/
│   │   ├── Loyalty/
│   │   ├── GiftCards/
│   │   ├── TrainingManagement/
│   │   └── ...
│   │
│   ├── Platform/                      # Platform-level features
│   │   ├── Marketplace/
│   │   │   ├── Http/
│   │   │   │   ├── Controllers/
│   │   │   │   │   ├── SearchController.php
│   │   │   │   │   └── TenantDetailController.php
│   │   │   │   └── Livewire/
│   │   │   │       ├── TenantSearch.php
│   │   │   │       └── ServiceBooking.php
│   │   │   └── ...
│   │   │
│   │   ├── SuperAdmin/
│   │   │   ├── Http/
│   │   │   │   ├── Controllers/
│   │   │   │   │   ├── TenantController.php
│   │   │   │   │   ├── PackageController.php
│   │   │   │   │   └── ThemeController.php
│   │   │   │   └── Livewire/
│   │   │   │       ├── TenantManagement.php
│   │   │   │       ├── PackageBuilder.php
│   │   │   │       └── AnalyticsDashboard.php
│   │   │   └── ...
│   │   │
│   │   └── PackageManagement/
│   │       └── ...
│   │
│   ├── Models/                        # Central models
│   │   ├── Tenant.php
│   │   ├── User.php
│   │   ├── Package.php
│   │   ├── Theme.php
│   │   └── ...
│   │
│   └── Services/                      # Shared services
│       ├── NotificationService.php
│       ├── SmsService.php
│       └── FileUploadService.php
│
├── resources/
│   ├── views/
│   │   ├── layouts/
│   │   │   ├── app.blade.php          # Central app layout
│   │   │   ├── tenant.blade.php       # Tenant admin layout
│   │   │   └── guest.blade.php        # Guest layout
│   │   ├── platform/                   # Platform pages
│   │   │   ├── marketplace/
│   │   │   └── super-admin/
│   │   └── tenant/                     # Tenant admin pages
│   │       └── dashboard.blade.php
│   │
│   ├── themes/                         # Theme files
│   │   ├── alexandria/
│   │   │   ├── views/
│   │   │   │   ├── layouts/
│   │   │   │   │   └── app.blade.php
│   │   │   │   ├── home.blade.php
│   │   │   │   ├── services.blade.php
│   │   │   │   ├── booking.blade.php
│   │   │   │   └── ...
│   │   │   ├── assets/
│   │   │   │   ├── css/
│   │   │   │   ├── js/
│   │   │   │   └── images/
│   │   │   ├── livewire/
│   │   │   │   └── BookingWidget.php
│   │   │   └── theme.json
│   │   │
│   │   ├── modern-spa/
│   │   └── classic-salon/
│   │
│   └── css/
│       ├── app.css                     # Central app styles
│       └── tenant.css                  # Tenant admin styles
│
├── routes/
│   ├── web.php                         # Platform routes
│   ├── tenant.php                      # Tenant routes
│   ├── api.php                         # API routes
│   └── console.php
│
├── database/
│   ├── migrations/
│   │   ├── central/                    # Central migrations
│   │   └── tenant/                     # Tenant-scoped migrations
│   ├── seeders/
│   └── factories/
│
├── tests/
│   ├── Feature/
│   │   ├── Platform/
│   │   ├── Tenant/
│   │   └── Modules/
│   └── Unit/
│
└── config/
    ├── tenancy.php
    ├── modules.php
    └── themes.php
```

---

## Multi-Tenancy Implementation

### 1. Tenant Model

**app/Models/Tenant.php**
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Concerns\HasUlids;
use Illuminate\Database\Eloquent\SoftDeletes;

class Tenant extends Model
{
    use HasUlids, SoftDeletes;

    protected $fillable = [
        'name',
        'slug',
        'email',
        'phone',
        'type',
        'parent_tenant_id',
        'status',
        'subscription_status',
        'current_package_id',
        'domain',
        'logo',
        'metadata',
    ];

    protected $casts = [
        'metadata' => 'array',
        'subscription_starts_at' => 'datetime',
        'subscription_ends_at' => 'datetime',
        'trial_ends_at' => 'datetime',
    ];

    public function package()
    {
        return $this->belongsTo(Package::class, 'current_package_id');
    }

    public function subscription()
    {
        return $this->hasOne(TenantSubscription::class)->latest();
    }

    public function activeTheme()
    {
        return $this->hasOne(TenantTheme::class)->where('is_active', true);
    }

    public function branches()
    {
        return $this->hasMany(Tenant::class, 'parent_tenant_id');
    }

    public function parent()
    {
        return $this->belongsTo(Tenant::class, 'parent_tenant_id');
    }

    public function isActive(): bool
    {
        return $this->status === 'active';
    }

    public function isSubscriptionActive(): bool
    {
        return $this->subscription_status === 'active' 
            && $this->subscription_ends_at->isFuture();
    }

    public function hasFeature(string $feature): bool
    {
        return in_array($feature, $this->package->features ?? []);
    }

    public function hasModule(string $module): bool
    {
        return $this->hasFeature($module);
    }
}
```

### 2. Tenant Scope

**app/Core/Multitenancy/Scopes/TenantScope.php**
```php
<?php

namespace App\Core\Multitenancy\Scopes;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Scope;

class TenantScope implements Scope
{
    public function apply(Builder $builder, Model $model)
    {
        if ($tenantId = $this->getTenantId()) {
            $builder->where($model->getTable() . '.tenant_id', $tenantId);
        }
    }

    protected function getTenantId()
    {
        return tenant()?->id;
    }
}
```

### 3. BelongsToTenant Trait

**app/Core/Multitenancy/Traits/BelongsToTenant.php**
```php
<?php

namespace App\Core\Multitenancy\Traits;

use App\Core\Multitenancy\Scopes\TenantScope;
use App\Models\Tenant;

trait BelongsToTenant
{
    protected static function bootBelongsToTenant()
    {
        static::addGlobalScope(new TenantScope);

        static::creating(function ($model) {
            if (!$model->tenant_id && tenant()) {
                $model->tenant_id = tenant()->id;
            }
        });
    }

    public function tenant()
    {
        return $this->belongsTo(Tenant::class);
    }
}
```

### 4. Tenancy Initialization Middleware

**app/Core/Multitenancy/Middleware/InitializeTenancy.php**
```php
<?php

namespace App\Core\Multitenancy\Middleware;

use App\Models\Tenant;
use Closure;
use Illuminate\Http\Request;

class InitializeTenancy
{
    public function handle(Request $request, Closure $next)
    {
        $tenant = $this->resolveTenant($request);

        if ($tenant) {
            $this->initializeTenancy($tenant);
        }

        return $next($request);
    }

    protected function resolveTenant(Request $request): ?Tenant
    {
        $host = $request->getHost();
        
        // Check for custom domain
        if ($tenant = Tenant::where('domain', $host)->first()) {
            return $tenant;
        }

        // Check for tenant slug in URL
        // Pattern: salonhub.com/{tenant_slug}
        $slug = $request->segment(1);
        
        if ($slug && !$this->isCentralRoute($slug)) {
            return Tenant::where('slug', $slug)->first();
        }

        return null;
    }

    protected function isCentralRoute(string $slug): bool
    {
        $centralRoutes = ['admin', 'api', 'marketplace', 'search', 'login', 'register'];
        return in_array($slug, $centralRoutes);
    }

    protected function initializeTenancy(Tenant $tenant): void
    {
        app()->instance('tenant', $tenant);
        config(['app.tenant' => $tenant]);
        
        // Set tenant context for logging
        if (config('logging.default') === 'stack') {
            config(['logging.channels.stack.context' => [
                'tenant_id' => $tenant->id,
                'tenant_name' => $tenant->name,
            ]]);
        }
    }
}
```

### 5. Helper Functions

**app/helpers.php** (autoload in composer.json)
```php
<?php

use App\Models\Tenant;

if (!function_exists('tenant')) {
    function tenant(): ?Tenant
    {
        return app('tenant');
    }
}

if (!function_exists('tenantId')) {
    function tenantId(): ?string
    {
        return tenant()?->id;
    }
}
```

---

## Module Development Pattern

### Module Service Provider

**app/Modules/Bookings/Providers/BookingsServiceProvider.php**
```php
<?php

namespace App\Modules\Bookings\Providers;

use Illuminate\Support\ServiceProvider;
use Livewire\Livewire;

class BookingsServiceProvider extends ServiceProvider
{
    public function register()
    {
        $this->mergeConfigFrom(__DIR__ . '/../module.json', 'modules.bookings');
    }

    public function boot()
    {
        // Load routes
        $this->loadRoutesFrom(__DIR__ . '/../routes/web.php');
        
        // Load views
        $this->loadViewsFrom(__DIR__ . '/../views', 'bookings');
        
        // Load migrations
        $this->loadMigrationsFrom(__DIR__ . '/../Database/Migrations');
        
        // Register Livewire components
        Livewire::component('bookings.calendar', \App\Modules\Bookings\Http\Livewire\BookingCalendar::class);
        Livewire::component('bookings.create', \App\Modules\Bookings\Http\Livewire\CreateBooking::class);
        Livewire::component('bookings.list', \App\Modules\Bookings\Http\Livewire\BookingList::class);
        
        // Register policies
        $this->registerPolicies();
        
        // Register event listeners
        $this->registerEventListeners();
    }

    protected function registerPolicies()
    {
        \Illuminate\Support\Facades\Gate::policy(
            \App\Modules\Bookings\Models\Booking::class,
            \App\Modules\Bookings\Policies\BookingPolicy::class
        );
    }

    protected function registerEventListeners()
    {
        \Illuminate\Support\Facades\Event::listen(
            \App\Modules\Bookings\Events\BookingCreated::class,
            \App\Modules\Bookings\Listeners\SendBookingConfirmation::class
        );
    }
}
```

### Register Module in config/app.php

```php
'providers' => [
    // ...
    App\Modules\Bookings\Providers\BookingsServiceProvider::class,
    App\Modules\POS\Providers\POSServiceProvider::class,
    App\Modules\StaffManagement\Providers\StaffManagementServiceProvider::class,
    // ... other modules
],
```

### Module Configuration

**app/Modules/Bookings/module.json**
```json
{
  "name": "Bookings",
  "slug": "bookings",
  "description": "Booking and appointment management",
  "version": "1.0.0",
  "requires_package": ["free", "gold", "platinum", "enterprise"],
  "enabled_by_default": true,
  "permissions": [
    "bookings.view",
    "bookings.create",
    "bookings.edit",
    "bookings.delete",
    "bookings.cancel",
    "bookings.confirm",
    "bookings.manage_all"
  ],
  "menu": {
    "label": "Bookings",
    "icon": "heroicon-o-calendar",
    "order": 2,
    "route": "tenant.bookings.index",
    "badge": "pending_count"
  }
}
```

---

## Livewire Components

### Example: Booking Calendar Component

**app/Modules/Bookings/Http/Livewire/BookingCalendar.php**
```php
<?php

namespace App\Modules\Bookings\Http\Livewire;

use Livewire\Component;
use App\Modules\Bookings\Models\Booking;
use Carbon\Carbon;

class BookingCalendar extends Component
{
    public $selectedDate;
    public $bookings = [];
    public $view = 'day'; // day, week, month
    
    protected $listeners = ['bookingCreated' => 'refreshBookings'];

    public function mount()
    {
        $this->selectedDate = Carbon::today();
        $this->loadBookings();
    }

    public function loadBookings()
    {
        $query = Booking::with(['customer', 'staff', 'service'])
            ->whereDate('booking_date', $this->selectedDate);

        $this->bookings = $query->get()->map(function ($booking) {
            return [
                'id' => $booking->id,
                'title' => $booking->customer->full_name . ' - ' . $booking->service->name,
                'start' => $booking->start_time->toISOString(),
                'end' => $booking->end_time->toISOString(),
                'color' => $this->getStatusColor($booking->status),
                'staff' => $booking->staff->full_name,
            ];
        })->toArray();
    }

    public function changeDate($date)
    {
        $this->selectedDate = Carbon::parse($date);
        $this->loadBookings();
    }

    public function previousDay()
    {
        $this->selectedDate = $this->selectedDate->subDay();
        $this->loadBookings();
    }

    public function nextDay()
    {
        $this->selectedDate = $this->selectedDate->addDay();
        $this->loadBookings();
    }

    public function refreshBookings()
    {
        $this->loadBookings();
    }

    protected function getStatusColor($status)
    {
        return match($status) {
            'pending' => '#FCD34D',
            'confirmed' => '#34D399',
            'in_progress' => '#60A5FA',
            'completed' => '#10B981',
            'canceled' => '#EF4444',
            'no_show' => '#F87171',
            default => '#9CA3AF',
        };
    }

    public function render()
    {
        return view('bookings::livewire.calendar');
    }
}
```

**app/Modules/Bookings/views/livewire/calendar.blade.php**
```blade
<div class="booking-calendar">
    <div class="calendar-header flex justify-between items-center mb-6">
        <div class="flex items-center space-x-4">
            <button wire:click="previousDay" class="btn-icon">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/>
                </svg>
            </button>
            
            <h2 class="text-2xl font-semibold">
                {{ $selectedDate->format('F j, Y') }}
            </h2>
            
            <button wire:click="nextDay" class="btn-icon">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
                </svg>
            </button>
        </div>
        
        <div class="flex items-center space-x-2">
            <input 
                type="date" 
                wire:model.live="selectedDate"
                wire:change="changeDate($event.target.value)"
                class="form-input"
            >
            
            <button 
                wire:click="$emit('openCreateBooking')" 
                class="btn-primary"
            >
                New Booking
            </button>
        </div>
    </div>
    
    <div class="calendar-grid" x-data="calendar(@entangle('bookings'))">
        <!-- Calendar rendering with Alpine.js -->
        <div class="time-slots">
            <template x-for="hour in hours" :key="hour">
                <div class="time-slot">
                    <span x-text="formatHour(hour)"></span>
                    
                    <div class="slot-bookings">
                        <template x-for="booking in getBookingsForHour(hour)" :key="booking.id">
                            <div 
                                class="booking-block"
                                :style="{ backgroundColor: booking.color }"
                                @click="$dispatch('edit-booking', { id: booking.id })"
                            >
                                <div class="booking-title" x-text="booking.title"></div>
                                <div class="booking-staff" x-text="booking.staff"></div>
                            </div>
                        </template>
                    </div>
                </div>
            </template>
        </div>
    </div>
</div>

@push('scripts')
<script>
function calendar(bookings) {
    return {
        bookings: bookings,
        hours: Array.from({ length: 14 }, (_, i) => i + 8), // 8 AM to 10 PM
        
        formatHour(hour) {
            return new Date(2000, 0, 1, hour).toLocaleTimeString('en-US', { 
                hour: 'numeric', 
                hour12: true 
            });
        },
        
        getBookingsForHour(hour) {
            return this.bookings.filter(booking => {
                const start = new Date(booking.start);
                return start.getHours() === hour;
            });
        }
    }
}
</script>
@endpush
```

### Example: POS Interface Component

**app/Modules/POS/Http/Livewire/POSInterface.php**
```php
<?php

namespace App\Modules\POS\Http\Livewire;

use Livewire\Component;
use App\Modules\CustomerManagement\Models\Customer;
use App\Modules\Bookings\Models\Service;
use App\Modules\Inventory\Models\Product;
use App\Modules\POS\Models\Invoice;
use App\Modules\POS\Services\InvoiceService;

class POSInterface extends Component
{
    public $customer;
    public $customerId;
    public $items = [];
    public $subtotal = 0;
    public $taxRate = 0;
    public $taxAmount = 0;
    public $discountType = 'percentage'; // percentage, fixed
    public $discountValue = 0;
    public $discountAmount = 0;
    public $tipAmount = 0;
    public $total = 0;
    
    public $searchTerm = '';
    public $searchResults = [];
    
    protected $listeners = ['customerSelected' => 'setCustomer'];

    public function mount()
    {
        $this->taxRate = tenant()->metadata['tax_rate'] ?? 0;
    }

    public function updatedSearchTerm()
    {
        if (strlen($this->searchTerm) < 2) {
            $this->searchResults = [];
            return;
        }

        $services = Service::where('name', 'like', "%{$this->searchTerm}%")
            ->where('is_active', true)
            ->limit(5)
            ->get()
            ->map(fn($s) => [
                'type' => 'service',
                'id' => $s->id,
                'name' => $s->name,
                'price' => $s->base_price,
            ]);

        $products = Product::where('name', 'like', "%{$this->searchTerm}%")
            ->where('is_for_sale', true)
            ->where('quantity_in_stock', '>', 0)
            ->limit(5)
            ->get()
            ->map(fn($p) => [
                'type' => 'product',
                'id' => $p->id,
                'name' => $p->name,
                'price' => $p->retail_price,
                'stock' => $p->quantity_in_stock,
            ]);

        $this->searchResults = $services->merge($products)->toArray();
    }

    public function addItem($type, $id)
    {
        $item = $type === 'service' 
            ? Service::find($id) 
            : Product::find($id);

        if (!$item) return;

        $existingKey = collect($this->items)->search(fn($i) => 
            $i['type'] === $type && $i['id'] === $id
        );

        if ($existingKey !== false) {
            $this->items[$existingKey]['quantity']++;
        } else {
            $this->items[] = [
                'type' => $type,
                'id' => $id,
                'name' => $item->name,
                'quantity' => 1,
                'price' => $type === 'service' ? $item->base_price : $item->retail_price,
                'staff_id' => null,
            ];
        }

        $this->searchTerm = '';
        $this->searchResults = [];
        $this->calculateTotals();
    }

    public function removeItem($index)
    {
        unset($this->items[$index]);
        $this->items = array_values($this->items);
        $this->calculateTotals();
    }

    public function updateQuantity($index, $quantity)
    {
        if ($quantity < 1) {
            $this->removeItem($index);
            return;
        }

        $this->items[$index]['quantity'] = $quantity;
        $this->calculateTotals();
    }

    public function calculateTotals()
    {
        $this->subtotal = collect($this->items)->sum(fn($item) => 
            $item['price'] * $item['quantity']
        );

        if ($this->discountType === 'percentage') {
            $this->discountAmount = $this->subtotal * ($this->discountValue / 100);
        } else {
            $this->discountAmount = $this->discountValue;
        }

        $afterDiscount = $this->subtotal - $this->discountAmount;
        $this->taxAmount = $afterDiscount * ($this->taxRate / 100);
        $this->total = $afterDiscount + $this->taxAmount + $this->tipAmount;
    }

    public function setCustomer($customerId)
    {
        $this->customerId = $customerId;
        $this->customer = Customer::find($customerId);
    }

    public function processPayment($paymentMethod)
    {
        if (empty($this->items)) {
            $this->addError('items', 'Please add at least one item');
            return;
        }

        try {
            $invoice = app(InvoiceService::class)->createInvoice([
                'customer_id' => $this->customerId,
                'items' => $this->items,
                'subtotal' => $this->subtotal,
                'discount_amount' => $this->discountAmount,
                'tax_amount' => $this->taxAmount,
                'tip_amount' => $this->tipAmount,
                'total_amount' => $this->total,
                'payment_method' => $paymentMethod,
            ]);

            $this->dispatch('invoice-created', invoiceId: $invoice->id);
            $this->reset();
            
            session()->flash('success', 'Payment processed successfully');
        } catch (\Exception $e) {
            $this->addError('payment', $e->getMessage());
        }
    }

    public function render()
    {
        return view('pos::livewire.interface');
    }
}
```

---

## RBAC Implementation

### HasRolesAndPermissions Trait

**app/Core/RBAC/Traits/HasRolesAndPermissions.php**
```php
<?php

namespace App\Core\RBAC\Traits;

use App\Core\RBAC\Models\Role;
use App\Core\RBAC\Models\Permission;
use App\Core\RBAC\Models\StaffPermission;
use Illuminate\Support\Collection;

trait HasRolesAndPermissions
{
    public function roles()
    {
        return $this->belongsToMany(Role::class, 'staff_roles')
            ->whereTenantId(tenantId());
    }

    public function directPermissions()
    {
        return $this->hasMany(StaffPermission::class, 'staff_id');
    }

    public function assignRole($role)
    {
        if (is_string($role)) {
            $role = Role::where('name', $role)
                ->where('tenant_id', tenantId())
                ->firstOrFail();
        }

        $this->roles()->syncWithoutDetaching($role);
        $this->forgetCachedPermissions();
    }

    public function removeRole($role)
    {
        if (is_string($role)) {
            $role = Role::where('name', $role)
                ->where('tenant_id', tenantId())
                ->first();
        }

        if ($role) {
            $this->roles()->detach($role);
            $this->forgetCachedPermissions();
        }
    }

    public function grantPermission($permission)
    {
        if (is_string($permission)) {
            $permission = Permission::where('name', $permission)->firstOrFail();
        }

        StaffPermission::updateOrCreate([
            'staff_id' => $this->id,
            'permission_id' => $permission->id,
            'tenant_id' => tenantId(),
        ], [
            'type' => 'grant',
        ]);

        $this->forgetCachedPermissions();
    }

    public function revokePermission($permission)
    {
        if (is_string($permission)) {
            $permission = Permission::where('name', $permission)->firstOrFail();
        }

        StaffPermission::updateOrCreate([
            'staff_id' => $this->id,
            'permission_id' => $permission->id,
            'tenant_id' => tenantId(),
        ], [
            'type' => 'revoke',
        ]);

        $this->forgetCachedPermissions();
    }

    public function hasPermission(string $permission): bool
    {
        return $this->getAllPermissions()->contains('name', $permission);
    }

    public function hasAnyPermission(array $permissions): bool
    {
        $allPermissions = $this->getAllPermissions()->pluck('name');
        
        foreach ($permissions as $permission) {
            if ($allPermissions->contains($permission)) {
                return true;
            }
        }
        
        return false;
    }

    public function getAllPermissions(): Collection
    {
        return cache()->remember(
            "staff.{$this->id}.permissions",
            3600,
            fn() => $this->calculatePermissions()
        );
    }

    protected function calculatePermissions(): Collection
    {
        // Get permissions from roles
        $rolePermissions = $this->roles()
            ->with('permissions')
            ->get()
            ->pluck('permissions')
            ->flatten()
            ->unique('id');

        // Get direct grants
        $grants = $this->directPermissions()
            ->where('type', 'grant')
            ->with('permission')
            ->get()
            ->pluck('permission');

        // Get direct revokes
        $revokes = $this->directPermissions()
            ->where('type', 'revoke')
            ->with('permission')
            ->get()
            ->pluck('permission')
            ->pluck('id');

        // Merge role permissions with grants
        $allPermissions = $rolePermissions->merge($grants)->unique('id');

        // Remove revoked permissions
        return $allPermissions->reject(fn($p) => $revokes->contains($p->id));
    }

    protected function forgetCachedPermissions()
    {
        cache()->forget("staff.{$this->id}.permissions");
    }
}
```

### Authorization Gate Registration

**app/Providers/AuthServiceProvider.php**
```php
<?php

namespace App\Providers;

use Illuminate\Foundation\Support\Providers\AuthServiceProvider as ServiceProvider;
use Illuminate\Support\Facades\Gate;

class AuthServiceProvider extends ServiceProvider
{
    public function boot()
    {
        // Dynamic permission gates
        Gate::before(function ($user, $ability) {
            if (method_exists($user, 'hasPermission')) {
                return $user->hasPermission($ability) ?: null;
            }
        });

        // Super admin bypass
        Gate::before(function ($user) {
            if ($user->is_super_admin ?? false) {
                return true;
            }
        });
    }
}
```

---

## Theme System Implementation

### ThemeManager Service

**app/Core/Themes/ThemeManager.php**
```php
<?php

namespace App\Core\Themes;

use App\Models\Theme;
use App\Models\TenantTheme;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\View;

class ThemeManager
{
    public function getActiveTheme()
    {
        $tenantTheme = tenant()?->activeTheme;
        
        if (!$tenantTheme) {
            return $this->getDefaultTheme();
        }

        return $tenantTheme->theme;
    }

    public function loadThemeViews(string $themeSlug)
    {
        $themePath = resource_path("themes/{$themeSlug}/views");
        
        if (File::isDirectory($themePath)) {
            View::addNamespace('theme', $themePath);
        }
    }

    public function getThemeConfig(string $themeSlug): array
    {
        $configPath = resource_path("themes/{$themeSlug}/theme.json");
        
        if (!File::exists($configPath)) {
            return [];
        }

        return json_decode(File::get($configPath), true);
    }

    public function getCustomizations()
    {
        $tenantTheme = tenant()?->activeTheme;
        
        return $tenantTheme?->customizations ?? [];
    }

    public function updateCustomizations(array $customizations)
    {
        $tenantTheme = tenant()->activeTheme;
        
        if (!$tenantTheme) {
            throw new \Exception('No active theme found');
        }

        $tenantTheme->update([
            'customizations' => array_merge(
                $tenantTheme->customizations ?? [],
                $customizations
            ),
        ]);

        cache()->forget("tenant.{tenant()->id}.theme.customizations");
    }

    protected function getDefaultTheme()
    {
        return Theme::where('is_free', true)->first();
    }
}
```

### Theme Loading Middleware

**app/Core/Themes/Middleware/LoadTheme.php**
```php
<?php

namespace App\Core\Themes\Middleware;

use App\Core\Themes\ThemeManager;
use Closure;
use Illuminate\Http\Request;

class LoadTheme
{
    public function __construct(protected ThemeManager $themeManager)
    {
    }

    public function handle(Request $request, Closure $next)
    {
        if (!tenant()) {
            return $next($request);
        }

        $theme = $this->themeManager->getActiveTheme();
        
        if ($theme) {
            $this->themeManager->loadThemeViews($theme->slug);
            
            // Share theme data with all views
            view()->share('theme', $theme);
            view()->share('themeCustomizations', $this->themeManager->getCustomizations());
        }

        return $next($request);
    }
}
```

---

## Coding Standards

### 1. PSR-12 Compliance
- Follow PSR-12 coding standards
- Use PHP CS Fixer for automated formatting

### 2. Naming Conventions

**Models:** Singular, PascalCase
```php
Customer, Booking, Invoice
```

**Controllers:** PascalCase with suffix
```php
CustomerController, BookingController
```

**Livewire Components:** PascalCase
```php
BookingCalendar, CreateCustomer
```

**Database Tables:** Plural, snake_case
```sql
customers, bookings, invoice_items
```

**Routes:** Kebab-case
```php
Route::get('/staff-management', ...);
```

**Views:** Kebab-case
```
booking-calendar.blade.php
create-customer.blade.php
```

### 3. Comment Standards

```php
/**
 * Create a new booking
 *
 * @param  array  $data
 * @return Booking
 * @throws BookingException
 */
public function createBooking(array $data): Booking
{
    // Validate booking availability
    if (!$this->isSlotAvailable($data)) {
        throw new BookingException('Time slot not available');
    }

    // Create booking record
    $booking = Booking::create($data);

    // Send confirmation
    $this->sendConfirmation($booking);

    return $booking;
}
```

### 4. Type Hinting

Always use type hints and return types:
```php
public function calculateTotal(Invoice $invoice): float
{
    return $invoice->subtotal + $invoice->tax_amount;
}
```

---

## Testing Strategy

### 1. Unit Tests

**tests/Unit/Services/BookingServiceTest.php**
```php
<?php

namespace Tests\Unit\Services;

use Tests\TestCase;
use App\Modules\Bookings\Services\BookingService;
use App\Modules\Bookings\Models\Booking;
use App\Models\Tenant;

class BookingServiceTest extends TestCase
{
    protected $tenant;
    protected $bookingService;

    protected function setUp(): void
    {
        parent::setUp();
        
        $this->tenant = Tenant::factory()->create();
        $this->actingAsTenant($this->tenant);
        
        $this->bookingService = app(BookingService::class);
    }

    /** @test */
    public function it_can_check_slot_availability()
    {
        $data = [
            'booking_date' => now()->addDay(),
            'start_time' => '10:00',
            'staff_id' => 1,
        ];

        $result = $this->bookingService->isSlotAvailable($data);

        $this->assertTrue($result);
    }
}
```

### 2. Feature Tests

**tests/Feature/Modules/Bookings/CreateBookingTest.php**
```php
<?php

namespace Tests\Feature\Modules\Bookings;

use Tests\TestCase;
use App\Models\Tenant;
use App\Modules\Bookings\Models\Booking;
use App\Modules\StaffManagement\Models\Staff;
use App\Modules\Bookings\Models\Service;
use Livewire\Livewire;

class CreateBookingTest extends TestCase
{
    /** @test */
    public function staff_can_create_booking()
    {
        $tenant = Tenant::factory()->create();
        $this->actingAsTenant($tenant);
        
        $staff = Staff::factory()->create(['tenant_id' => $tenant->id]);
        $this->actingAs($staff->user);

        $service = Service::factory()->create(['tenant_id' => $tenant->id]);

        Livewire::test('bookings.create')
            ->set('customer_id', 1)
            ->set('service_id', $service->id)
            ->set('staff_id', $staff->id)
            ->set('booking_date', now()->addDay()->format('Y-m-d'))
            ->set('start_time', '10:00')
            ->call('save')
            ->assertHasNoErrors()
            ->assertDispatched('booking-created');

        $this->assertDatabaseHas('bookings', [
            'tenant_id' => $tenant->id,
            'service_id' => $service->id,
        ]);
    }
}
```

### 3. Test Helpers

**tests/TestCase.php**
```php
<?php

namespace Tests;

use App\Models\Tenant;
use Illuminate\Foundation\Testing\TestCase as BaseTestCase;

abstract class TestCase extends BaseTestCase
{
    use CreatesApplication;

    protected function actingAsTenant(Tenant $tenant)
    {
        app()->instance('tenant', $tenant);
        config(['app.tenant' => $tenant]);
        
        return $this;
    }

    protected function createTenantWithPackage($packageSlug = 'gold')
    {
        $package = Package::factory()->create(['slug' => $packageSlug]);
        
        return Tenant::factory()->create([
            'current_package_id' => $package->id,
            'subscription_status' => 'active',
            'subscription_ends_at' => now()->addMonth(),
        ]);
    }
}
```

---

## Summary

This implementation guide provides:

✅ Complete project structure
✅ Multi-tenancy setup with custom domain support
✅ Modular architecture for independent development
✅ Livewire 4 component examples
✅ Advanced RBAC system
✅ Theme system implementation
✅ Coding standards
✅ Testing strategies

**Next Steps:**
1. Initialize Laravel 12 project
2. Install and configure dependencies
3. Implement core multi-tenancy
4. Begin module development (start with essential modules)
5. Develop theme system
6. Implement comprehensive testing

This architecture is production-ready and scalable for thousands of tenants.
