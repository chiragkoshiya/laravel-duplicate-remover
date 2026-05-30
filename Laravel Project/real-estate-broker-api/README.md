# 🏢 Real Estate Broker API

> A production-grade Laravel REST API backend for a CRM-style Broker Management System — featuring dynamic modules, role-based permissions, inquiry management, follow-ups, tasks, reminders, activity logs, and real-time notifications.

---

## 🔍 Overview

**Real Estate Broker API** is a comprehensive API backend built with **Laravel 11** for managing broker operations in the real estate / property domain. It provides a fully modular CRM foundation with dynamic form builders, multi-role access control, and automated reminder pipelines.

The system is designed to be multi-organization, API-first, and highly extensible — making it suitable for SaaS broker platforms.

---

## ✨ Features

### 🔐 Authentication & Security
- Token-based authentication via **Laravel Sanctum**
- Multi-middleware API access control (`CheckAPIAccess`, `ValidateOrganization`, `ValidateUserToken`)
- Role-based access control with granular **Profile Permissions**

### 👥 User & Organization Management
- Multi-organization support with organization preferences
- User profiles with role assignments
- Permission matrix per profile

### 📋 Dynamic Module System
- Fully configurable form modules with **Form Sections** and **Form Fields**
- Field types via `FieldTypeEnum` (text, dropdown, date, boolean, etc.)
- Module tags, views, checkpoints, and attachments
- Module-level import/export (CSV/Excel) with job queues

### 📌 Inquiry / Lead Management
- Full inquiry lifecycle management
- Custom fields per inquiry module
- Bulk import/export via background jobs
- Activity log for every inquiry action

### 📅 Follow-Up System
- Follow-up scheduling per inquiry/lead
- **Three reminder types** — Main, Pre-Reminder, Common
- `ReminderRepeatCycleEnum` for recurring reminders
- Email notifications via `FollowUpReminderMail`

### ✅ Task Management
- Task creation and assignment
- Task reminders with configurable timing
- Task export/import via background jobs
- Email notifications via `TaskReminderMail`

### 🔔 Notifications
- In-app notifications (database-driven)
- Global broadcast notifications
- Email notifications via Laravel Mail
- Real-time events via `GlobalNotificationEvent`
- Notification channels: Email, In-App, Push (`NotificationChannelEnum`)

### 📊 Activity Log
- Complete audit trail for all entities
- Batch UUID tracking for grouped operations
- Custom field logging support

### 📤 Import / Export
- Background job-based import/export for Inquiries and Tasks
- Export completion email notifications
- Import action tracking via `ImportActionPerformEnum`

### ⚙️ Settings & Configuration
- Organization preferences management
- System defaults and selection value configs
- Subscription limit validation service
- Cache service for performance

### 🪝 Webhooks & Integrations
- Webhook controller for external integrations
- Subscription history tracking

---

## 🛠️ Technology Stack

| Layer | Technology |
|-------|-----------|
| Language | PHP 8.2+ |
| Framework | Laravel 11 |
| Authentication | Laravel Sanctum (Token-based) |
| Database | MySQL / PostgreSQL |
| Queue | Laravel Queue (Jobs) |
| Cache | Laravel Cache (Redis / File) |
| Mail | Laravel Mail (SMTP) |
| Real-time | Laravel Reverb / Broadcasting |
| Frontend Assets | Vite |
| Testing | PHPUnit |
| Code Quality | Laravel Pint |
| Package Manager | Composer |

---

## 📁 Project Structure

