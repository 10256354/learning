# SalonHub - Multi-Tenant SaaS Platform System Architecture

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Technology Stack](#technology-stack)
3. [Multi-Tenant Architecture](#multi-tenant-architecture)
4. [Database Schema Design](#database-schema-design)
5. [Module Structure](#module-structure)
6. [Additional Modules Identified](#additional-modules-identified)
7. [Role-Based Access Control (RBAC)](#role-based-access-control-rbac)
8. [Theme System Architecture](#theme-system-architecture)
9. [Scalability & Performance](#scalability--performance)
10. [Security Considerations](#security-considerations)
11. [Development Roadmap](#development-roadmap)

---

## Executive Summary

**SalonHub** is a comprehensive multi-tenant SaaS platform designed to revolutionize salon/spa management through three core components:

1. **Public Marketplace** - Customer-facing platform for discovering and booking services
2. **Tenant Management System** - Complete business management suite for salon/spa operations
3. **Theme-Based Storefronts** - Customizable websites for each tenant with custom domain support

**Key Technical Decisions:**
- **Multi-tenancy Approach**: Single database with row-level security (tenant_id scoping)
- **Framework**: Laravel 12 + Livewire 4
- **Frontend**: Tailwind CSS + Alpine.js
- **Package**: stancl/tenancy for multi-tenant management
- **Architecture**: Modular monolith with potential microservices expansion

---

## Technology Stack

### Backend
- **Framework**: Laravel 12
- **UI Components**: Livewire 4
- **Multi-Tenancy**: stancl/tenancy
- **Authentication**: Laravel Sanctum (API) + Fortify (Web)
- **Authorization**: Spatie Permission (enhanced with custom logic)
- **Queue Management**: Laravel Horizon (Redis)
- **Caching**: Redis
- **Search**: Laravel Scout + Meilisearch/Algolia

### Frontend
- **CSS Framework**: Tailwind CSS v3+
- **JavaScript**: Alpine.js
- **Build Tool**: Vite
- **Icons**: Heroicons / Blade Icons

### Database
- **Primary**: MySQL 8.0+ or PostgreSQL 14+
- **Caching**: Redis
- **Session Storage**: Redis
- **Full-Text Search**: Meilisearch

### Payments
- **Stripe**: Primary payment gateway
- **Manual Payments**: Bank transfer with screenshot upload
- **Crypto**: Binance Pay integration (optional)

### DevOps
- **Containerization**: Docker + Docker Compose
- **CI/CD**: GitHub Actions
- **Hosting**: Hostinger
- **CDN**: Cloudflare
- **File Storage**: in public file convert all images to webp before saving

### Monitoring & Analytics
- **Error Tracking**: Sentry / Flare
- **Performance**: Laravel Telescope (dev), New Relic (production)
- **Analytics**: Custom dashboard + Google Analytics

---

## Multi-Tenant Architecture

### Approach: Single Database with Row-Level Security

**Rationale:**
- Cost-effective for scaling to thousands of tenants
- Easier backup and maintenance
- Simplified deployment
- Better resource utilization

### Implementation Strategy

#### 1. Tenant Identification
```php
// URL-based tenant identification
// Pattern: salonhub.com/{tenant_slug}
// Custom Domain: newlooksalon.com (mapped to tenant)

// Middleware identifies tenant from:
// 1. Custom domain lookup
// 2. URL slug parameter
// 3. Subdomain (future support)
```

#### 2. Data Isolation
```php
// Global scope applied to all tenant-aware models
protected static function booted()
{
    static::addGlobalScope(new TenantScope);
    
    static::creating(function ($model) {
        if (!$model->tenant_id && tenant()) {
            $model->tenant_id = tenant()->id;
        }
    });
}
```

#### 3. Central vs Tenant Data

**Central Database (shared):**
- Tenants (salon/spa entities)
- Packages & Subscriptions
- Themes catalog
- System users (super admin, managers)
- Payment transactions
- Global settings
- Audit logs

**Tenant-Scoped Data:**
- Staff & employees
- Services & products
- Bookings & appointments
- Customers/Clients
- Invoices & bills
- Reports
- Tenant-specific settings

---

## Database Schema Design

### Core Central Tables

#### `tenants`
```sql
- id (ULID/UUID)
- name
- slug (unique)
- email
- phone
- type (single, enterprise)
- parent_tenant_id (for multi-branch)
- status (active, suspended, blocked)
- subscription_status (trial, active, suspended, canceled)
- subscription_grace_days
- current_package_id
- subscription_starts_at
- subscription_ends_at
- trial_ends_at
- domain (custom domain)
- logo
- metadata (JSON)
- created_at
- updated_at
- deleted_at
```

#### `packages`
```sql
- id
- name (Free, Gold, Platinum, Enterprise)
- slug
- description
- price_monthly
- price_quarterly
- price_semi_annual
- price_annual
- price_lifetime
- features (JSON array of module names)
- max_staff
- max_branches
- max_services
- max_products
- max_storage_mb
- is_active
- display_order
- created_at
- updated_at
```

#### `tenant_subscriptions`
```sql
- id
- tenant_id
- package_id
- status (active, canceled, expired, suspended)
- billing_cycle (monthly, quarterly, semi_annual, annual, lifetime)
- amount
- currency
- starts_at
- ends_at
- auto_renew
- canceled_at
- created_at
- updated_at
```

#### `themes`
```sql
- id
- name
- slug
- description
- preview_image
- screenshots (JSON)
- version
- price
- is_free
- is_active
- category (modern, classic, minimalist, etc.)
- features (JSON)
- demo_url
- created_by
- created_at
- updated_at
```

#### `tenant_themes`
```sql
- id
- tenant_id
- theme_id
- is_active (current theme)
- purchased_at
- purchase_price
- customizations (JSON - colors, fonts, etc.)
- created_at
- updated_at
```

#### `payment_transactions`
```sql
- id
- tenant_id
- type (subscription, theme, addon)
- amount
- currency
- payment_method (stripe, manual, binance)
- payment_status (pending, completed, failed, refunded)
- stripe_payment_id
- manual_proof_screenshot
- metadata (JSON)
- processed_at
- created_at
- updated_at
```

### Tenant-Scoped Tables

#### `staff`
```sql
- id
- tenant_id
- user_id (links to central users table)
- type (employee, student, contractor)
- first_name
- last_name
- email
- phone
- avatar
- seat_number
- employment_type (full_time, part_time, commission)
- salary_type (fixed, hourly, commission)
- base_salary
- commission_rate
- joining_date
- status (active, inactive, terminated)
- created_at
- updated_at
```

#### `staff_attendance`
```sql
- id
- tenant_id
- staff_id
- date
- check_in_time
- check_out_time
- status (present, absent, leave, half_day)
- notes
- created_at
- updated_at
```

#### `services`
```sql
- id
- tenant_id
- category_id
- name
- description
- duration_minutes
- base_price
- tax_rate
- image
- is_active
- requires_booking
- max_bookings_per_day
- buffer_time_minutes
- metadata (JSON)
- created_at
- updated_at
```

#### `service_staff` (pivot)
```sql
- id
- tenant_id
- service_id
- staff_id
- custom_price (staff-specific pricing)
- custom_duration
- created_at
```

#### `products`
```sql
- id
- tenant_id
- category_id
- sku
- barcode
- name
- description
- type (retail, consumable, internal)
- is_for_sale (boolean)
- cost_price
- retail_price
- tax_rate
- quantity_in_stock
- reorder_level
- reorder_quantity
- unit (piece, ml, gram, etc.)
- expiry_date
- supplier_id
- images (JSON)
- is_active
- created_at
- updated_at
```

#### `expenses`
```sql
- id
- tenant_id
- category_id
- product_id (if product-related)
- amount
- description
- date
- payment_method
- receipt_image
- created_by
- approved_by
- status (pending, approved, rejected)
- created_at
- updated_at
```

#### `sales`
```sql
- id
- tenant_id
- product_id
- quantity
- unit_price
- total_amount
- profit_margin
- invoice_id
- created_at
```

#### `customers`
```sql
- id
- tenant_id
- user_id (optional - links to central users if registered)
- first_name
- last_name
- email
- phone
- date_of_birth
- gender
- address
- profile_photo
- preferences (JSON - allergies, preferences, etc.)
- loyalty_points
- total_spent
- total_visits
- last_visit_date
- referral_code
- referred_by
- status (active, inactive, blocked)
- notes
- created_at
- updated_at
```

#### `bookings`
```sql
- id
- tenant_id
- customer_id
- staff_id
- service_id
- booking_type (online, walk_in, phone)
- booking_date
- start_time
- end_time
- duration_minutes
- status (pending, confirmed, in_progress, completed, canceled, no_show)
- special_requests
- reminder_sent_at
- deposit_amount
- deposit_paid
- created_by (user_id for manual bookings)
- canceled_by
- canceled_at
- cancellation_reason
- created_at
- updated_at
```

#### `invoices`
```sql
- id
- tenant_id
- invoice_number
- customer_id
- booking_id (optional)
- invoice_date
- due_date
- subtotal
- tax_amount
- discount_amount
- tip_amount
- total_amount
- amount_paid
- payment_status (unpaid, partial, paid, refunded)
- payment_method
- notes
- created_by
- created_at
- updated_at
```

#### `invoice_items`
```sql
- id
- invoice_id
- tenant_id
- item_type (service, product)
- item_id (service_id or product_id)
- staff_id (who performed service)
- description
- quantity
- unit_price
- discount
- tax_rate
- total_amount
- created_at
```

#### `offers`
```sql
- id
- tenant_id
- name
- description
- type (percentage, fixed, bundle)
- discount_value
- min_purchase_amount
- applicable_to (services, products, both)
- applicable_items (JSON array of IDs)
- start_date
- end_date
- usage_limit
- usage_count
- is_active
- created_at
- updated_at
```

#### `student_enrollments`
```sql
- id
- tenant_id
- student_id (staff_id with type='student')
- course_name
- duration_months
- total_fee
- fee_paid
- fee_pending
- enrollment_date
- completion_date
- status (active, completed, dropped)
- notes
- created_at
- updated_at
```

#### `student_payments`
```sql
- id
- tenant_id
- enrollment_id
- amount
- payment_date
- payment_method
- receipt_number
- notes
- created_at
```

### RBAC Tables

#### `roles`
```sql
- id
- tenant_id (NULL for system roles, valued for tenant roles)
- name
- display_name
- description
- is_system_role (boolean)
- created_at
- updated_at
```

#### `permissions`
```sql
- id
- module_name
- name (e.g., 'view_reports', 'edit_bookings')
- display_name
- description
- created_at
- updated_at
```

#### `role_permissions` (pivot)
```sql
- role_id
- permission_id
```

#### `staff_roles` (pivot)
```sql
- staff_id
- role_id
- tenant_id
```

#### `staff_permissions` (direct permissions)
```sql
- id
- staff_id
- permission_id
- tenant_id
- type (grant, revoke) -- grant adds, revoke removes from role
- created_at
```

### Additional Tables

#### `notifications`
```sql
- id
- tenant_id
- type (email, sms, push)
- notifiable_type
- notifiable_id
- data (JSON)
- read_at
- created_at
```

#### `gift_cards`
```sql
- id
- tenant_id
- code (unique)
- amount
- balance
- purchased_by (customer_id)
- purchased_for (recipient name/email)
- status (active, redeemed, expired)
- expires_at
- created_at
- updated_at
```

#### `loyalty_programs`
```sql
- id
- tenant_id
- name
- points_per_currency_unit
- redemption_rate (points to currency)
- is_active
- rules (JSON)
- created_at
- updated_at
```

#### `customer_loyalty_points`
```sql
- id
- tenant_id
- customer_id
- points
- transaction_type (earned, redeemed, expired, adjusted)
- transaction_id (invoice_id, booking_id, etc.)
- description
- created_at
```

#### `memberships`
```sql
- id
- tenant_id
- name
- description
- duration_months
- price
- benefits (JSON)
- is_active
- created_at
- updated_at
```

#### `customer_memberships`
```sql
- id
- tenant_id
- customer_id
- membership_id
- start_date
- end_date
- auto_renew
- status (active, expired, canceled)
- created_at
- updated_at
```

#### `reviews`
```sql
- id
- tenant_id
- customer_id
- booking_id
- staff_id
- rating (1-5)
- comment
- response (tenant response)
- responded_at
- status (pending, approved, rejected)
- created_at
- updated_at
```

#### `waitlist`
```sql
- id
- tenant_id
- customer_id
- service_id
- preferred_date
- preferred_time_start
- preferred_time_end
- status (waiting, notified, booked, canceled)
- notified_at
- expires_at
- created_at
- updated_at
```

#### `marketing_campaigns`
```sql
- id
- tenant_id (NULL for system-wide campaigns)
- name
- type (email, sms, push)
- subject
- content
- target_audience (JSON filters)
- scheduled_at
- sent_at
- status (draft, scheduled, sending, sent, failed)
- recipients_count
- opened_count
- clicked_count
- created_at
- updated_at
```

#### `referral_programs`
```sql
- id
- tenant_id
- name
- referrer_reward (JSON - discount, credits, etc.)
- referee_reward (JSON)
- is_active
- created_at
- updated_at
```

#### `referrals`
```sql
- id
- tenant_id
- referrer_id (customer_id)
- referee_id (customer_id)
- program_id
- status (pending, completed, rewarded)
- completed_at
- created_at
```

#### `commission_rules`
```sql
- id
- tenant_id
- staff_id (NULL for default)
- service_id (NULL for all services)
- product_id (NULL for all products)
- commission_type (percentage, fixed)
- commission_value
- is_active
- created_at
- updated_at
```

#### `staff_commissions`
```sql
- id
- tenant_id
- staff_id
- invoice_id
- invoice_item_id
- commission_amount
- paid_status (pending, paid)
- paid_at
- created_at
```

---

## Module Structure

### Modular Architecture

Each module is self-contained with:
- Controllers
- Models
- Livewire Components
- Views
- Migrations
- Routes
- Policies
- Tests

```
app/
├── Modules/
│   ├── POS/
│   │   ├── Http/
│   │   │   ├── Controllers/
│   │   │   └── Livewire/
│   │   ├── Models/
│   │   ├── Policies/
│   │   ├── routes/
│   │   ├── views/
│   │   ├── Providers/
│   │   │   └── POSServiceProvider.php
│   │   └── module.json
│   │
│   ├── StaffManagement/
│   ├── Bookings/
│   ├── Inventory/
│   ├── Expenses/
│   ├── Sales/
│   ├── CustomerManagement/
│   ├── Reporting/
│   ├── TrainingManagement/
│   ├── Marketing/
│   ├── Loyalty/
│   ├── GiftCards/
│   ├── Memberships/
│   └── ...
│
├── Core/
│   ├── Multitenancy/
│   ├── RBAC/
│   ├── Payments/
│   ├── Themes/
│   └── Settings/
│
└── Platform/
    ├── Marketplace/
    ├── SuperAdmin/
    └── PackageManagement/
```

### Module Registration

**module.json** example:
```json
{
  "name": "POS",
  "slug": "pos",
  "description": "Point of Sale module",
  "version": "1.0.0",
  "requires_package": ["gold", "platinum", "enterprise"],
  "enabled_by_default": true,
  "permissions": [
    "pos.view",
    "pos.create_invoice",
    "pos.process_payment",
    "pos.refund"
  ],
  "menu": {
    "label": "POS",
    "icon": "heroicon-o-shopping-cart",
    "order": 1,
    "route": "tenant.pos.index"
  }
}
```

---

## Additional Modules Identified

Based on research, the following modules enhance the platform:

### 1. **Gift Card & Voucher Management**
- Gift card creation and sales
- Balance tracking
- Redemption system
- Expiry management
- Gift card analytics

### 2. **Loyalty & Rewards Program**
- Points accumulation
- Tiered rewards
- Redemption rules
- Points expiry
- Member-only offers

### 3. **Membership & Packages**
- Recurring memberships
- Service bundles
- Member pricing
- Auto-renewal
- Member benefits tracking

### 4. **Communication Hub**
- SMS notifications
- Email campaigns
- Push notifications
- Automated reminders
- Two-way messaging

### 5. **Review & Feedback Management**
- Customer reviews
- Staff ratings
- Response management
- Review analytics
- Integration with Google/Facebook reviews

### 6. **Waitlist Management**
- Service-based waitlists
- Priority queuing
- Automated notifications
- Real-time updates

### 7. **Commission Management**
- Flexible commission rules
- Staff-specific rates
- Service/product-based commissions
- Automated calculations
- Commission reports

### 8. **Advanced Reporting & Analytics**
- Revenue analytics
- Staff performance
- Service popularity
- Product inventory turnover
- Customer retention metrics
- Predictive analytics

### 9. **Marketing Automation**
- Birthday/anniversary campaigns
- Win-back campaigns
- Promotional campaigns
- A/B testing
- Audience segmentation

### 10. **Multi-Channel Booking**
- Google Reserve integration
- Facebook/Instagram booking
- Widget for external websites
- API for third-party integrations

### 11. **Referral Program**
- Referral tracking
- Reward automation
- Referral analytics

### 12. **Deposit Management**
- Booking deposits
- Deposit policies
- No-show protection
- Refund handling

### 13. **Tips Management**
- Digital tipping
- Tip distribution
- Staff tip reports

### 14. **Customer Portal**
- Booking history
- Membership dashboard
- Loyalty points
- Saved payment methods
- Preference management

### 15. **Staff Self-Service Portal**
- Schedule viewing
- Commission tracking
- Attendance marking
- Performance dashboard

### 16. **Inventory Forecasting**
- AI-powered reorder suggestions
- Usage pattern analysis
- Seasonal adjustments

### 17. **Integration Hub**
- Accounting software (QuickBooks, Xero)
- Email marketing (Mailchimp, SendGrid)
- SMS providers (Twilio, Vonage)
- Payment gateways
- Calendar sync (Google, Outlook, iCal)

### 18. **Audit & Compliance**
- Activity logs
- Data export
- GDPR compliance tools
- Financial audit trails

### 19. **Mobile App Module**
- Native mobile apps (future)
- Progressive Web App (PWA)
- Mobile staff app

### 20. **AI-Powered Features**
- Smart scheduling (avoid conflicts, optimize staff)
- Price optimization
- Demand forecasting
- Customer behavior prediction
- Chatbot for customer service

---

## Role-Based Access Control (RBAC)

### System Architecture

#### 1. **Three-Level Permission System**

**Level 1: System Roles** (SaaS Platform)
- Super Admin
- Platform Manager
- Support Staff
- Developer
- Financial Manager

**Level 2: Tenant Roles** (Per Salon/Spa)
- Owner
- Manager
- Receptionist
- Stylist/Technician
- Student
- Custom Roles (user-defined)

**Level 3: Individual Permissions**
- Grant additional permissions to specific staff
- Revoke specific permissions from role-assigned staff

#### 2. **Permission Structure**

Permissions follow a modular pattern:
```
{module}.{action}

Examples:
- pos.view
- pos.create_invoice
- pos.process_refund
- bookings.view
- bookings.create
- bookings.cancel
- staff.view
- staff.edit_salary
- reports.financial
- settings.edit
```

#### 3. **Implementation Logic**

```php
// Check if staff has permission
function hasPermission($permission) {
    // Check direct grants
    if ($this->directPermissions()->where('name', $permission)
        ->where('type', 'grant')->exists()) {
        return true;
    }
    
    // Check direct revokes
    if ($this->directPermissions()->where('name', $permission)
        ->where('type', 'revoke')->exists()) {
        return false;
    }
    
    // Check role permissions
    return $this->roles()
        ->whereHas('permissions', fn($q) => $q->where('name', $permission))
        ->exists();
}
```

#### 4. **Module-Level Access Control**

Each package determines which modules are available:
```php
// Free Package
['bookings', 'customers', 'basic_reporting']

// Gold Package
['bookings', 'customers', 'pos', 'inventory', 'marketing', 'reporting', 'loyalty']

// Platinum Package
[all modules]

// Enterprise Package
[all modules + advanced features + API access]
```

Super admin can override module availability per tenant.

---

## Theme System Architecture

### Overview

Themes provide complete, customizable storefronts for tenants accessible via:
- Platform URL: `salonhub.com/{tenant_slug}`
- Custom Domain: `newlooksalon.com` (mapped to tenant)

### Theme Structure

```
resources/
└── themes/
    ├── alexandria/
    │   ├── views/
    │   │   ├── layouts/
    │   │   │   ├── app.blade.php
    │   │   │   └── partials/
    │   │   ├── home.blade.php
    │   │   ├── services.blade.php
    │   │   ├── booking.blade.php
    │   │   ├── shop.blade.php
    │   │   ├── about.blade.php
    │   │   └── contact.blade.php
    │   ├── assets/
    │   │   ├── css/
    │   │   ├── js/
    │   │   └── images/
    │   ├── livewire/
    │   │   ├── BookingWidget.php
    │   │   ├── ServiceList.php
    │   │   └── Cart.php
    │   └── theme.json
    │
    ├── modern-spa/
    └── classic-salon/
```

### theme.json Configuration

```json
{
  "name": "Alexandria",
  "slug": "alexandria",
  "version": "1.0.0",
  "author": "SalonHub Team",
  "description": "Premium salon theme with modern design",
  "preview_image": "/themes/alexandria/preview.jpg",
  "screenshots": [
    "/themes/alexandria/screenshot1.jpg"
  ],
  "price": 35.00,
  "is_free": false,
  "category": "modern",
  "features": [
    "Online Booking",
    "Service Catalog",
    "Product Shop",
    "Gallery",
    "Team Page",
    "Contact Form",
    "SEO Optimized",
    "Mobile Responsive"
  ],
  "customizations": {
    "colors": {
      "primary": "#hexcode",
      "secondary": "#hexcode",
      "accent": "#hexcode"
    },
    "fonts": {
      "heading": "font-family",
      "body": "font-family"
    },
    "logo": true,
    "header_image": true,
    "social_links": true
  },
  "pages": [
    {"slug": "home", "name": "Home", "required": true},
    {"slug": "services", "name": "Services", "required": true},
    {"slug": "booking", "name": "Book Now", "required": true},
    {"slug": "shop", "name": "Shop", "required": false},
    {"slug": "gallery", "name": "Gallery", "required": false},
    {"slug": "team", "name": "Our Team", "required": false},
    {"slug": "about", "name": "About Us", "required": false},
    {"slug": "contact", "name": "Contact", "required": true}
  ]
}
```

### Custom Domain Mapping

#### DNS Configuration
1. Tenant adds custom domain in settings
2. System generates DNS instructions:
   - A Record: points to server IP
   - OR CNAME: points to salonhub.com
3. System verifies DNS propagation
4. Auto-generates SSL certificate (Let's Encrypt via Laravel Forge/Certbot)

#### Request Handling
```php
// Middleware: TenantResolver

public function handle($request, Closure $next)
{
    $host = $request->getHost();
    
    // Check for custom domain
    $tenant = Tenant::where('domain', $host)->first();
    
    // Check for slug in URL
    if (!$tenant) {
        $slug = $request->segment(1);
        $tenant = Tenant::where('slug', $slug)->first();
    }
    
    if ($tenant) {
        app()->instance('tenant', $tenant);
        config(['app.tenant' => $tenant]);
    }
    
    return $next($request);
}
```

### Theme Customization

Tenants can customize:
- Colors (primary, secondary, accent)
- Fonts (heading, body)
- Logo upload
- Header/banner images
- Social media links
- Page content (via WYSIWYG editor)
- Contact information

Customizations stored in `tenant_themes.customizations` JSON field.

---

## Scalability & Performance

### Database Optimization

1. **Indexing Strategy**
   ```sql
   -- Composite indexes for common queries
   INDEX idx_tenant_date (tenant_id, created_at)
   INDEX idx_tenant_status (tenant_id, status)
   INDEX idx_booking_date (tenant_id, booking_date, status)
   ```

2. **Partitioning**
   - Partition large tables (invoices, bookings) by date
   - Archive old data to separate tables/database

3. **Read Replicas**
   - Master for writes
   - Replicas for reports and analytics

### Caching Strategy

1. **Application Cache (Redis)**
   ```php
   // Cache tenant settings
   Cache::remember("tenant.{$tenantId}.settings", 3600, fn() => ...);
   
   // Cache package features
   Cache::remember("package.{$packageId}.features", 86400, fn() => ...);
   
   // Cache theme data
   Cache::remember("theme.{$themeId}", 86400, fn() => ...);
   ```

2. **Query Result Cache**
   - Cache expensive reports
   - Cache service/product catalogs

3. **HTTP Cache**
   - CloudFlare CDN
   - Browser caching for static assets
   - Varnish for page caching (theme pages)

### Queue Management

1. **Job Types**
   - Email notifications (queue: notifications)
   - SMS sending (queue: notifications)
   - Report generation (queue: reports)
   - Data export (queue: exports)
   - Invoice processing (queue: invoices)

2. **Queue Workers**
   ```bash
   # High priority
   php artisan queue:work --queue=invoices,bookings --tries=3
   
   # Normal priority
   php artisan queue:work --queue=notifications --tries=3
   
   # Low priority
   php artisan queue:work --queue=reports,exports --tries=1
   ```

3. **Laravel Horizon**
   - Monitor queue performance
   - Auto-scaling workers
   - Failed job management

### Load Balancing

1. **Application Load Balancer**
   - Distribute traffic across multiple app servers
   - Health checks
   - SSL termination

2. **Database Load Balancing**
   - Read/write splitting
   - Connection pooling

### CDN Strategy

- **Static Assets**: Serve from CDN (CSS, JS, images)
- **Tenant Logos/Images**: S3 + CloudFront
- **Theme Assets**: Cached at edge locations

### Monitoring & Alerts

1. **Performance Metrics**
   - Response time
   - Database query time
   - Queue wait time
   - Cache hit ratio

2. **Business Metrics**
   - Active tenants
   - Bookings per minute
   - Payment success rate
   - API usage

3. **Alerts**
   - High error rate
   - Slow queries
   - Queue backlog
   - Disk space
   - Failed payments

---

## Security Considerations

### 1. **Multi-Tenant Data Isolation**

- **Global Scopes**: Prevent cross-tenant data access
- **Middleware Verification**: Double-check tenant context
- **Query Validation**: Audit all queries for tenant_id
- **Testing**: Automated tests for data leakage

### 2. **Authentication & Authorization**

- **Password Policy**: Min 8 chars, complexity requirements
- **2FA**: Optional for staff, required for admins
- **Session Management**: Redis-backed, secure cookies
- **API Authentication**: Sanctum tokens with rate limiting

### 3. **Payment Security**

- **PCI Compliance**: Never store card details (use Stripe)
- **Webhook Verification**: Verify Stripe signatures
- **Manual Payment Verification**: Admin approval required

### 4. **Data Protection**

- **Encryption at Rest**: Database encryption
- **Encryption in Transit**: HTTPS only (forced redirect)
- **Sensitive Data**: Encrypt in database (SSN, payment info)
- **GDPR Compliance**: 
  - Data export
  - Right to erasure
  - Consent management

### 5. **Input Validation**

- **Form Requests**: Validate all inputs
- **SQL Injection**: Use Eloquent ORM, parameterized queries
- **XSS Protection**: Escape all outputs
- **CSRF Protection**: Laravel's CSRF middleware

### 6. **File Upload Security**

- **Validation**: Type, size, extension checking
- **Storage**: S3, not publicly accessible directory
- **Virus Scanning**: ClamAV integration
- **Signed URLs**: Temporary access to files

### 7. **Rate Limiting**

- **API**: 60 requests/minute per user
- **Login**: 5 attempts/15 minutes
- **Booking**: 10 requests/minute
- **Payment**: 3 attempts/minute

### 8. **Audit Logging**

- **User Actions**: Track all critical actions
- **Admin Actions**: Track all super admin activities
- **Payment Transactions**: Full audit trail
- **Data Access**: Log sensitive data access

---

## Development Roadmap

### Phase 1: Foundation (Months 1-2)

**Week 1-2: Project Setup**
- Laravel 12 installation
- Multi-tenancy package integration
- Database design finalization
- Development environment setup
- CI/CD pipeline

**Week 3-4: Core Multi-Tenancy**
- Tenant model & migrations
- Tenant identification middleware
- Global scopes implementation
- Central vs tenant database separation
- Basic tenant CRUD

**Week 5-6: Authentication & RBAC**
- User authentication (Fortify)
- Role & permission system
- Super admin panel foundation
- Basic authorization policies

**Week 7-8: Package & Subscription Management**
- Package CRUD
- Subscription logic
- Payment gateway integration (Stripe)
- Grace period handling
- Subscription lifecycle

### Phase 2: Core Modules (Months 3-5)

**Week 9-12: Essential Modules**
- Customer Management
- Staff Management
- Service Management
- Product/Inventory Management
- Basic Booking System

**Week 13-16: POS & Financial**
- POS interface (Livewire)
- Invoice generation
- Payment processing
- Receipt printing
- Basic expense tracking

**Week 17-20: Advanced Booking**
- Online booking widget
- Calendar management
- Staff assignment
- Booking confirmations
- Reminders (email/SMS)

### Phase 3: Advanced Features (Months 6-8)

**Week 21-24: Marketing & Loyalty**
- Loyalty program
- Gift cards
- Memberships
- Marketing campaigns
- Email/SMS automation

**Week 25-28: Reporting & Analytics**
- Financial reports
- Staff performance
- Sales analytics
- Inventory reports
- Custom report builder

**Week 29-32: Student Management & Training**
- Student enrollment
- Payment tracking
- Course management
- Certification

### Phase 4: Theme System (Months 9-10)

**Week 33-36: Theme Infrastructure**
- Theme engine development
- Theme customization system
- Custom domain mapping
- SSL automation
- Theme marketplace

**Week 37-40: Theme Development**
- 3 initial themes (Modern, Classic, Minimalist)
- Mobile responsiveness
- SEO optimization
- Performance optimization

### Phase 5: Public Marketplace (Months 11-12)

**Week 41-44: Marketplace Features**
- Search & filters
- Tenant listings
- Service discovery
- Booking flow
- Reviews & ratings

**Week 45-48: Integration & Polish**
- Third-party integrations (Google, Facebook)
- Mobile app (PWA)
- API development
- Documentation

### Phase 6: Testing & Launch (Month 13-14)

**Week 49-52: Testing**
- Unit tests
- Integration tests
- Load testing
- Security audit
- Penetration testing

**Week 53-56: Beta & Launch**
- Beta program with select salons
- Feedback incorporation
- Marketing materials
- Soft launch
- Official launch

### Post-Launch: Continuous Improvement

- Monthly feature releases
- Performance optimizations
- New themes
- Additional integrations
- AI/ML features
- Mobile native apps

---

## Additional Considerations

### 1. **Internationalization (i18n)**
- Multi-language support
- Currency conversion
- Timezone handling
- Date/time formats

### 2. **Accessibility**
- WCAG 2.1 AA compliance
- Keyboard navigation
- Screen reader support
- High contrast mode

### 3. **Backup & Disaster Recovery**
- Daily automated backups
- Point-in-time recovery
- Geographic redundancy
- Disaster recovery plan

### 4. **API & Webhooks**
- RESTful API for integrations
- Webhooks for events
- API documentation (OpenAPI/Swagger)
- Rate limiting & throttling

### 5. **Customer Support System**
- Helpdesk integration (Zendesk/Intercom)
- In-app chat
- Knowledge base
- Video tutorials

---

## Conclusion

This architecture provides a **robust, scalable, and modular foundation** for SalonHub. The single-database multi-tenancy approach balances cost-effectiveness with performance while maintaining strict data isolation.

**Key Strengths:**
✅ Modular design for independent development
✅ Flexible RBAC supporting custom permissions
✅ Comprehensive feature set covering all salon operations
✅ Theme system with custom domain support
✅ Built-in scalability with caching, queues, and optimization
✅ Future-proof architecture for AI/ML integration

**Next Steps:**
1. Review and approve this architecture
2. Set up development environment
3. Begin Phase 1 implementation
4. Establish coding standards and conventions
5. Create project management board (Jira/Linear)

---

**Document Version**: 1.0
**Last Updated**: February 10, 2026
**Author**: Fusion AI Assistant
**Status**: Ready for Review
