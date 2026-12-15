# E-Learning Platform - System Architecture & Workflow Documentation

Welcome to the comprehensive technical documentation for the **E-Learning Platform (Edureka Clone)** built with Django.

This documentation suite provides a deep dive into the three core tiers of the application:
1. **Frontend Presentation & Interaction Tier**
2. **Backend Application Logic & Processing Tier**
3. **Database Architecture & Data Persistence Tier**

---

## 📑 Documentation Index

| Document | Description |
| :--- | :--- |
| [Frontend Workflow](file:///D:/PROJECT_S/E-learning-Django/docs/frontend_workflow.md) | In-depth breakdown of templates, static assets, dynamic context processors, public portal, student dashboard, and admin UI. |
| [Backend Workflow](file:///D:/PROJECT_S/E-learning-Django/docs/backend_workflow.md) | Request/response lifecycle, middleware stack, URL routing, view controllers, Razorpay gateway, certificate generation engine, and authentication. |
| [Database Workflow & Schema](file:///D:/PROJECT_S/E-learning-Django/docs/database_workflow.md) | Complete Entity-Relationship (ER) diagram, model specifications, relationships, SQLite storage, migrations history, and query lifecycle. |
| [End-to-End Workflows](file:///D:/PROJECT_S/E-learning-Django/docs/end_to_end_workflows.md) | Step-by-step sequence diagrams for user auth, enrollment & checkout, video streaming, certificate issuance, and course administration. |

---

## 🏛️ High-Level System Architecture

The project follows the Django Model-Template-View (MTV) pattern where Django serves both the presentation frontend (HTML templates with Bootstrap 4 & jQuery) and the backend REST/view layer connected to an embedded SQLite database.

```mermaid
graph TB
    subgraph Client["Client Browser"]
        U["End User / Student"]
        A["Administrator"]
    end

    subgraph Presentation["Frontend Presentation Layer"]
        CP["Context Processors<br/>(menu_links, cart_total, ribbon, disc)"]
        T_Core["Core Templates<br/>(Home, Course, Cart, Checkout)"]
        T_User["User Templates<br/>(Dashboard, Profile, Videos, Certificate)"]
        T_Admin["Admin Templates<br/>(CRUD Portals, Metrics, Orders)"]
        Static["Static Assets<br/>(CSS, JS, Fonts, Images)"]
    end

    subgraph Application["Backend Application Logic"]
        MW["Middleware Stack<br/>(Security, Session, Auth, WhiteNoise)"]
        URL["URL Dispatcher<br/>(edureka/urls.py & posts/urls.py)"]
        Views["View Controllers (posts/views.py)<br/>Auth, Storefront, Orders, WebAdmin"]
        Forms["Django Forms & Validation<br/>(posts/forms.py)"]
        Services["External Integrations<br/>Razorpay API & xhtml2pdf Engine"]
    end

    subgraph Data["Persistence & Storage Layer"]
        DB[(SQLite Database<br/>db.sqlite3)]
        Media["Media Storage<br/>(Post Thumbnails, Logos, Certificates)"]
    end

    U -->|HTTP Requests| MW
    A -->|HTTP Requests| MW
    MW --> URL
    URL --> Views
    Views --> Forms
    Views --> DB
    Views --> Services
    Views --> Media
    Views --> CP
    CP --> T_Core
    CP --> T_User
    CP --> T_Admin
    T_Core --> Static
    T_User --> Static
    T_Admin --> Static
    T_Core -->|Rendered HTML| U
    T_User -->|Rendered HTML| U
    T_Admin -->|Rendered HTML| A
```

---

## 💻 Tech Stack Summary

| Component | Technology | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **Framework** | Django | 3.1.4 | Web Framework & ORM |
| **Language** | Python | 3.10 | Application runtime |
| **Database** | SQLite3 | 3.x | Relational database persistence |
| **Frontend Styling** | Bootstrap | 4.x | Responsive styling, grid, modal components |
| **Icons & Fonts** | FontAwesome / Dripicons | Embedded | UI navigation and action icons |
| **Rich Text Editor** | CKEditor (`django-ckeditor`) | 6.3.2 | WYSIWYG editor for course syllabus & blogs |
| **Payment Gateway** | Razorpay SDK (`razorpay`) | 2.0.1 | Payment orders, signatures & verification |
| **PDF Generation** | xhtml2pdf (`xhtml2pdf`) | 0.2.23 | HTML to PDF certificate generation |
| **Slug Generation** | `django-autoslug` | 1.9.9 | Automatic slug generation for SEO URLs |
| **Static Server** | WhiteNoise | 6.12.0 | Static file compression & serving |

---

## 📂 Source Code Directory Mapping

```
E-learning-Django/
├── docs/                             # Comprehensive Architecture Documentation
│   ├── README.md                     # Overview & Index (This file)
│   ├── frontend_workflow.md          # Frontend architecture & templates
│   ├── backend_workflow.md           # Backend lifecycle & business logic
│   ├── database_workflow.md          # DB schema, models & ER diagram
│   └── end_to_end_workflows.md       # Sequence diagrams & operational workflows
└── E-learning-Django-/               # Django Application Source Directory
    ├── manage.py                     # CLI management utility
    ├── db.sqlite3                    # Primary SQLite Database
    ├── edureka/                      # Project Configuration Package
    │   ├── settings.py               # Django settings, apps, middleware
    │   ├── urls.py                   # Master URL routing table
    │   ├── wsgi.py                   # WSGI application entrypoint
    │   └── asgi.py                   # ASGI application entrypoint
    ├── posts/                        # Core Application Package
    │   ├── models.py                 # 22 Data Models
    │   ├── views.py                  # 50+ View functions
    │   ├── urls.py                   # 60+ Route patterns
    │   ├── forms.py                  # ModelForms & Validation
    │   ├── context_processors.py     # Global template context injectors
    │   └── admin.py                  # Django standard admin registrations
    ├── templates/                    # Presentation Templates
    │   ├── core/                     # Public storefront & shopping templates
    │   ├── users/                    # Student portal & certificate templates
    │   └── webadmin/                 # Administrative dashboard templates
    ├── static/                       # Static assets (CSS, JS, Fonts, Images)
    └── media/                        # User-uploaded content (Course banners, Profile pics)
```