```
real-estate-broker-api/
├── app/
│   ├── Console/
│   │   └── Commands/               # Artisan commands
│   │       ├── FireFollowUpReminders.php
│   │       ├── FireTaskReminders.php
│   │       ├── ConvertCityFieldCommand.php
│   │       └── ...
│   ├── Enums/                      # PHP Enums
│   │   ├── FieldTypeEnum.php
│   │   ├── FormType.php
│   │   ├── NotificationChannelEnum.php
│   │   ├── ReminderRepeatCycleEnum.php
│   │   └── ...
│   ├── Events/
│   │   └── GlobalNotificationEvent.php
│   ├── Helpers/
│   │   ├── CommonHelpers.php
│   │   └── ProjectHelpers.php
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Auth/
│   │   │   │   ├── AuthController.php
│   │   │   │   └── UserController.php
│   │   │   ├── API/
│   │   │   │   ├── GlobalNotificationController.php
│   │   │   │   └── TaskController.php
│   │   │   ├── Api/Common/
│   │   │   │   └── CommonController.php
│   │   │   ├── DashboardController.php
│   │   │   ├── FollowUpController.php
│   │   │   ├── FormFieldController.php
│   │   │   ├── InquiryController.php
│   │   │   ├── ModuleController.php
│   │   │   ├── NotificationController.php
│   │   │   ├── OrganizationController.php
│   │   │   ├── PermissionController.php
│   │   │   ├── ProfileController.php
│   │   │   ├── RoleController.php
│   │   │   ├── WebhookController.php
│   │   │   └── ...
│   │   └── Middleware/
│   │       ├── CheckAPIAccessMiddleware.php
│   │       ├── ValidateOrganizationMiddleware.php
│   │       └── ValidateUserTokenMiddleware.php
│   ├── Jobs/
│   │   ├── ExportInquiryJob.php
│   │   ├── ExportTaskJob.php
│   │   ├── ImportInquiryJob.php
│   │   └── ImportTaskJob.php
│   ├── Mail/
│   │   ├── ExportCompletedMail.php
│   │   ├── FollowUpReminderMail.php
│   │   └── TaskReminderMail.php
│   ├── Models/
│   │   ├── User.php
│   │   ├── Role.php
│   │   ├── Permission.php
│   │   ├── Profile.php
│   │   ├── ProfilePermission.php
│   │   ├── Module.php
│   │   ├── Inquiry.php
│   │   ├── FollowUp.php
│   │   ├── FollowUpReminder.php
│   │   ├── Task.php
│   │   ├── TaskReminder.php
│   │   ├── Notification.php
│   │   ├── GlobalNotification.php
│   │   ├── Activity.php
│   │   └── ...
│   ├── Providers/
│   │   └── AppServiceProvider.php
│   └── Services/
│       ├── CacheService.php
│       └── SubscriptionLimitValidatorService.php
├── config/
│   ├── sanctum.php
│   ├── constants.php
│   ├── system_defaults.php
│   └── ...
├── database/
│   ├── migrations/             # 31 migrations
│   └── seeders/                # Fake data + permission seeders
├── routes/
│   ├── api.php                 # All API routes
│   └── web.php
├── .env.example
├── composer.json
└── phpunit.xml
```

---

## ⚙️ Installation

### Prerequisites

- PHP 8.2+
- Composer
- MySQL 8.0+ or PostgreSQL
- Redis (for queues and cache)
- Node.js & NPM (for Vite assets)

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/chiragkoshiya/real-estate-broker-api.git
cd real-estate-broker-api

# 2. Install PHP dependencies
composer install

# 3. Install Node dependencies
npm install

# 4. Copy environment file
cp .env.example .env

# 5. Generate application key
php artisan key:generate

# 6. Configure your .env (database, mail, etc.)

# 7. Run database migrations
php artisan migrate

# 8. Seed the database
php artisan db:seed

# 9. Build assets
npm run build
```

---

## 🔑 Environment Variables

```env
APP_NAME="Real Estate Broker API"
APP_ENV=production
APP_KEY=
APP_DEBUG=false
APP_URL=https://your-domain.com

# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=real_estate_broker
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password

# Queue
QUEUE_CONNECTION=redis

# Cache
CACHE_DRIVER=redis

# Redis
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

# Mail (SMTP)
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=587
MAIL_USERNAME=your_mail_username
MAIL_PASSWORD=your_mail_password
MAIL_FROM_ADDRESS=no-reply@realestate-broker.com
MAIL_FROM_NAME="${APP_NAME}"

