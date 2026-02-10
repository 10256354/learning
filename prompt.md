# SalonHub SaaS Platform - Development Prompts

## Overview
This document contains sequential prompts for building a complete multi-tenant SaaS platform for service-based businesses (salons, spas, clinics, etc.). Each prompt is designed to be self-contained and actionable.

---

## Phase 1: Foundation & Architecture

### Task 1.1: Project Setup & Core Configuration
**Prompt:**
Set up a new Laravel 12 project with Livewire 4 integration. Configure the following:
- Install and configure Tailwind CSS for styling
- Install and configure Alpine.js for interactivity
- Set up Vite for asset bundling
- Configure the database connection in .env
- Set up proper folder structure for a modular architecture
- Create a `modules` directory in the root for organizing feature modules
- Configure composer.json to autoload modules properly

**Deliverables:**
- Fully configured Laravel 12 project
- Tailwind CSS working with Livewire
- Alpine.js integrated
- Module autoloading setup

---

### Task 1.2: Multi-Tenant Architecture Setup
**Prompt:**
Implement a single-database multi-tenant architecture supporting both Personal (single branch) and Enterprise (multi-branch) accounts:
- Architecture Design:
  - Personal Account: One user owns one tenant (single branch)
  - Enterprise Account: One user owns a tenant_group containing multiple tenants (branches)
  - All data is tenant-scoped, never shared between tenants
  - Enterprise owners can switch between and view all their branches
- Create core tenant structure:
  - Tenants table with account_type field (personal/enterprise)
  - Tenant_groups table for grouping multiple branches under one enterprise
  - Tenant_group_members pivot table linking branches to enterprise
- Implement middleware `ResolveTenantFromDomain` that identifies tenant from custom domain
- Implement middleware `ResolveTenantFromPath` that identifies tenant from URL path (/tenant-slug)
- Create a TenantContext service that:
  - Holds current tenant information
  - Identifies if user is enterprise owner
  - Provides methods to check tenant access permissions
  - Stores active branch context for enterprise users
- Add tenant_id and tenant_group_id (if applicable) to session after resolution
- Ensure all queries are automatically scoped to current tenant
- Create helper methods: `isEnterpriseAccount()`, `canAccessBranch($tenant_id)`, `getAccessibleBranches()`

**Deliverables:**
- Complete multi-tenant infrastructure
- Tenant resolution working from both domain and path
- Global tenant scoping mechanism

---

### Task 1.3: Database Schema - Core Tables
**Prompt:**
Create migrations for the core shared tables used across the entire platform:
- `users` table: id, name, email, password, type (customer/staff/admin/super_admin/enterprise_owner), tenant_id, created_at, updated_at
- `tenants` table: id, tenant_group_id (nullable), name, slug, business_name, business_type, account_type (personal/enterprise), email, phone, address, city, state, country, logo, status (active/blocked/suspended), created_at, updated_at
- `tenant_groups` table: id, name, owner_user_id, total_branches, created_at, updated_at
- `tenant_group_members` table: id, tenant_group_id, tenant_id, is_primary, created_at
- Add proper indexes on tenant_id, slug, account_type, tenant_group_id, and foreign keys
- Implement soft deletes where appropriate
- Note: account_type 'personal' = single branch, 'enterprise' = multi-branch business
- Tenants with account_type='enterprise' must have a tenant_group_id

**Deliverables:**
- All core migrations created
- Proper indexing implemented
- Relationships defined in Eloquent models

---

### Task 1.4: Authentication System
**Prompt:**
Implement a multi-role authentication system with the following:
- Use Laravel Breeze or Jetstream as base with Livewire
- Customize authentication to support multiple user types (customer, staff, tenant_admin, enterprise_owner, super_admin)
- Create separate login flows for:
  - Super Admin (saas admin panel)
  - Enterprise Owner (enterprise dashboard with multi-branch overview)
  - Tenant Admin/Staff (single tenant dashboard)
  - Customers (marketplace + tenant sites)
- Implement middleware to protect routes based on user type
- Add tenant context to authenticated sessions
- Create dashboard redirect logic based on user type and account type:
  - Personal account owners → Single tenant dashboard
  - Enterprise account owners → Enterprise multi-branch dashboard
  - Staff → Their assigned tenant dashboard
  - Customers → Customer account or marketplace
- Store accessible branches in session for enterprise users

**Deliverables:**
- Multi-role authentication system
- Separate login pages for different user types
- Protected routes with proper middleware

---

### Task 1.5: Module System Architecture
**Prompt:**
Create a modular architecture system where features can be enabled/disabled per tenant:
- Create `modules` table: id, name, slug, description, icon, is_active, created_at, updated_at
- Create `package_modules` table: id, package_id, module_id, created_at
- Create `tenant_modules` table: id, tenant_id, module_id, is_enabled, created_at, updated_at
- Implement a ModuleManager service to check if a module is enabled for current tenant
- Create middleware `CheckModuleEnabled` that blocks access to disabled modules
- Seed initial modules (POS, Staff Management, Inventory, Booking, etc.)
- Create super admin interface to manage module availability

**Deliverables:**
- Complete module system
- Module enable/disable functionality
- Module checking middleware

---

### Task 1.6: Tenant Registration Flow (Personal vs Business)
**Prompt:**
Create a comprehensive tenant registration system that supports both Personal (single branch) and Business (multi-branch/enterprise) account types:
- Create registration flow with account type selection:
  - Personal Account: Single branch salon/business
  - Business Account: Multi-branch enterprise with centralized management
- Design registration form with steps:
  - Step 1: Account Type Selection (Personal or Business)
  - Step 2: Business Information (name, business type, contact info)
  - Step 3: Location/Branch Details
  - Step 4: Owner Information (name, email, password)
  - Step 5: Package Selection (optional, default to Free tier)
  - Step 6: Confirmation
- For Personal accounts:
  - Create single tenant record
  - Set type as 'single'
  - Direct login to tenant dashboard after registration
- For Business accounts:
  - Create tenant_group record with owner_user_id
  - Create first branch/tenant and link to tenant_group
  - Set type as 'enterprise'
  - Redirect to enterprise dashboard after registration
- Implement email verification
- Create welcome email with getting started guide
- Add option to add more branches during registration (for Business accounts)
- Generate unique tenant slugs automatically from business name
- Validate slug uniqueness across platform

**Deliverables:**
- Complete registration flow with account type selection
- Separate flows for Personal and Business accounts
- Tenant and tenant_group creation logic
- Email verification system
- Welcome emails

---

## Phase 2: Role & Permission System (Advanced RBAC)

### Task 2.1: Advanced RBAC Database Schema
**Prompt:**
Design and implement an advanced role-based access control system with individual permission overrides:
- Create `roles` table: id, tenant_id, name, slug, description, is_system, created_at, updated_at
- Create `permissions` table: id, module_id, name, slug, description, created_at, updated_at
- Create `role_permissions` table: id, role_id, permission_id, created_at
- Create `user_roles` table: id, user_id, role_id, tenant_id, created_at
- Create `user_permission_overrides` table: id, user_id, permission_id, type (add/remove), tenant_id, created_at
- Add indexes on all foreign keys and lookup columns
- Ensure all tables are tenant-scoped except permissions (which are global)

**Deliverables:**
- Complete RBAC database schema
- All migrations created and tested

---

### Task 2.2: Permission Resolution Logic
**Prompt:**
Implement the permission resolution algorithm that calculates effective permissions:
- Create a PermissionResolver service with method `getUserPermissions($user, $tenant)`
- Algorithm logic:
  1. Get all permissions from user's role(s)
  2. Get user's added permissions from user_permission_overrides (type='add')
  3. Get user's removed permissions from user_permission_overrides (type='remove')
  4. Calculate: Final = (Role Permissions + Added Permissions) - Removed Permissions
- Implement caching for permission resolution (cache per user per tenant)
- Create a `can($permission)` helper function
- Create Livewire components for:
  - Role management (CRUD)
  - Permission assignment to roles
  - User permission override management

**Deliverables:**
- Working permission resolution system
- Permission checking helper
- Admin UI for role and permission management

---

### Task 2.3: Permission Middleware & Gates
**Prompt:**
Implement middleware and gates for permission checking:
- Create `CheckPermission` middleware that accepts permission slug
- Integrate with Laravel Gates to use `can()` in blade templates
- Create Livewire directive `@can` for conditional rendering
- Add permission checks to all sensitive routes
- Create a PermissionSeeder that seeds all system permissions organized by module
- Ensure permission checks are tenant-aware

**Deliverables:**
- Permission middleware working
- Gates integrated
- All system permissions seeded

---

## Phase 3: Package & Subscription System

### Task 3.1: Package Management Database
**Prompt:**
Create the subscription package system:
- Create `packages` table: id, name, slug, description, price_monthly, price_quarterly, price_semi_annual, price_annual, price_lifetime, is_active, features_json, created_at, updated_at
- Create `package_modules` table: id, package_id, module_id (links packages to enabled modules)
- Create `subscriptions` table: id, tenant_id, package_id, status (active/expired/cancelled/grace), start_date, end_date, billing_cycle (monthly/quarterly/etc), created_at, updated_at
- Create `subscription_cycles` table: id, subscription_id, start_date, end_date, amount, status (pending/paid/failed), paid_at, created_at, updated_at
- Create `subscription_grace_periods` table: id, subscription_id, grace_start, grace_end, reason, created_at

**Deliverables:**
- Complete subscription database schema
- All relationships defined

---

### Task 3.2: Package CRUD & Management
**Prompt:**
Create super admin interfaces for package management:
- Create Livewire components for:
  - Package listing with status badges
  - Create/Edit package form with pricing for all billing cycles
  - Module selection for each package (checkboxes)
  - Package activation/deactivation
  - Package reordering/sorting
- Implement package comparison view for customers
- Create seeder for default packages (Free, Gold, Platinum)
- Add validation for pricing logic

**Deliverables:**
- Complete package management UI
- Default packages seeded
- Package comparison page

---

### Task 3.3: Subscription Management Logic
**Prompt:**
Implement subscription lifecycle management:
- Create SubscriptionManager service with methods:
  - `subscribe($tenant, $package, $billing_cycle)`
  - `renewSubscription($subscription)`
  - `cancelSubscription($subscription)`
  - `upgradePackage($subscription, $new_package)`
  - `downgradePackage($subscription, $new_package)`
  - `handleExpiration($subscription)`
  - `applyGracePeriod($subscription, $days)`
- Implement automatic downgrade to free package after grace period
- Create scheduled job to check subscription expirations daily
- Ensure modules are enabled/disabled based on active package
- Preserve theme purchases even after downgrade

**Deliverables:**
- Complete subscription management system
- Automatic expiration handling
- Grace period logic

---

### Task 3.4: Subscription UI for Tenants
**Prompt:**
Create tenant-facing subscription management interface:
- Create Livewire component for current subscription display
- Show package features, billing cycle, expiration date
- Create upgrade/downgrade flow with package comparison
- Implement billing history view
- Add renewal reminder notifications
- Create payment method selection interface
- Show grace period warnings if applicable

**Deliverables:**
- Tenant subscription dashboard
- Upgrade/downgrade functionality
- Billing history view

---

## Phase 4: Payment Integration

### Task 4.1: Payment Methods Database
**Prompt:**
Create payment infrastructure:
- Create `payment_methods` table: id, name, slug (stripe/bank_transfer/binance), is_active, config_json, created_at, updated_at
- Create `payment_proofs` table: id, subscription_cycle_id, payment_method_id, amount, proof_image, status (pending/approved/rejected), submitted_at, reviewed_at, reviewed_by, notes, created_at
- Create `transactions` table: id, tenant_id, subscription_cycle_id, payment_method_id, amount, currency, status, gateway_transaction_id, metadata_json, created_at, updated_at
- Add proper indexing

**Deliverables:**
- Payment database schema
- All relationships defined

---

### Task 4.2: Stripe Integration
**Prompt:**
Integrate Stripe payment gateway:
- Install Stripe SDK via Composer
- Create StripePaymentService with methods:
  - `createPaymentIntent($amount, $currency, $metadata)`
  - `confirmPayment($payment_intent_id)`
  - `handleWebhook($payload)`
  - `refundPayment($transaction_id, $amount)`
- Create Livewire component for Stripe checkout
- Implement webhook endpoint to handle payment confirmations
- Store transaction records after successful payment
- Automatically activate subscription after payment
- Add Stripe configuration in super admin panel (enable/disable, API keys)

**Deliverables:**
- Working Stripe integration
- Payment confirmation flow
- Webhook handling

---

### Task 4.3: Manual Payment Methods (Bank Transfer, Crypto)
**Prompt:**
Implement manual payment methods with proof upload:
- Create Livewire component for manual payment submission
- Allow tenants to upload payment proof (screenshot/receipt)
- Create super admin review interface for pending payment proofs
- Implement approve/reject functionality
- Send email notifications on approval/rejection
- Automatically activate subscription on approval
- Create bank account and crypto wallet configuration in super admin
- Display payment instructions based on selected method

**Deliverables:**
- Manual payment submission system
- Admin review interface
- Automatic activation on approval

---

### Task 4.4: Payment Dashboard & Reporting
**Prompt:**
Create payment monitoring and reporting:
- Create super admin dashboard showing:
  - Total revenue by period
  - Revenue by payment method
  - Pending payment proofs count
  - Failed payments
  - Refunds
- Create tenant payment history view
- Implement invoice generation (PDF) for each payment
- Add export functionality (CSV/Excel) for transactions
- Create revenue analytics charts using Chart.js or similar

**Deliverables:**
- Payment dashboard for super admin
- Invoice generation
- Revenue reports

---

## Phase 5: Theme System

### Task 5.1: Theme Database & Structure
**Prompt:**
Create theme marketplace infrastructure:
- Create `themes` table: id, name, slug, description, preview_image, demo_url, price, theme_type (personal/business), is_active, is_free, version, author, features_json, created_at, updated_at
  - **theme_type field:**
    - `personal`: Themes for single-branch salons (can be used by Personal accounts OR individual branches in Business accounts)
    - `business`: Themes for multi-branch businesses (Enterprise accounts only) with branch selection functionality
- Create `theme_purchases` table: id, tenant_id, theme_id, purchase_type (one_time/subscription), amount_paid, purchased_at, created_at
- Create `tenant_theme_settings` table: id, tenant_id, tenant_group_id (nullable), theme_id, is_active, theme_level (business/branch), settings_json, created_at, updated_at
  - **theme_level field:**
    - `business`: Theme applied at business/enterprise level (tenant_group_id populated, used for main domain)
    - `branch`: Theme applied at individual branch level (tenant_id populated, used for branch-specific domains)
- Create folder structure: `resources/themes/{theme-slug}/`
- Each theme folder should contain:
  - views/ (blade templates)
  - config.json (theme metadata including theme_type)
  - assets/ (theme-specific CSS/JS)
- Theme availability and usage rules:
  - **Personal account holders:**
    - Can select and use themes with theme_type='personal'
    - One theme for their single tenant/branch
  - **Enterprise/Business account holders:**
    - Can select ONE theme with theme_type='business' for their main company domain (e.g., mainbusiness.com)
    - Can ALSO select individual themes with theme_type='personal' for EACH branch
    - Each branch can have its own domain/subdomain (e.g., branch1.com, branch2.com) with its own theme
    - Each branch's theme works independently like a personal salon theme
    - Business theme purchases are shared across the tenant_group (all branches can use purchased themes)

**Deliverables:**
- Theme database schema with theme_type and theme_level support
- Theme folder structure
- Theme registration system
- Multi-level theme support (business + branch level)

---

### Task 5.2: Theme Engine & Rendering
**Prompt:**
Implement dynamic theme rendering system:
- Create ThemeEngine service with methods:
  - `getActiveTheme($tenant, $level = 'branch')` - gets theme for tenant at specified level
  - `getBusinessTheme($tenant_group_id)` - gets business-level theme for enterprise
  - `getBranchTheme($tenant_id)` - gets branch-level theme
  - `renderThemePage($theme, $page, $data)`
  - `getThemeConfig($theme)`
  - `switchTheme($tenant, $theme, $level)` - level can be 'business' or 'branch'
  - `validateThemeCompatibility($tenant, $theme, $level)` - ensures theme_type matches level
  - `getAvailableThemes($tenant, $level)` - returns themes compatible with account type and level
- Create middleware `ResolveTheme` that intelligently routes to the correct theme:
  - Checks if request is for tenant site (custom domain or /tenant-slug)
  - **Domain-based theme resolution logic:**
    - If domain belongs to a tenant with account_type='enterprise':
      - Check if domain is the MAIN business domain → Load business-level theme (theme_type='business')
      - Check if domain belongs to a specific branch → Load that branch's theme (theme_type='personal')
    - If domain belongs to a tenant with account_type='personal':
      - Load the tenant's personal theme
  - Sets appropriate theme view path
  - **For business-level themes (main domain):**
    - Check for branch selection in session/URL parameter
    - Load branch context for filtering services/products/staff
    - Pass all branches data to theme views
    - Enable branch selection functionality
  - **For branch-level themes (branch domains):**
    - Load single branch/tenant data directly
    - Render as standalone salon (just like personal account)
    - No branch selection needed
- Implement theme asset compilation in Vite for both theme types
- Create theme preview functionality for both levels
- Handle fallback to default theme based on context:
  - Personal accounts → default personal theme
  - Business accounts (main domain) → default business theme
  - Business accounts (branch domain) → default personal theme for that branch
- Add theme compatibility validation on theme activation

**Deliverables:**
- Working theme engine with multi-level theme support
- Domain-based theme resolution
- Dynamic theme rendering for business-level and branch-level themes
- Theme switching functionality with level validation
- Branch context handling for business themes

---

### Task 5.3: Theme Marketplace UI
**Prompt:**
Create theme marketplace for tenants:
- Create Livewire component showing all available themes
- **Filter and display themes based on account type:**
  - **Personal accounts:**
    - See only themes where theme_type='personal'
    - Simple theme selection interface
  - **Enterprise/Business accounts:**
    - See BOTH theme_type='business' AND theme_type='personal'
    - Separate tabs/sections:
      - "Business Theme" section - for main company domain
      - "Branch Themes" section - for individual branches
    - Show current business theme (for main domain)
    - Show list of branches with their current themes
    - Allow selecting theme for each branch independently
- Display theme preview images, features, pricing
- Show clear badges indicating theme type (Personal Theme / Business Theme)
- Implement theme preview mode (iframe or modal)
- Add purchase/activate flow with level specification:
  - For business accounts, specify if activating for business level or specific branch
  - Branch selector dropdown when activating personal themes
- Show "Purchased" badge on owned themes
- Allow theme switching from purchased themes:
  - Business accounts can switch business theme (affects main domain)
  - Business accounts can switch each branch's theme independently
  - Personal accounts can switch their single theme
- Create theme customization panel (colors, logo, etc.):
  - Business-level customization (for main domain)
  - Branch-level customization (for each branch)
- Ensure lifetime theme ownership persists across package downgrades
- Validate theme compatibility on activation:
  - Prevent activating business theme on personal account
  - Prevent activating business theme at branch level
  - Allow personal themes on both personal accounts and business branches

**Deliverables:**
- Theme marketplace UI with multi-level theme support
- Business and branch theme management interface
- Theme purchase flow with level selection
- Theme customization interface for both levels
- Theme type and level validation on activation

---

### Task 5.4: Default Personal Theme Development
**Prompt:**
Develop the first default theme for Personal accounts (single branch):
- Create "Modern" theme in `resources/themes/modern/`
- Set theme_type='personal' in config.json
- Design and implement the following pages using Tailwind CSS:
  - Home page (hero, services preview, about)
  - Services page (grid/list with filters)
  - Products page (e-commerce style)
  - About page
  - Contact page
  - Booking page (integrated with booking system)
  - Gallery page
- Make all pages responsive (mobile, tablet, desktop)
- Include theme settings for:
  - Primary/secondary colors
  - Logo upload
  - Social media links
  - Business hours
- Ensure SEO optimization (meta tags, structured data)

**Deliverables:**
- Complete default personal theme
- All pages responsive and functional
- Theme customization working

---

### Task 5.5: Business Multi-Branch Theme Development
**Prompt:**
Develop business themes for Enterprise/Business accounts with multi-branch functionality:
- Create "Business Pro" theme in `resources/themes/business-pro/`
- Set theme_type='business' in config.json
- **Implement multi-branch functionality:**
  - Branch selection component:
    - Location/Branch selector on homepage (dropdown or map view)
    - Show all branches under the tenant_group
    - Display branch details (name, address, phone, hours)
  - Branch-specific pages:
    - When customer selects a branch, context switches to that branch
    - Services page shows only services available at selected branch
    - Products page shows products available at selected branch
    - Booking page books for selected branch only
    - Staff list shows staff working at selected branch
  - Branch comparison view:
    - Allow customers to compare services across branches
    - Show branch locations on map
  - Persistent branch selection (store in session/cookie)
  - Branch switching without losing shopping cart
- Design and implement pages:
  - Landing page with branch selector
  - Services page (branch-specific)
  - Products page (branch-specific)
  - Booking page (branch-specific with branch selector)
  - About page (company overview + all branches)
  - Contact page (all branch locations + contact forms)
  - Gallery page (can show all branches or branch-specific)
- Include all features from personal theme plus multi-branch capabilities
- Make all pages responsive (mobile, tablet, desktop)
- Include theme settings for:
  - Primary/secondary colors
  - Company logo
  - Branch-specific customization options
  - Social media links
  - Business hours per branch
- Ensure SEO optimization with branch-specific meta tags

**Deliverables:**
- Complete business theme with multi-branch support
- Branch selection and switching functionality
- Branch-specific content filtering
- All pages responsive and functional
- Theme customization working

---

### Task 5.6: Custom Domain Integration
**Prompt:**
Implement custom domain support for tenant themes:
- Create `tenant_domains` table: id, tenant_id, tenant_group_id (nullable), domain, domain_type (business/branch), is_primary, is_verified, verification_token, created_at, updated_at
  - **domain_type field:**
    - `business`: Main company domain for enterprise (e.g., mainbusiness.com) - uses business-level theme
    - `branch`: Branch-specific domain (e.g., branch1.com, subbusiness.com) - uses branch-level theme