# Sanctum
SANCTUM_STATEFUL_DOMAINS=localhost,your-frontend-domain.com

# Broadcasting (Reverb)
REVERB_APP_ID=
REVERB_APP_KEY=
REVERB_APP_SECRET=
REVERB_HOST=localhost
REVERB_PORT=8080
```

---

## 🗄️ Database Setup

```bash
# Run all migrations
php artisan migrate

# Seed permissions
php artisan db:seed --class=PermissionsSeeder

# Seed fake data (development only)
php artisan db:seed --class=FakeInquiriesDataSeeder
php artisan db:seed --class=FakeModulesSeeder
```

**Database Tables (31 migrations):**

| Table | Purpose |
|-------|---------|
| `users` | System users |
| `roles` | User roles |
| `profiles` | Profile definitions |
| `permissions` | Permission list |
| `profile_permissions` | Role-Permission matrix |
| `modules` | Dynamic CRM modules |
| `form_sections` | Module form sections |
| `form_fields` | Module form fields |
| `inquiries` | Lead/Inquiry records |
| `follow_ups` | Follow-up entries |
| `follow_up_reminders` | Reminder schedules |
| `tasks` | Task records |
| `task_reminders` | Task reminder schedules |
| `notifications` | In-app notifications |
| `global_notifications` | Broadcast notifications |
| `activity_log` | Full audit trail |
| `module_export_logs` | Export job tracking |
| `module_import_logs` | Import job tracking |
| `module_attachments` | File attachments |
| `module_check_points` | Progress checkpoints |
| `module_notes` | Entity notes |
| `module_tags` | Tagging system |
| `module_views` | Saved views |
| `organization_preferences` | Org settings |
| `personal_access_tokens` | Sanctum tokens |

---

## 🚀 Running Locally

```bash
# Start development server
php artisan serve

# Start queue worker (for jobs/emails)
php artisan queue:work

# Fire scheduled reminders manually
php artisan reminders:fire-follow-up
php artisan reminders:fire-task

# Run tests
php artisan test
```

---

## 📡 API Information

**Base URL:** `https://your-domain.com/api`

**Authentication:** Bearer Token (Laravel Sanctum)

```http
Authorization: Bearer {your_token}
```

### Key API Endpoints

| Method | Endpoint | Description |
|--------|---------|-------------|
| `POST` | `/auth/login` | User login |
| `POST` | `/auth/logout` | User logout |
| `GET` | `/dashboard` | Dashboard stats |
| `GET/POST` | `/inquiries` | Inquiry CRUD |
| `GET/POST` | `/follow-ups` | Follow-up CRUD |
| `GET/POST` | `/tasks` | Task CRUD |
| `GET/POST` | `/modules` | Module management |
| `GET/POST` | `/roles` | Role management |
| `GET/POST` | `/permissions` | Permission management |
| `GET/POST` | `/profiles` | Profile management |
| `GET/POST` | `/notifications` | Notifications |
| `GET/POST` | `/organization` | Organization settings |
| `POST` | `/webhook` | Webhook receiver |

---

## 👤 User Roles

| Role | Access Level |
|------|-------------|
| **Administrator** | Full system access |
| **Manager** | Module + team management |
| **Agent/Broker** | Own inquiries & follow-ups |
| **Viewer** | Read-only access |

> Roles are fully configurable via the Profiles & Permissions system.

---

## 🗺️ Future Improvements

- [ ] REST API documentation (Swagger / Postman collection)
- [ ] Frontend dashboard (React / Vue)
- [ ] WhatsApp notification integration
- [ ] Advanced reporting & analytics
- [ ] Multi-language (i18n) support
- [ ] Docker containerization
- [ ] CI/CD pipeline (GitHub Actions)
- [ ] Payment & subscription module

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Chirag Koshiya**
- GitHub: [@chiragkoshiya](https://github.com/chiragkoshiya)
- Email: [koshiyachirag0000@gmail.com](mailto:koshiyachirag0000@gmail.com)

---

> ⭐ Star this repo if it helped you!