- Create Livewire component for tenant to add custom domain with domain type selection
- **For Personal accounts:**
  - Can add one domain (domain_type automatically set to 'branch')
  - Domain uses their personal theme
- **For Business/Enterprise accounts:**
  - Can add ONE business-level domain (domain_type='business') for main company site
  - Can add multiple branch-level domains (domain_type='branch'), one per branch
  - Branch selector when adding branch domain
  - Each branch domain uses that branch's individual theme
- Implement domain verification process (DNS TXT record)
- Update `ResolveTenantFromDomain` middleware to:
  - Check tenant_domains table
  - Identify if domain is business-level or branch-level
  - Resolve to appropriate theme (business theme vs branch theme)
- Create SSL certificate generation integration (Let's Encrypt)
- Add domain management UI (add, verify, remove):
  - For business accounts, show:
    - Business domain section
    - Branch domains section (grouped by branch)
  - Clear indication of which theme will be used for each domain
- Create documentation for domain DNS configuration

**Deliverables:**
- Custom domain functionality with business/branch support
- Multi-domain support for business accounts
- Domain verification system
- SSL support
- Domain-to-theme resolution

---

### Task 5.7: Branch Theme Management for Business Accounts
**Prompt:**
Create comprehensive branch theme management interface for business/enterprise accounts:
- Create "Theme Management" dashboard section for business accounts with two main areas:
  - **Business Theme Panel:**
    - Select and customize theme for main business domain
    - Preview business theme with all branches
    - Business theme settings (company logo, colors, etc.)
  - **Branch Themes Panel:**
    - List all branches with their current themes
    - "Set Theme" button for each branch
    - Branch theme preview
    - Branch-specific customization
- Implement branch theme selector:
  - Shows all purchased personal themes
  - Apply theme to specific branch
  - Each branch can have different theme
  - Preview before applying
- Create branch theme customization interface:
  - Each branch can customize their theme independently:
    - Branch-specific logo
    - Branch-specific colors
    - Branch-specific content (banner images, text)
    - Branch-specific contact info
  - Customizations are stored separately per branch
- Add bulk actions for branch themes:
  - "Apply same theme to all branches"
  - "Copy customizations from one branch to others"
  - "Reset branch theme to default"
- Create theme preview for both levels:
  - Preview business theme (shows branch selector)
  - Preview individual branch theme (shows as standalone salon)
- Show active domains for each theme level:
  - Business theme → business domain (e.g., mainbusiness.com)
  - Each branch theme → branch domain (e.g., branch1.com)
- Implement theme activation workflow:
  - Validate theme compatibility
  - Confirm domain mapping
  - Preview before going live
  - One-click activation

**Deliverables:**
- Branch theme management dashboard
- Branch-specific theme selection interface
- Branch-level theme customization
- Bulk theme management actions
- Multi-level theme preview system

---

## Phase 6: Marketplace Module (Public SaaS Side)

### Task 6.1: Marketplace Database Schema
**Prompt:**
Create marketplace-specific database tables:
- Create `tenant_profiles` table: id, tenant_id, display_name, tagline, description, banner_image, rating_average, total_reviews, total_bookings, created_at, updated_at
- Create `marketplace_categories` table: id, name, slug, icon, parent_id, created_at, updated_at
- Create `tenant_categories` table: id, tenant_id, category_id
- Create `reviews` table: id, tenant_id, customer_id, booking_id, rating, review_text, images_json, status (pending/approved/rejected), created_at, updated_at
- Create `wishlists` table: id, customer_id, tenant_id, created_at
- Add indexes for search optimization

**Deliverables:**
- Marketplace database schema
- Proper indexing for search performance

---

### Task 6.2: Tenant Discovery & Search
**Prompt:**
Implement tenant search and discovery features:
- Create Livewire component for marketplace homepage
- Implement search functionality with filters:
  - Location (city-based)
  - Category
  - Services offered
  - Price range
  - Rating
  - Availability
- Create tenant listing page with:
  - Grid and list view toggle
  - Sort options (rating, price, distance, newest)
  - Pagination
  - Quick book button
- Implement search indexing for performance
- Add featured tenants section
- Create "Near Me" functionality using geolocation

**Deliverables:**
- Marketplace homepage
- Advanced search and filtering
- Tenant listing with sorting

---

### Task 6.3: Tenant Public Profile Page
**Prompt:**
Create public-facing tenant profile page on marketplace:
- Design tenant profile page showing:
  - Banner image, logo, business name
  - About section
  - Services list with pricing
  - Products available for sale
  - Photo gallery
  - Reviews and ratings
  - Business hours
  - Location map
  - Quick booking widget
- Make profile SEO-optimized with structured data
- Add social sharing buttons
- Implement review submission form for verified customers
- Show "Popular services" section

**Deliverables:**
- Complete tenant profile page
- Review system
- SEO optimization

---

### Task 6.4: Marketplace Booking Flow
**Prompt:**
Implement booking flow from marketplace:
- Create multi-step booking wizard:
  - Step 1: Select service
  - Step 2: Choose date and time
  - Step 3: Select staff (optional, if enabled)
  - Step 4: Customer information
  - Step 5: Payment/confirmation
- Implement real-time availability checking
- Show available time slots based on:
  - Staff availability
  - Service duration
  - Existing bookings
- Allow guest checkout or account creation
- Send booking confirmation email
- Add booking to tenant's booking system automatically

**Deliverables:**
- Complete marketplace booking flow
- Real-time availability engine
- Booking confirmation system

---

### Task 6.5: Reviews & Rating System
**Prompt:**
Implement comprehensive review system:
- Allow only verified customers (completed bookings) to leave reviews
- Create review submission form with:
  - Star rating (1-5)
  - Text review
  - Photo upload (optional)
- Implement review moderation (pending/approved/rejected)
- Calculate and update tenant rating average automatically
- Create super admin review moderation panel
- Display reviews on tenant profile with sorting (newest, highest rated)
- Add review response feature for tenant owners
- Implement review reporting for inappropriate content

**Deliverables:**
- Complete review system
- Moderation workflow
- Automatic rating calculation

---

## Phase 7: Tenant Management System - Core Operations

### Task 7.1: POS & Billing Module - Database
**Prompt:**
Create Point of Sale and billing database structure:
- Create `invoices` table: id, tenant_id, invoice_number, customer_id, staff_id, subtotal, tax, discount, total, payment_status (pending/partial/paid/refunded), invoice_date, notes, created_at, updated_at
- Create `invoice_items` table: id, invoice_id, item_type (service/product), item_id, quantity, unit_price, discount, tax, total, created_at, updated_at
- Create `payments` table: id, invoice_id, payment_method, amount, reference_number, payment_date, notes, created_at, updated_at
- Create `refunds` table: id, invoice_id, amount, reason, refunded_by, refunded_at, created_at
- Add unique invoice numbering per tenant

**Deliverables:**
- Complete POS database schema
- Invoice numbering system

---

### Task 7.2: POS Interface
**Prompt:**
Create Point of Sale interface for tenant staff:
- Design POS screen with Livewire:
  - Customer selection/quick add
  - Service selection with search
  - Product selection with search
  - Cart showing selected items
  - Quantity adjustment
  - Discount application (percentage or fixed)
  - Tax calculation
  - Multiple payment methods
  - Split payment support
- Implement real-time total calculation
- Add quick actions (hold, void, reprint)
- Create receipt print template
- Implement barcode scanner support for products
- Add keyboard shortcuts for common actions

**Deliverables:**
- Complete POS interface
- Receipt generation
- Fast and intuitive UX

---

### Task 7.3: Invoice Management
**Prompt:**
Create invoice management system:
- Create invoice listing page with filters:
  - Date range
  - Payment status
  - Customer
  - Staff member
- Implement invoice detail view showing:
  - All items
  - Payment history
  - Customer info
  - Print/download options
- Add partial payment tracking
- Implement refund workflow
- Create invoice PDF generation
- Add email invoice functionality
- Implement invoice editing (before payment)

**Deliverables:**
- Invoice management interface
- PDF generation
- Refund system

---

### Task 7.4: Payment Processing
**Prompt:**
Implement tenant payment collection system:
- Create payment collection interface showing:
  - Invoice total
  - Amount paid
  - Amount due
  - Payment method selection (cash, card, online, wallet)
- Support split payments (multiple methods for one invoice)
- Implement payment receipt generation
- Add daily sales reconciliation report
- Create cash drawer management (open, close, track)
- Implement payment method configuration per tenant
- Add tip collection option

**Deliverables:**
- Payment collection system
- Receipt generation
- Cash management

---

## Phase 8: Staff Management Module

### Task 8.1: Staff Database Schema
**Prompt:**
Create comprehensive staff management database:
- Create `staff` table: id, tenant_id, user_id, employee_id, department, designation, hire_date, employment_type (full_time/part_time/contract), status (active/inactive/terminated), created_at, updated_at
- Create `seats` table: id, tenant_id, seat_number, seat_name, location, is_active, created_at, updated_at
- Create `staff_seat_assignments` table: id, staff_id, seat_id, assigned_from, assigned_until, is_current, created_at
- Create `attendance_logs` table: id, staff_id, date, check_in, check_out, total_hours, status (present/absent/half_day/leave), notes, created_at, updated_at
- Create `leaves` table: id, staff_id, leave_type, from_date, to_date, total_days, reason, status (pending/approved/rejected), created_at, updated_at

**Deliverables:**
- Staff management database schema
- All relationships defined

---

### Task 8.2: Staff CRUD & Profile Management
**Prompt:**
Create staff management interface:
- Create Livewire components for:
  - Staff listing with search and filters
  - Add new staff form with:
    - Personal information
    - Employment details
    - Role assignment
    - Seat assignment
    - Service assignment
    - Commission structure
  - Staff profile page showing:
    - Personal details
    - Assigned services
    - Performance metrics
    - Attendance history
    - Salary history
- Implement staff activation/deactivation
- Add photo upload for staff
- Create staff directory view for customers

**Deliverables:**
- Complete staff management UI
- Staff profile pages
- Staff directory

---

### Task 8.3: Attendance Management
**Prompt:**
Implement attendance tracking system:
- Create attendance marking interface:
  - Daily attendance list
  - Quick mark present/absent
  - Late arrival marking
  - Early departure marking
- Implement attendance report generation:
  - Monthly attendance summary
  - Staff-wise attendance
  - Absent/late reports
- Create leave management system:
  - Leave application form
  - Leave approval workflow
  - Leave balance tracking
  - Leave calendar view
- Add attendance dashboard showing:
  - Today's attendance
  - Pending leave requests
  - Attendance trends

**Deliverables:**
- Attendance tracking system
- Leave management
- Attendance reports

---

### Task 8.4: Salary & Commission Management
**Prompt:**
Create salary and commission tracking:
- Create `salary_configs` table: id, staff_id, tenant_id, base_salary, salary_type (monthly/daily/hourly), effective_from, effective_until, created_at, updated_at
- Create `commissions` table: id, staff_id, invoice_id, service_id, commission_type (percentage/fixed), commission_rate, commission_amount, paid_status, created_at, updated_at
- Create `salary_payments` table: id, staff_id, tenant_id, period_month, base_salary, total_commission, bonuses, deductions, net_salary, payment_date, status, created_at, updated_at
- Create salary configuration interface with account-type specific behavior:
  - **For Personal Accounts (single branch):**
    - Salon owner can set salaries for their own employees
    - Direct access to salary configuration for all staff
    - Simple salary management interface
  - **For Business/Enterprise Accounts (multi-branch):**
    - Salon owner/Admin can set salaries for employees across all branches
    - Branch-wise salary configuration
    - View and manage salaries for each branch separately
    - Ability to set different salary structures per branch
    - Centralized salary overview across all branches
    - Option to copy salary structure from one branch to another
- Implement automatic commission calculation on service completion
- Create salary processing workflow:
  - Generate monthly salary slips
  - Include commissions earned
  - Apply deductions
  - Mark as paid
  - For enterprise accounts, process salaries branch-wise or consolidated
- Add salary payment history
- Add salary comparison across branches (enterprise accounts only)

**Deliverables:**
- Salary management system for both personal and enterprise accounts
- Commission tracking
- Salary slip generation
- Branch-wise salary management for enterprise accounts

---

### Task 8.5: Seat Management
**Prompt:**
Implement seat/station management system:
- Create seat configuration interface:
  - Add/edit/delete seats
  - Seat numbering/naming
  - Seat location within premises
  - Seat type (styling, makeup, spa, etc.)
- Create seat assignment interface:
  - Assign seat to staff
  - Set assignment duration
  - Handle seat transfers
  - View seat assignment history
- Add seat utilization dashboard showing:
  - Currently occupied seats
  - Seat assignment timeline
  - Seat-wise revenue
- Implement seat-based service routing in POS

**Deliverables:**
- Seat management system
- Seat assignment workflow
- Seat utilization tracking

---

### Task 8.6: Staff Performance Dashboard
**Prompt:**
Create comprehensive staff performance analytics:
- Create dashboard showing:
  - Total services performed
  - Total revenue generated
  - Average service rating
  - Commission earned
  - Attendance percentage
  - Customer retention rate
- Add comparison charts (staff vs staff, period vs period)
- Implement leaderboard for top performers
- Create exportable performance reports
- Add goal setting and tracking for staff

**Deliverables:**
- Staff performance dashboard
- Comparative analytics
- Performance reports

---

## Phase 9: Inventory & Expense Management

### Task 9.1: Product & Inventory Database
**Prompt:**
Create comprehensive inventory management database:
- Create `products` table: id, tenant_id, sku, name, description, category_id, brand, is_sellable, is_consumable, cost_price, selling_price, stock_quantity, min_stock_level, unit, images_json, status, created_at, updated_at
- Create `product_categories` table: id, tenant_id, name, slug, parent_id, created_at, updated_at
- Create `stock_movements` table: id, tenant_id, product_id, movement_type (in/out/adjustment), quantity, reference_type (purchase/sale/usage/waste), reference_id, cost_per_unit, notes, created_by, created_at
- Create `expenses` table: id, tenant_id, expense_category_id, product_id, amount, quantity, description, expense_date, created_by, created_at, updated_at
- Create `expense_categories` table: id, tenant_id, name, slug, created_at, updated_at
- Create `vendors` table: id, tenant_id, name, contact_person, email, phone, address, created_at, updated_at

**Deliverables:**
- Complete inventory database schema
- Product and stock tracking structure

---

### Task 9.2: Product Management Interface
**Prompt:**
Create product and inventory management UI:
- Create product listing page with:
  - Grid/list view toggle
  - Search and filtering
  - Category filter
  - Stock status filter (in stock/low stock/out of stock)
  - Bulk actions
- Create add/edit product form with:
  - Basic information
  - Pricing (cost and selling)
  - Stock quantity
  - Product type (sellable/consumable/both)
  - Multiple images upload
  - Category selection
  - Vendor assignment
  - Min stock alert level
- Add product import functionality (CSV)
- Implement barcode generation
- Create product quick view modal

**Deliverables:**
- Complete product management UI
- Product import/export
- Barcode generation

---

### Task 9.3: Stock Management
**Prompt:**
Implement stock tracking and management:
- Create stock adjustment interface:
  - Add stock (purchase/return)
  - Remove stock (usage/sale/waste)
  - Transfer between locations (future)
- Implement automatic stock deduction on:
  - Product sale
  - Service usage (consumables)
- Create stock movement history view
- Add low stock alerts
- Implement stock valuation reports
- Create stock count/audit interface
- Add stock alerts notification system

**Deliverables:**
- Stock management system
- Automatic stock tracking
- Low stock alerts

---

### Task 9.4: Expense Management
**Prompt:**
Create comprehensive expense tracking:
- Create expense entry form with:
  - Expense category
  - Product linkage (optional)
  - Amount
  - Quantity
  - Date
  - Description/notes
  - Receipt upload
- Create expense listing with filters:
  - Date range
  - Category
  - Amount range
  - Created by
- Implement expense categories management
- Add recurring expense setup
- Create expense approval workflow (for certain amounts)
- Generate expense reports:
  - Daily/monthly/yearly expenses
  - Category-wise breakdown
  - Product usage expenses
  - Expense trends

**Deliverables:**
- Expense tracking system
- Expense categorization
- Expense reports

---

### Task 9.5: Vendor Management
**Prompt:**
Create vendor/supplier management system:
- Create vendor listing page
- Add vendor CRUD interface with:
  - Contact details
  - Product catalog
  - Payment terms
  - Transaction history
- Link products to vendors
- Track purchases from vendors
- Add vendor payment tracking
- Generate vendor-wise purchase reports
- Implement vendor rating system

**Deliverables:**
- Vendor management system
- Vendor tracking
- Purchase reports

---

## Phase 10: Services & Offer Management

### Task 10.1: Services Database
**Prompt:**
Create service management database structure:
- Create `services` table: id, tenant_id, name, description, category_id, duration_minutes, price, is_active, allows_staff_selection, requires_deposit, deposit_amount, images_json, created_at, updated_at
- Create `service_categories` table: id, tenant_id, name, slug, icon, parent_id, created_at, updated_at
- Create `service_staff` table: id, service_id, staff_id, is_available, custom_price, created_at
- Create `service_products` table: id, service_id, product_id, quantity_used, created_at (consumables used in service)
- Create `service_bundles` table: id, tenant_id, name, description, bundle_services_json, original_price, bundle_price, is_active, created_at, updated_at
- Create `offers` table: id, tenant_id, name, description, offer_type (percentage/fixed/bundle), discount_value, applicable_to (services/products/both), conditions_json, valid_from, valid_until, is_active, created_at, updated_at

**Deliverables:**
- Services database schema
- Bundles and offers structure

---

### Task 10.2: Service Management Interface
**Prompt:**
Create service management UI:
- Create service listing page with:
  - Category-wise grouping
  - Search and filter
  - Active/inactive toggle
  - Quick edit actions
- Create add/edit service form with:
  - Service details
  - Category selection
  - Pricing
  - Duration
  - Staff assignment (multi-select)
  - Product assignment (consumables)
  - Custom pricing per staff
  - Image gallery
  - Deposit settings
- Implement service categories management
- Add service import/export
- Create service preview for customers

**Deliverables:**
- Service management UI
- Service categorization
- Staff-service assignment

---

### Task 10.3: Service Bundles & Packages
**Prompt:**
Create service bundle creation system:
- Create bundle builder interface:
  - Select multiple services
  - Set bundle name and description
  - Calculate total original price
  - Set discounted bundle price
  - Set validity period
- Create bundle listing page
- Implement bundle activation/deactivation
- Show savings percentage on bundles
- Add bundle to POS system
- Display bundles on marketplace and theme sites

**Deliverables:**
- Bundle creation system
- Bundle management UI
- Bundle integration in sales

---

### Task 10.4: Offers & Promotions
**Prompt:**
Create comprehensive offer management:
- Create offer creation interface with:
  - Offer name and description
  - Offer type (percentage discount, fixed discount, buy-one-get-one)
  - Applicable to (specific services, categories, products)
  - Discount value
  - Validity period
  - Usage limits
  - Coupon code (optional)
  - Terms and conditions
- Create offer listing and management
- Implement automatic offer application in POS
- Add coupon code validation
- Create offer performance tracking:
  - Times used
  - Revenue impact
  - Customer acquisition from offer
- Display active offers on tenant sites

**Deliverables:**
- Offer management system
- Coupon code system
- Offer analytics

---

## Phase 11: Booking Management System

### Task 11.1: Booking Database
**Prompt:**
Create comprehensive booking system database:
- Create `bookings` table: id, tenant_id, customer_id, booking_number, booking_type (online/walk_in/phone), booking_date, booking_time, status (pending/confirmed/in_progress/completed/cancelled/no_show), total_amount, deposit_paid, notes, created_at, updated_at
- Create `booking_services` table: id, booking_id, service_id, staff_id, start_time, end_time, price, status, created_at
- Create `booking_products` table: id, booking_id, product_id, quantity, price, created_at
- Create `booking_status_history` table: id, booking_id, old_status, new_status, changed_by, reason, created_at
- Create `staff_availability` table: id, staff_id, day_of_week, start_time, end_time, is_available, created_at, updated_at
- Create `booking_blocks` table: id, tenant_id, staff_id, from_datetime, to_datetime, reason, created_at (for blocking time slots)

**Deliverables:**
- Booking database schema
- Staff availability tracking
- Booking history

---

### Task 11.2: Availability Engine
**Prompt:**
Implement real-time availability calculation engine:
- Create AvailabilityService with methods:
  - `getAvailableSlots($tenant, $service, $date, $staff = null)`
  - `checkSlotAvailability($staff, $service, $datetime)`
  - `calculateEndTime($start_time, $service_duration)`
- Algorithm should consider:
  - Staff working hours
  - Existing bookings
  - Service duration
  - Buffer time between bookings (configurable)
  - Blocked time slots
- Implement slot generation with 15-minute intervals
- Cache availability for performance
- Create configuration for:
  - Business hours
  - Booking buffer time
  - Advance booking limit
  - Same-day booking cutoff

**Deliverables:**
- Availability calculation engine
- Real-time slot generation
- Configurable booking settings

---

### Task 11.3: Online Booking Interface (Marketplace & Theme Sites)
**Prompt:**
Create customer-facing booking interface:
- Design multi-step booking wizard with account-type specific flow:
  - **For Business/Enterprise accounts (using business themes):**
    - Step 0: Branch selection (show all branches with locations, allow customer to select preferred branch)
    - Step 1: Service selection (filtered by selected branch with category filter)
    - Step 2: Date selection (calendar view)
    - Step 3: Time slot selection (show available slots for selected branch)
    - Step 4: Staff selection (show staff at selected branch, optional if enabled)
    - Step 5: Customer details (name, phone, email)
    - Step 6: Confirmation and payment
  - **For Personal accounts (using personal themes):**
    - Step 1: Service selection (with category filter)
    - Step 2: Date selection (calendar view)
    - Step 3: Time slot selection (show available slots)
    - Step 4: Staff selection (optional, if enabled)
    - Step 5: Customer details (name, phone, email)
    - Step 6: Confirmation and payment
- For business themes:
  - Display branch selector prominently
  - Allow changing branch during booking process
  - Show branch address and contact info
  - Persist selected branch in session
- Implement real-time availability checking (branch-specific for business accounts)
- Show service details, duration, and price
- Add special requests/notes field
- Implement deposit payment (if required)
- Send booking confirmation email and SMS (include branch details for business accounts)
- Add booking to customer account
- Create booking confirmation page with:
  - Booking details (including branch location for business accounts)
  - Add to calendar link
  - Cancellation policy
  - Branch contact info (for business accounts)

**Deliverables:**
- Complete online booking flow for both personal and business themes
- Branch selection for business accounts
- Real-time availability display
- Booking confirmations with branch context

---

### Task 11.4: Admin Booking Management
**Prompt:**
Create booking management interface for tenant admin/staff:
- Create booking calendar view:
  - Day/week/month views
  - Color-coded by status
  - Drag-and-drop rescheduling
  - Staff-wise view
  - Service-wise view
- Create quick booking form for walk-in/phone bookings:
  - Customer search/quick add
  - Service selection
  - Staff selection
  - Date/time selection
  - Status setting
- Create booking detail view with:
  - Customer information
  - Services and staff assigned
  - Status timeline
  - Notes/comments
  - Payment status
  - Actions (confirm, cancel, reschedule, mark completed, no-show)
- Implement booking list with filters:
  - Date range
  - Status
  - Customer
  - Staff
  - Service
- Add bulk actions (cancel, confirm, export)

**Deliverables:**
- Booking calendar interface
- Quick booking for staff
- Comprehensive booking management

---

### Task 11.5: Booking Status Management
**Prompt:**
Implement booking lifecycle and status management:
- Create status transition workflow:
  - Pending → Confirmed → In Progress → Completed
  - Allow cancellation from any status
  - Mark no-show
- Implement automatic status updates:
  - Auto-confirm bookings after payment
  - Auto-mark in-progress on booking time
  - Remind to mark completed after end time
- Create cancellation workflow:
  - Cancellation reason selection
  - Refund processing (if applicable)
  - Notification to customer
  - Free up time slot
- Add no-show handling:
  - Track no-show history
  - Apply no-show fees (configurable)
  - Block repeated no-show customers (optional)
- Send status change notifications (email/SMS)
- Track all status changes in history

**Deliverables:**
- Complete booking lifecycle
- Status transition logic
- Cancellation and no-show handling

---

### Task 11.6: Booking Notifications & Reminders
**Prompt:**
Create comprehensive booking notification system:
- Implement automated notifications for:
  - Booking confirmation (email + SMS)
  - Booking reminder 24 hours before (email + SMS)
  - Booking reminder 2 hours before (SMS)
  - Booking cancellation
  - Booking rescheduling
  - Payment confirmation
- Create notification templates management
- Add personalization variables (customer name, time, service, etc.)
- Implement notification scheduling using queues
- Create notification history tracking
- Add tenant configuration for:
  - Enable/disable specific notifications
  - Customize reminder timings
  - Customize message templates

**Deliverables:**
- Automated notification system
- Customizable templates
- Reminder scheduling

---

## Phase 12: Training Management System

### Task 12.1: Training Module Database
**Prompt:**
Create training/student management database:
- Create `trainees` table: id, tenant_id, user_id, trainee_code, course_name, enrollment_date, course_duration, course_fee, fee_paid, fee_pending, status (active/completed/dropped), completion_date, created_at, updated_at
- Create `trainee_payments` table: id, trainee_id, amount, payment_date, payment_method, receipt_number, notes, created_at
- Create `trainee_attendance` table: id, trainee_id, date, status (present/absent/leave), check_in, check_out, notes, created_at
- Create `training_courses` table: id, tenant_id, name, description, duration, fee, is_active, created_at, updated_at
- Create `trainee_progress` table: id, trainee_id, module_name, completion_percentage, completed_date, notes, created_at
- Create `trainee_certifications` table: id, trainee_id, certificate_name, issue_date, certificate_url, created_at

**Deliverables:**
- Training module database
- Student tracking structure

---

### Task 12.2: Trainee Management Interface
**Prompt:**
Create trainee/student management UI:
- Create trainee listing page with:
  - Search and filters (status, course, date)
  - Active/completed/dropped tabs
  - Fee payment status
- Create trainee enrollment form:
  - Personal information
  - Course selection
  - Fee structure
  - Initial payment
  - Document upload (ID, certificates, etc.)
- Create trainee profile page showing:
  - Personal details
  - Course information
  - Fee payment history
  - Attendance summary
  - Progress tracking
  - Certification status
- Add trainee conversion to staff workflow
- Implement trainee ID card generation

**Deliverables:**
- Trainee management UI
- Enrollment workflow
- Trainee profiles

---

### Task 12.3: Training Fee Management
**Prompt:**
Create fee collection and tracking for trainees:
- Create fee payment collection interface:
  - Outstanding balance display
  - Payment collection form
  - Receipt generation
  - Payment history
- Implement installment plans:
  - Define payment schedule
  - Track installment due dates
  - Send payment reminders
  - Mark overdue payments
- Create fee reports:
  - Total fees collected
  - Pending fees
  - Overdue fees
  - Trainee-wise fee status
- Add fee defaulter list
- Implement automated payment reminders

**Deliverables:**
- Fee collection system
- Installment tracking
- Fee reports

---

### Task 12.4: Trainee Attendance & Progress
**Prompt:**
Implement trainee attendance and progress tracking:
- Create attendance marking interface:
  - Daily trainee list
  - Quick attendance marking
  - Check-in/check-out times
- Generate attendance reports:
  - Monthly attendance summary
  - Trainee-wise attendance
  - Attendance percentage
- Create progress tracking:
  - Course modules/topics
  - Completion percentage
  - Assessment scores
  - Skill evaluation
- Add certification issuance:
  - Certificate template design
  - Automatic certificate generation
  - Digital certificate download
- Implement trainee performance dashboard

**Deliverables:**
- Attendance tracking
- Progress monitoring
- Certificate issuance

---

## Phase 13: Customer Management

### Task 13.1: Customer Database & CRM
**Prompt:**
Create customer relationship management system:
- Create `customers` table: id, tenant_id, user_id, customer_code, phone, alternate_phone, date_of_birth, gender, address, city, state, country, notes, loyalty_points, wallet_balance, status, created_at, updated_at
- Create `customer_visits` table: id, customer_id, tenant_id, visit_date, services_taken, amount_spent, staff_id, created_at
- Create `customer_notes` table: id, customer_id, note, created_by, created_at
- Create `customer_preferences` table: id, customer_id, preferred_staff_id, preferred_services_json, allergies, skin_type, created_at
- Create `loyalty_points_transactions` table: id, customer_id, points, transaction_type (earned/redeemed), reference_id, created_at
- Create `wallet_transactions` table: id, customer_id, amount, transaction_type (credit/debit), reference_id, created_at

**Deliverables:**
- Customer CRM database
- Visit and transaction tracking

---

### Task 13.2: Customer Profile Management
**Prompt:**
Create comprehensive customer profile system:
- Create customer listing page with:
  - Search (name, phone, email)
  - Filters (status, visit count, spending)
  - Sorting options
  - Export functionality
- Create customer profile page showing:
  - Personal information
  - Contact details
  - Visit history
  - Services history
  - Products purchased
  - Total spending
  - Last visit date
  - Loyalty points
  - Wallet balance
  - Notes and preferences
  - Upcoming bookings
- Add customer quick add from POS
- Implement customer merge functionality (duplicate removal)
- Add customer tagging system (VIP, regular, new, etc.)

**Deliverables:**
- Customer profile system
- Customer search and filtering
- Visit history tracking

---

### Task 13.3: Loyalty Program (Future-Ready)
**Prompt:**
Create loyalty and rewards program infrastructure:
- Create loyalty program configuration:
  - Points earning rules (spend-based)
  - Points redemption rules
  - Reward tiers (Bronze, Silver, Gold)
  - Tier benefits
- Implement points earning on purchases
- Create points redemption in POS
- Add loyalty dashboard for customers:
  - Current points
  - Points history
  - Available rewards
  - Tier status
- Create tier upgrade notifications
- Generate loyalty reports

**Deliverables:**
- Loyalty program infrastructure
- Points earning and redemption
- Tier system

---

### Task 13.4: Customer Wallet System (Future-Ready)
**Prompt:**
Create customer wallet/prepaid system:
- Implement wallet recharge:
  - Customer can add money to wallet
  - Bonus on recharge (configurable)
  - Payment gateway integration
- Enable wallet payments in POS
- Show wallet balance in customer profile
- Create wallet transaction history
- Implement wallet refund process
- Add low balance notifications
- Generate wallet usage reports

**Deliverables:**
- Wallet system
- Wallet transactions
- Wallet reports

---

## Phase 14: Reporting & Analytics

### Task 14.1: Financial Reports
**Prompt:**
Create comprehensive financial reporting:
- Create revenue reports:
  - Daily/weekly/monthly/yearly revenue
  - Revenue by service
  - Revenue by product
  - Revenue by staff
  - Revenue trends and charts
- Create expense reports:
  - Expense breakdown by category
  - Expense trends
  - Product usage expenses
- Create profit & loss statement:
  - Total revenue
  - Total expenses
  - Net profit
  - Profit margin
- Add tax reports (GST/VAT ready)
- Create payment method breakdown
- Implement comparison reports (period vs period)
- Add export to PDF/Excel

**Deliverables:**
- Financial reporting dashboard
- P&L statements
- Export functionality

---

### Task 14.2: Staff Performance Reports
**Prompt:**
Create staff performance analytics:
- Create reports showing:
  - Services performed per staff
  - Revenue generated per staff
  - Commission earned
  - Average service rating
  - Customer retention rate
  - Attendance percentage
  - Efficiency metrics
- Add staff comparison reports
- Create staff leaderboard
- Implement goal vs actual tracking
- Add staff productivity dashboard
- Generate monthly performance cards

**Deliverables:**
- Staff performance reports
- Comparative analytics
- Performance cards

---

### Task 14.3: Sales & Booking Analytics
**Prompt:**
Create sales and booking analytics:
- Create booking reports:
  - Total bookings by period
  - Booking sources (online/walk-in/phone)
  - Booking status distribution
  - Peak booking times/days
  - No-show analytics
  - Cancellation reasons
- Create service analytics:
  - Most popular services
  - Service-wise revenue
  - Service utilization rate
  - Service rating trends
- Create product sales reports:
  - Best selling products
  - Product-wise profit
  - Product performance trends
- Add customer acquisition reports
- Implement funnel analysis (marketplace → booking → completion)

**Deliverables:**
- Sales analytics
- Booking analytics
- Service performance reports

---

### Task 14.4: Business Intelligence Dashboard
**Prompt:**
Create comprehensive business intelligence dashboard:
- Design main dashboard with KPIs:
  - Today's revenue
  - Today's bookings
  - Pending bookings
  - Staff on duty
  - Top performing service
  - Top performing staff
  - Low stock alerts
  - Pending payments
- Add revenue trends chart (last 30 days)
- Create booking calendar heatmap
- Add quick stats widgets
- Implement real-time updates
- Create customizable dashboard (drag-drop widgets)
- Add date range selector
- Implement dashboard export

**Deliverables:**
- BI Dashboard
- Real-time KPIs
- Customizable widgets

---

### Task 14.5: Export & Scheduled Reports
**Prompt:**
Implement report export and scheduling:
- Add export functionality to all reports:
  - PDF export
  - Excel export
  - CSV export
- Create scheduled reports:
  - Daily sales summary (email)
  - Weekly performance report
  - Monthly financial report
- Implement email delivery of scheduled reports
- Add report templates
- Create report history/archive
- Allow custom report building (select metrics and dimensions)

**Deliverables:**
- Export functionality
- Scheduled reports
- Custom report builder

---

## Phase 15: SaaS Super Admin System

### Task 15.1: Super Admin Dashboard
**Prompt:**
Create super admin control panel:
- Design super admin dashboard showing:
  - Total tenants (active/inactive/blocked)
  - Total revenue (all time, monthly)
  - Active subscriptions
  - Expired subscriptions
  - Pending payment proofs
  - Recent tenant registrations
  - Revenue trends chart
  - Package distribution chart
  - Theme sales chart
- Add quick actions:
  - Block/unblock tenant
  - Approve payment
  - Send announcement
- Create tenant list with:
  - Search and filters
  - Tenant details quick view
  - Subscription status
  - Actions menu
- Implement tenant switch functionality (view as tenant)

**Deliverables:**
- Super admin dashboard
- Tenant management interface
- Quick actions

---

### Task 15.2: Tenant Monitoring & Blueprint
**Prompt:**
Create tenant monitoring and blueprint system:
- Create tenant blueprint page showing:
  - Basic information
  - Subscription details
  - Active package
  - Enabled modules
  - Active theme
  - Total staff
  - Total customers
  - Total bookings (lifetime, monthly)
  - Total revenue (lifetime, monthly)
  - Total expenses
  - Storage used
  - Last login
  - Account age
- Add tenant activity timeline:
  - Registration
  - Subscription changes
  - Package upgrades/downgrades
  - Theme purchases
  - Module usage
- Create real-time monitoring dashboard:
  - Live bookings across all tenants
  - Live sales
  - Active users
  - System health
- Add tenant analytics and comparison

**Deliverables:**
- Tenant blueprint system
- Activity timeline
- Real-time monitoring

---

### Task 15.3: Tenant Moderation & Control
**Prompt:**
Implement tenant moderation features:
- Create tenant blocking interface:
  - Block tenant with reason
  - Unblock tenant
  - Block history
  - Notification to tenant
- Implement service/product blocking:
  - View all tenant services
  - Block inappropriate services
  - View all tenant products
  - Block products
  - Block reason and notes
- Create compliance dashboard:
  - Flagged content
  - Reported tenants
  - Suspended accounts
  - Content moderation queue
- Add tenant warning system
- Implement terms violation tracking
- Create appeal process workflow

**Deliverables:**
- Tenant blocking system
- Content moderation
- Compliance tools

---

### Task 15.4: SaaS Configuration & Settings
**Prompt:**
Create super admin configuration panel:
- Create settings management for:
  - Platform name and branding
  - Contact information
  - SMTP email configuration
  - SMS gateway configuration
  - Payment gateway settings (Stripe keys, etc.)
  - Currency settings
  - Tax settings
  - Storage settings
  - Backup settings
- Implement feature flags:
  - Enable/disable specific features platform-wide
  - Beta feature access
  - Maintenance mode
- Create API keys management
- Add integration settings (third-party services)
- Implement platform-wide announcements
- Create legal pages management (Terms, Privacy Policy)

**Deliverables:**
- Platform configuration panel
- Feature flags system
- Integration settings

---

### Task 15.5: Enterprise Multi-Branch Management System
**Prompt:**
Create comprehensive multi-branch management system for Business/Enterprise accounts:
- Create enterprise dashboard accessible only to tenant_group owners showing:
  - Overview of all branches with key metrics
  - Real-time monitoring across all branches:
    - Today's total bookings across all branches
    - Today's total revenue across all branches
    - Total expenses across all branches
    - Active staff count across all branches
    - Total customers across all branches
  - Branch comparison table with columns:
    - Branch name and location
    - Today's revenue
    - Monthly revenue
    - Total bookings
    - Staff count
    - Customer count
    - Status (active/inactive)
  - Consolidated revenue chart (all branches combined)
  - Branch-wise revenue comparison chart
  - Top performing branches leaderboard
  - Low performing branches alerts
- Implement branch switching functionality:
  - Branch selector dropdown in dashboard header
  - Switch context to view any branch's full dashboard
  - When branch is selected, dashboard shows complete snapshot of that branch:
    - Branch-specific sales data (daily, weekly, monthly)
    - Branch-specific profit and loss metrics
    - Branch-specific expenses and revenue
    - Branch-specific customer count and bookings
    - Branch-specific staff performance
    - All other branch-level KPIs and analytics
  - Access all features of selected branch
  - Breadcrumb showing current branch
  - Quick switch between branches
- Add branch comparison and analytics:
  - Side-by-side branch comparison tool
  - Compare multiple branches across key metrics:
    - Revenue comparison
    - Profit comparison
    - Sales performance comparison
    - Customer acquisition comparison
    - Staff productivity comparison
  - Visual charts showing which branch generates more profits
  - Ranking system to identify top and bottom performing branches
  - Trend analysis to track branch performance over time
  - Export comparison reports
- Create branch management interface:
  - Add new branch (creates new tenant linked to group)
  - Edit branch details
  - Activate/deactivate branch
  - Delete branch (with confirmation and data handling)
  - Assign branch manager
  - Set branch-specific permissions
- Implement consolidated reporting:
  - Combined financial reports across all branches
  - Branch-wise breakdown reports
  - Inter-branch comparison reports
  - Consolidated P&L statement
  - Export consolidated reports
- Add enterprise-specific features:
  - Centralized staff management (view all staff across branches)
  - Option to transfer staff between branches
  - Centralized customer database (customers can book at any branch)
  - Centralized product inventory (optional inter-branch transfers)
  - Group-wide promotions and offers
  - Bulk actions across branches
  - Theme management overview:
    - Show active business theme for main domain
    - Show theme for each branch
    - Quick links to theme customization
    - Visual preview of all active themes
- Create access control:
  - Enterprise owner has full access to all branches
  - Branch managers only access their assigned branch
  - Option to grant specific users multi-branch access
- Implement branch performance alerts:
  - Revenue drop alerts
  - Unusual expense alerts
  - Low booking alerts
  - Staff shortage alerts

**Deliverables:**
- Enterprise dashboard with multi-branch overview
- Branch switching functionality
- Branch management interface
- Consolidated reporting system
- Inter-branch staff and customer management
- Performance monitoring and alerts

---

## Phase 16: Communication & Notifications

### Task 16.1: Email System & Templates
**Prompt:**
Create comprehensive email notification system:
- Create `email_templates` table: id, name, slug, subject, body, variables_json, is_active, created_at, updated_at
- Create `email_logs` table: id, recipient_email, template_slug, subject, body, status (sent/failed), sent_at, created_at
- Design email templates for:
  - Welcome email (new customer/tenant)
  - Booking confirmation
  - Booking reminder
  - Booking cancellation
  - Payment confirmation
  - Invoice
  - Subscription renewal reminder
  - Subscription expired
  - Password reset
  - Staff invitation
- Create template editor with:
  - HTML editor
  - Variable insertion
  - Preview functionality
  - Test email send
- Implement email queuing for performance
- Add email logs and delivery tracking

**Deliverables:**
- Email template system
- Template editor
- Email logging

---

### Task 16.2: SMS Notification System
**Prompt:**
Integrate SMS notification system:
- Integrate SMS gateway (Twilio/similar)
- Create `sms_templates` table: id, name, slug, message, variables_json, is_active, created_at
- Create `sms_logs` table: id, recipient_phone, template_slug, message, status, sent_at, created_at
- Implement SMS templates for:
  - Booking confirmation
  - Booking reminder (24h and 2h before)
  - OTP verification
  - Payment confirmation
  - Subscription expiry
- Create SMS template editor
- Add SMS delivery tracking
- Implement SMS balance monitoring
- Add per-tenant SMS quota

**Deliverables:**
- SMS integration
- SMS templates
- Delivery tracking

---

### Task 16.3: In-App Notifications
**Prompt:**
Create in-app notification system:
- Create `notifications` table: id, user_id, tenant_id, type, title, message, action_url, is_read, read_at, created_at
- Implement real-time notifications using:
  - Livewire polling or
  - Laravel WebSockets or
  - Pusher integration
- Create notification bell icon with:
  - Unread count badge
  - Notification dropdown
  - Mark as read
  - Mark all as read
  - Delete notification
- Implement notification types:
  - Booking notifications
  - Payment notifications
  - System alerts
  - Promotional messages
- Add notification preferences:
  - Enable/disable specific notification types
  - Choose delivery method (email/SMS/in-app)
- Create notification center page

**Deliverables:**
- In-app notification system
- Real-time updates
- Notification preferences

---

### Task 16.4: Promotional Email Campaigns
**Prompt:**
Create email marketing and campaign system:
- Create `email_campaigns` table: id, tenant_id, name, subject, content, recipient_type (all/segment), scheduled_at, sent_at, status, created_at
- Create `campaign_recipients` table: id, campaign_id, recipient_email, status (pending/sent/failed/opened/clicked), created_at
- Create campaign builder:
  - Rich text editor
  - Template selection
  - Recipient selection (all customers, segment, custom list)
  - Schedule sending
  - Preview
- Implement audience segmentation:
  - By visit frequency
  - By spending
  - By last visit date
  - By location
- Add campaign analytics:
  - Sent count
  - Open rate
  - Click rate
  - Conversion rate
- Implement unsubscribe management
- Create campaign history and reports

**Deliverables:**
- Email campaign system
- Audience segmentation
- Campaign analytics

---

## Phase 17: Audit Logs & Activity Tracking

### Task 17.1: Audit Log System
**Prompt:**
Implement comprehensive audit logging:
- Create `audit_logs` table: id, tenant_id, user_id, action, model_type, model_id, old_values, new_values, ip_address, user_agent, created_at
- Implement automatic logging for:
  - User login/logout
  - Data creation (services, products, bookings, etc.)
  - Data updates (with old and new values)
  - Data deletion
  - Permission changes
  - Role assignments
  - Payment transactions
  - Subscription changes
  - Settings modifications
- Create audit log viewer with filters:
  - Date range
  - User
  - Action type
  - Model type
- Add audit trail in entity detail pages
- Implement log retention policy
- Create audit reports for compliance

**Deliverables:**
- Audit logging system
- Comprehensive activity tracking
- Audit log viewer

---

### Task 17.2: Activity Timeline
**Prompt:**
Create activity timeline and history:
- Create activity feed showing:
  - Recent bookings
  - Recent payments
  - Staff activities
  - Customer visits
  - System events
- Implement entity-specific timelines:
  - Customer timeline (all interactions)
  - Booking timeline (status changes)
  - Invoice timeline (payments, refunds)
  - Subscription timeline (changes)
- Add activity filtering and search
- Create activity widgets for dashboard
- Implement activity export

**Deliverables:**
- Activity timeline system
- Entity-specific histories
- Activity widgets

---

## Phase 18: Advanced Features

### Task 18.1: Multi-Language Support (i18n)
**Prompt:**
Implement internationalization:
- Set up Laravel localization
- Create language switcher
- Create translation files for:
  - English (default)
  - Spanish
  - French
  - Arabic (RTL support)
- Translate all UI elements
- Create language management panel for super admin
- Allow tenants to select default language
- Store language preference in session
- Implement RTL layout support for Arabic
- Make all email templates translatable

**Deliverables:**
- Multi-language support
- Language switcher
- Translation management

---

### Task 18.2: Multi-Currency Support
**Prompt:**
Implement multi-currency functionality:
- Create `currencies` table: id, code, symbol, name, exchange_rate, is_active, created_at
- Allow super admin to configure supported currencies
- Let tenants select their operating currency
- Implement currency conversion in reports
- Display prices in tenant's currency
- Support currency symbols in invoices and receipts
- Create exchange rate management
- Add automatic exchange rate updates (optional)

**Deliverables:**
- Multi-currency support
- Currency selection
- Exchange rate management

---

### Task 18.3: Advanced Search & Filters
**Prompt:**
Implement global search and advanced filtering:
- Create global search functionality searching across:
  - Customers
  - Bookings
  - Invoices
  - Products
  - Services
  - Staff
- Implement search with autocomplete
- Add advanced filter builder:
  - Multiple conditions
  - AND/OR logic
  - Date ranges
  - Numeric ranges
  - Multi-select options
- Create saved filters functionality
- Implement search history
- Add keyboard shortcuts for search
- Optimize search performance with indexes

**Deliverables:**
- Global search system
- Advanced filter builder
- Search optimization

---

### Task 18.4: Data Import/Export Tools
**Prompt:**
Create comprehensive import/export tools:
- Implement CSV import for:
  - Customers
  - Products
  - Services
  - Staff
- Create import wizard:
  - File upload
  - Column mapping
  - Validation
  - Preview
  - Import with progress
- Implement export functionality:
  - CSV export
  - Excel export
  - PDF export
  - JSON export
- Add bulk operations:
  - Bulk update
  - Bulk delete
  - Bulk status change
- Create import/export history
- Add error handling and reporting

**Deliverables:**
- Import/export tools
- Bulk operations
- Import wizard

---

### Task 18.5: API Development
**Prompt:**
Create RESTful API for external integrations:
- Set up Laravel Sanctum for API authentication
- Create API routes for:
  - Bookings (create, read, update, cancel)
  - Customers (read, create)
  - Services (read)
  - Availability (check)
  - Invoices (read)
- Implement API versioning (v1)
- Create API documentation using:
  - Scribe or
  - L5-Swagger
- Add rate limiting
- Implement API key management for tenants
- Create API usage dashboard
- Add webhook support for events
- Return standardized JSON responses

**Deliverables:**
- RESTful API
- API documentation
- API authentication

---

### Task 18.6: Backup & Recovery System
**Prompt:**
Implement automated backup and recovery:
- Create automated database backups:
  - Daily backups
  - Weekly backups
  - Monthly backups
- Store backups on:
  - Local storage
  - Cloud storage (S3/Digital Ocean Spaces)
- Implement backup rotation policy
- Create manual backup trigger
- Add restore functionality
- Implement backup encryption
- Create backup monitoring and alerts
- Add backup verification
- Show backup status in super admin panel

**Deliverables:**
- Automated backup system
- Restore functionality
- Backup monitoring

---

## Phase 19: Performance & Optimization

### Task 19.1: Database Optimization
**Prompt:**
Optimize database performance:
- Analyze and add missing indexes:
  - Foreign keys
  - Frequently queried columns
  - Composite indexes for multi-column queries
- Implement database query optimization:
  - Eager loading to prevent N+1 queries
  - Query caching
  - Use DB::raw for complex queries
- Create database indexes for:
  - tenant_id on all tenant-scoped tables
  - status columns
  - date columns frequently filtered
  - email and phone for searches
- Implement soft deletes where appropriate
- Add database maintenance scripts
- Create slow query logging
- Generate database optimization report

**Deliverables:**
- Optimized database indexes
- Query optimization
- Performance monitoring

---

### Task 19.2: Caching Strategy
**Prompt:**
Implement comprehensive caching:
- Set up Redis for caching
- Implement caching for:
  - User permissions (cache per user per tenant)
  - Tenant configuration
  - Package modules
  - Service listings
  - Product catalog
  - Availability slots (short TTL)
  - Reports (longer TTL)
- Create cache warming strategies
- Implement cache invalidation:
  - On data update
  - On permission changes
  - On configuration changes
- Add cache management panel
- Implement cache tagging for easy invalidation
- Create cache hit/miss monitoring
- Add cache clearing commands

**Deliverables:**
- Redis caching implementation
- Cache invalidation logic
- Cache monitoring

---

### Task 19.3: Queue & Job Management
**Prompt:**
Implement queue system for heavy tasks:
- Set up Redis for queues
- Move heavy operations to queued jobs:
  - Email sending
  - SMS sending
  - Report generation
  - Data export
  - Image processing
  - Backup creation
- Create job classes for:
  - SendBookingConfirmation
  - SendBookingReminder
  - ProcessSubscriptionExpiration
  - GenerateRevenueReport
  - SendCampaignEmails
- Implement job monitoring:
  - Queue size
  - Failed jobs
  - Job processing time
- Create failed jobs retry mechanism
- Add queue worker monitoring
- Implement job batching for bulk operations
- Create job history logging

**Deliverables:**
- Queue system implementation
- Background job processing
- Job monitoring

---

### Task 19.4: Asset Optimization
**Prompt:**
Optimize frontend assets and performance:
- Implement Vite asset bundling optimization:
  - Code splitting
  - Tree shaking
  - Minification
- Optimize images:
  - Lazy loading
  - Responsive images
  - WebP format conversion
  - Image compression
- Implement CDN integration for static assets
- Add browser caching headers
- Optimize Tailwind CSS:
  - Purge unused CSS
  - Minimize final bundle
- Implement CSS/JS versioning for cache busting
- Add performance monitoring (Google Lighthouse)
- Create asset preloading for critical resources

**Deliverables:**
- Optimized asset delivery
- Image optimization
- CDN integration

---

### Task 19.5: Load Testing & Scaling Preparation
**Prompt:**
Prepare application for scale:
- Implement load testing using:
  - Apache JMeter or
  - Laravel Dusk for browser testing
  - k6 for API testing
- Test critical paths:
  - User registration
  - Booking flow
  - POS transactions
  - Report generation
- Identify bottlenecks
- Implement horizontal scaling preparation:
  - Stateless application
  - Session storage in Redis
  - File storage on S3
- Create database read replica support (future)
- Implement application monitoring:
  - Error tracking (Sentry)
  - Performance monitoring
  - Uptime monitoring
- Create performance benchmarks
- Document scaling procedures

**Deliverables:**
- Load testing suite
- Scaling documentation
- Performance monitoring

---

## Phase 20: Security & Compliance

### Task 20.1: Security Hardening
**Prompt:**
Implement security best practices:
- Implement input validation and sanitization:
  - XSS prevention
  - SQL injection prevention
  - CSRF protection (Laravel default)
- Add rate limiting:
  - Login attempts
  - API requests
  - Password reset
  - Booking submissions
- Implement security headers:
  - Content-Security-Policy
  - X-Frame-Options
  - X-Content-Type-Options
  - Strict-Transport-Security
- Add two-factor authentication (2FA):
  - Email-based 2FA
  - SMS-based 2FA
  - Authenticator app support
- Implement IP whitelisting for super admin
- Add session security:
  - Session timeout
  - Concurrent session limiting
  - Session hijacking prevention
- Create security audit logging
- Implement file upload security (type validation, virus scanning)

**Deliverables:**
- Security hardening
- 2FA implementation
- Security logging

---

### Task 20.2: Data Privacy & GDPR Compliance
**Prompt:**
Implement data privacy and GDPR compliance:
- Create privacy policy and terms of service pages
- Implement cookie consent banner
- Add data export functionality (user data download)
- Implement data deletion:
  - Account deletion request
  - Data anonymization
  - Right to be forgotten
- Create data retention policies
- Add consent management:
  - Marketing consent
  - Analytics consent
  - Data sharing consent
- Implement data encryption:
  - Sensitive data encryption at rest
  - Encryption in transit (HTTPS)
- Create data processing agreements
- Add GDPR-compliant data handling in:
  - Customer data
  - Staff data
  - Transaction data
- Implement data breach notification system

**Deliverables:**
- GDPR compliance features
- Data privacy tools
- Consent management

---

### Task 20.3: Access Control & IP Restrictions
**Prompt:**
Implement advanced access control:
- Create IP whitelist/blacklist system:
  - Super admin IP whitelist
  - Tenant-level IP restrictions
  - Automatic IP blocking on suspicious activity
- Implement geo-blocking:
  - Block/allow specific countries
  - Configurable per tenant
- Add device fingerprinting
- Create login anomaly detection:
  - Unusual location
  - Unusual time
  - Unusual device
- Send security alerts on:
  - New device login
  - Suspicious activity
  - Failed login attempts
- Implement account lockout policies
- Create security dashboard showing:
  - Active sessions
  - Login history
  - Blocked IPs
  - Security events

**Deliverables:**
- IP restriction system
- Anomaly detection
- Security dashboard

---

## Phase 21: Mobile Responsiveness & PWA

### Task 21.1: Mobile-First Responsive Design
**Prompt:**
Ensure all interfaces are fully responsive:
- Review and optimize all pages for mobile:
  - Dashboard
  - POS interface
  - Booking calendar
  - Forms
  - Tables
  - Reports
- Implement mobile-specific navigation:
  - Hamburger menu
  - Bottom navigation (mobile)
  - Collapsible sidebar
- Optimize touch interactions:
  - Touch-friendly buttons
  - Swipe gestures
  - Pull to refresh
- Test on multiple devices:
  - iOS (Safari)
  - Android (Chrome)
  - Tablets
- Implement responsive images
- Optimize mobile performance
- Create mobile-specific layouts where needed

**Deliverables:**
- Fully responsive UI
- Mobile-optimized navigation
- Cross-device compatibility

---

### Task 21.2: Progressive Web App (PWA)
**Prompt:**
Convert application to PWA:
- Create manifest.json with:
  - App name
  - Icons (multiple sizes)
  - Theme colors
  - Display mode
- Implement service worker for:
  - Offline functionality
  - Cache static assets
  - Background sync
- Add install prompt
- Create offline fallback pages
- Implement push notifications:
  - Booking reminders
  - Payment confirmations
  - System alerts
- Add home screen installation
- Create splash screen
- Implement app update notifications
- Test PWA on multiple devices

**Deliverables:**
- PWA functionality
- Offline support
- Push notifications

---

## Phase 22: Testing & Quality Assurance

### Task 22.1: Unit Testing
**Prompt:**
Create comprehensive unit tests:
- Set up PHPUnit testing
- Write tests for:
  - Permission resolution logic
  - Subscription management
  - Availability engine
  - Pricing calculations
  - Commission calculations
  - Discount application
- Test models:
  - Relationships
  - Scopes
  - Mutators/Accessors
- Test services:
  - TenantContext
  - ModuleManager
  - PermissionResolver
  - SubscriptionManager
- Aim for 80%+ code coverage
- Create test database
- Implement database seeding for tests
- Add tests to CI/CD pipeline

**Deliverables:**
- Unit test suite
- High code coverage
- Automated testing

---

### Task 22.2: Feature Testing
**Prompt:**
Create feature and integration tests:
- Write feature tests for:
  - Authentication flows
  - Booking creation flow
  - POS transaction flow
  - Payment processing
  - Subscription lifecycle
  - Theme switching
  - Permission checking
- Test API endpoints:
  - Request validation
  - Response format
  - Authentication
  - Error handling
- Test Livewire components:
  - Component rendering
  - User interactions
  - Form submissions
  - Real-time updates
- Test multi-tenant isolation
- Implement browser testing with Laravel Dusk
- Create test scenarios for edge cases

**Deliverables:**
- Feature test suite
- Integration tests
- Browser tests

---

### Task 22.3: Manual QA & UAT
**Prompt:**
Conduct manual QA and user acceptance testing:
- Create test cases for:
  - All user flows
  - All modules
  - All user roles
- Perform cross-browser testing:
  - Chrome
  - Firefox
  - Safari
  - Edge
- Test on multiple devices:
  - Desktop
  - Tablet
  - Mobile (iOS & Android)
- Create UAT checklist:
  - Functionality testing
  - Usability testing
  - Performance testing
  - Security testing
- Document bugs and issues
- Create bug tracking system
- Perform regression testing after fixes
- Get feedback from beta users

**Deliverables:**
- QA test cases
- Bug reports
- UAT sign-off

---

## Phase 23: Documentation & Training

### Task 23.1: User Documentation
**Prompt:**
Create comprehensive user documentation:
- Create user guides for:
  - Getting started
  - Account setup
  - Subscription management
  - Service management
  - Product management
  - Staff management
  - Booking management
  - POS usage
  - Report generation
  - Theme customization
- Create video tutorials for:
  - Platform walkthrough
  - Common tasks
  - Troubleshooting
- Create FAQ section
- Add help tooltips in application
- Create printable quick reference guides
- Implement in-app help system
- Create searchable knowledge base

**Deliverables:**
- User documentation
- Video tutorials
- FAQ and knowledge base

---

### Task 23.2: Admin Documentation
**Prompt:**
Create super admin documentation:
- Document super admin features:
  - Tenant management
  - Package creation
  - Theme management
  - Payment approvals
  - Monitoring and reporting
  - System configuration
- Create troubleshooting guide
- Document common scenarios and solutions
- Create admin video tutorials
- Document security procedures
- Create escalation procedures
- Document backup and recovery procedures

**Deliverables:**
- Admin documentation
- Troubleshooting guides
- Admin training materials

---

### Task 23.3: Developer Documentation
**Prompt:**
Create technical documentation for developers:
- Document system architecture:
  - Multi-tenant architecture
  - Module system
  - Permission system
  - Theme engine
- Create API documentation
- Document database schema with ER diagrams
- Create code documentation:
  - Key classes and services
  - Important methods
  - Design patterns used
- Document deployment process:
  - Server requirements
  - Installation steps
  - Configuration
  - Environment setup
- Create contribution guidelines
- Document coding standards
- Create README.md with setup instructions
- Document theme development process

**Deliverables:**
- Technical documentation
- API docs
- Deployment guide

---

## Phase 24: Deployment & Launch

### Task 24.1: Server Setup & Configuration
**Prompt:**
Set up production server environment:
- Configure production server:
  - Ubuntu/Debian server
  - Nginx web server
  - PHP 8.2+ with required extensions
  - MySQL 8.0+
  - Redis for caching and queues
  - SSL certificate (Let's Encrypt)
- Configure environment:
  - Production .env file
  - Database credentials
  - Mail configuration
  - Payment gateway keys
  - Storage configuration
- Set up queue workers as system service
- Configure scheduled tasks (cron)
- Set up firewall
- Configure log rotation
- Set up monitoring tools
- Create deployment script
- Configure automatic backups

**Deliverables:**
- Production server configured
- Deployment automation
- Server monitoring

---

### Task 24.2: Domain & DNS Configuration
**Prompt:**
Configure domains and DNS:
- Set up main SaaS domain
- Configure wildcard DNS for subdomains (if used)
- Set up email DNS records (SPF, DKIM, DMARC)
- Configure SSL for main domain
- Test custom domain integration
- Create DNS configuration guide for tenants
- Set up CDN (Cloudflare/AWS CloudFront)
- Configure DNS-based DDoS protection
- Test domain resolution

**Deliverables:**
- Domain configuration
- SSL setup
- CDN integration

---

### Task 24.3: Production Deployment
**Prompt:**
Deploy application to production:
- Run final tests on staging environment
- Create deployment checklist
- Deploy application:
  - Git clone/pull latest code
  - Run composer install --optimize-autoloader --no-dev
  - Run npm install && npm run build
  - Run database migrations
  - Run database seeders (if first time)
  - Clear and optimize caches
  - Set permissions
- Test all critical features:
  - Authentication
  - Booking flow
  - Payment processing
  - Email delivery
  - SMS delivery
- Monitor error logs
- Set up application monitoring
- Create rollback plan
- Document deployment process

**Deliverables:**
- Production deployment
- Post-deployment testing
- Monitoring setup

---

### Task 24.4: Initial Data & Configuration
**Prompt:**
Set up initial platform data:
- Create super admin account
- Seed system permissions
- Seed default modules
- Create default packages (Free, Gold, Platinum)
- Set up default email templates
- Set up default SMS templates
- Configure payment gateways
- Set up default theme
- Create sample tenant (for demo)
- Configure platform settings
- Set up support email
- Create platform branding

**Deliverables:**
- Initial data seeded
- Platform configured
- Demo tenant created

---

### Task 24.5: Launch Checklist & Go-Live
**Prompt:**
Final pre-launch checks and go-live:
- Complete pre-launch checklist:
  - All features tested
  - All documentation complete
  - All bugs fixed
  - Performance optimized
  - Security hardened
  - Backups configured
  - Monitoring active
  - Support system ready
  - Legal pages live
  - Payment gateways tested
- Create launch announcement
- Enable user registrations
- Monitor system closely
- Prepare for support requests
- Create incident response plan
- Set up status page
- Plan marketing launch
- Celebrate launch! 🎉

**Deliverables:**
- Production launch
- Monitoring active
- Support ready

---

## Phase 25: Post-Launch & Continuous Improvement

### Task 25.1: User Feedback & Analytics
**Prompt:**
Implement feedback collection and analytics:
- Set up Google Analytics
- Implement event tracking:
  - User registrations
  - Bookings created
  - Payments completed
  - Feature usage
- Create feedback collection system:
  - In-app feedback form
  - Feature request submission
  - Bug reporting
- Set up user satisfaction surveys
- Implement NPS (Net Promoter Score)
- Create analytics dashboard
- Monitor user behavior
- Identify drop-off points
- Create improvement roadmap based on data

**Deliverables:**
- Analytics implementation
- Feedback system
- Data-driven insights

---

### Task 25.2: Bug Fixes & Maintenance
**Prompt:**
Establish ongoing maintenance process:
- Set up bug tracking system (Jira/Linear/GitHub Issues)
- Create bug triage process
- Establish severity levels (critical/high/medium/low)
- Create maintenance schedule:
  - Weekly bug fixes
  - Monthly updates
  - Quarterly feature releases
- Monitor error logs daily
- Address critical bugs within 24 hours
- Create bug fix deployment process
- Maintain changelog
- Communicate updates to users

**Deliverables:**
- Bug tracking system
- Maintenance schedule
- Update process

---

### Task 25.3: Feature Enhancements
**Prompt:**
Plan and implement continuous improvements:
- Prioritize feature requests from users
- Create feature development roadmap
- Implement high-priority features:
  - Customer app (mobile)
  - Advanced analytics
  - AI-powered recommendations
  - Inventory forecasting
  - Advanced scheduling
  - Multi-location support
  - Integration marketplace
- A/B test new features
- Gather feedback on new features
- Iterate based on usage data
- Maintain backward compatibility

**Deliverables:**
- Feature roadmap
- New feature releases
- Continuous improvement

---

## Appendix: Additional Considerations

### AI Integration (Future Enhancement)
**Potential AI Features:**
- Chatbot for customer support
- Smart booking recommendations
- Demand forecasting
- Dynamic pricing suggestions
- Automated email/SMS content generation
- Customer sentiment analysis
- Image recognition for product search
- Voice-based booking

### Advanced Integrations
**Third-Party Integrations:**
- Social media booking (Facebook, Instagram)
- Google My Business integration
- Calendar sync (Google Calendar, Apple Calendar)
- Accounting software (QuickBooks, Xero)
- Marketing tools (Mailchimp, HubSpot)
- Video consultation tools (Zoom, Google Meet)
- Inventory suppliers API
- POS hardware integration

### Scaling Considerations
**Future Scalability:**
- Microservices architecture migration
- Database sharding
- Multi-region deployment
- Read replicas for reporting
- Elasticsearch for advanced search
- Message queue (RabbitMQ/Kafka) for event-driven architecture
- Container orchestration (Kubernetes)
- Auto-scaling infrastructure

---

## Development Best Practices

### Code Standards
- Follow PSR-12 coding standards
- Use meaningful variable and method names
- Write self-documenting code
- Add comments for complex logic
- Keep methods small and focused (Single Responsibility)
- Use dependency injection
- Follow SOLID principles

### Git Workflow
- Use feature branches
- Write meaningful commit messages
- Create pull requests for review
- Maintain clean commit history
- Tag releases
- Use semantic versioning

### Database Practices
- Always use migrations
- Never edit migrations after deployment
- Use seeders for test data
- Create database backups before migrations
- Use transactions for complex operations
- Optimize queries before deployment

### Security Practices
- Never commit sensitive data
- Use environment variables
- Validate all inputs
- Sanitize all outputs
- Use parameterized queries
- Implement proper authentication
- Follow least privilege principle
- Regular security audits

---

## Conclusion

This comprehensive prompt document covers the entire development lifecycle of the SalonHub SaaS platform, from initial setup to post-launch maintenance. Each task is designed to be actionable and can be executed sequentially or assigned to different developers.

**Total Estimated Tasks:** 200+ individual tasks organized into 25 phases

**Recommended Team Structure:**
- Backend Developers (Laravel): 2-3
- Frontend Developers (Livewire/Tailwind): 1-2  
- UI/UX Designer: 1
- QA Engineer: 1
- DevOps Engineer: 1
- Project Manager: 1

**Estimated Timeline:**
- Phase 1-5 (Foundation): 4-6 weeks
- Phase 6-14 (Core Features): 12-16 weeks
- Phase 15-18 (Advanced Features): 6-8 weeks
- Phase 19-21 (Optimization & Mobile): 4-6 weeks
- Phase 22-24 (Testing & Launch): 4-6 weeks
- **Total: 30-42 weeks (7-10 months)**

This is an enterprise-grade SaaS platform. Take time to build it right, test thoroughly, and launch confidently.

Good luck with your build! 🚀
