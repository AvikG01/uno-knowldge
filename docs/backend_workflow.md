# Backend Architecture & Workflow

This document provides a comprehensive analysis of the **Backend Application Logic Tier** for the E-Learning Platform. The backend is engineered using Django 3.1.4 on Python 3.10, featuring custom views, middleware processing, service integrations (Razorpay, xhtml2pdf), and robust authorization guards.

---

## ⚙️ 1. Request / Response Lifecycle

Every HTTP request entering the application traverses the standard Django WSGI pipeline:

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client / Browser
    participant WSGI as WSGI Handler (edureka/wsgi.py)
    participant MW as Middleware Pipeline
    participant URL as URL Router (edureka & posts/urls.py)
    participant View as View Controller (posts/views.py)
    participant Form as ModelForms & Validators (posts/forms.py)
    participant ORM as Django ORM & Database (db.sqlite3)
    participant Service as External Services (Razorpay / xhtml2pdf)
    participant Tpl as Template Engine + Context Processors

    Client->>WSGI: HTTP Request (GET/POST/PUT/DELETE)
    WSGI->>MW: Process Request Hooks
    Note over MW: Security -> Session -> Common -> CSRF -> Auth -> Message -> WhiteNoise
    MW->>URL: Route Resolution (Match URL pattern)
    URL->>View: Dispatch to matched view function
    alt Data Mutation (POST)
        View->>Form: Validate request.POST & request.FILES
        Form-->>View: cleaned_data or validation errors
    end
    alt External Processing (Payment / PDF)
        View->>Service: Call Razorpay SDK / Pisa PDF Compiler
        Service-->>View: Order ID / PDF Bytes
    end
    View->>ORM: Query / Update Database Models
    ORM-->>View: QuerySets / Model Instances
    View->>Tpl: Render Template (with Context Processors)
    Tpl-->>View: Compiled HTML String / Binary PDF
    View->>MW: Process Response Hooks
    MW->>WSGI: HTTP Response (Status, Headers, Body)
    WSGI-->>Client: Final HTTP Response
```

---

## 🛡️ 2. Middleware Stack Breakdown

Configured in [`edureka/settings.py`](file:///D:/PROJECT_S/E-learning-Django/E-learning-Django-/edureka/settings.py#L48-L57):

1. **`django.middleware.security.SecurityMiddleware`**: Handles SSL redirects, X-Content-Type-Options, and XSS filtering.
2. **`django.contrib.sessions.middleware.SessionMiddleware`**: Manages user session state via encrypted cookies stored in the database.
3. **`django.middleware.common.CommonMiddleware`**: Handles URL canonicalization (APPEND_SLASH) and user-agent handling.
4. **`django.middleware.csrf.CsrfViewMiddleware`**: Verifies `csrf_token` on unsafe HTTP verbs (`POST`, `PUT`, `DELETE`) to prevent Cross-Site Request Forgery.
5. **`django.contrib.auth.middleware.AuthenticationMiddleware`**: Associates the `request.user` object with the incoming session.
6. **`django.contrib.messages.middleware.MessageMiddleware`**: Enables flash notifications across redirects (`messages.success()`, `messages.error()`).
7. **`django.middleware.clickjacking.XFrameOptionsMiddleware`**: Protects against clickjacking by setting `X-Frame-Options: DENY`.
8. **`whitenoise.middleware.WhiteNoiseMiddleware`**: Serves and compresses static assets (CSS, JS, images) directly from the application server.

---

## 🗺️ 3. URL Dispatcher & Routing Hierarchy

### 3.1 Master URL Configuration ([`edureka/urls.py`](file:///D:/PROJECT_S/E-learning-Django/E-learning-Django-/edureka/urls.py))
- `admin/`: Standard Django Administration console (`django.contrib.admin.site.urls`).
- `""`: Includes all application routes from [`posts/urls.py`](file:///D:/PROJECT_S/E-learning-Django/E-learning-Django-/posts/urls.py).
- `media/<path>`: Development media static serving via `static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)`.

### 3.2 Application Route Groups ([`posts/urls.py`](file:///D:/PROJECT_S/E-learning-Django/E-learning-Django-/posts/urls.py))

```
posts/urls.py
├── Public & Storefront Routes
│   ├── /                          -> home()
│   ├── /courses/                  -> courses()
│   ├── /allcourses/               -> totalposts()
│   ├── /search/                   -> search()
│   ├── /filter/<catslug>          -> post_by_category()
│   ├── /subcat/<subcatslug>       -> subcat_by_category()
│   └── /<category_slug>/<slug>    -> post_details()
├── Shopping Cart & Checkout Routes
│   ├── /cart/                     -> cart_view()
│   ├── /add/<slug>                -> add_to_cart()
│   ├── /removecart/<id>           -> remove_from_cart()
│   ├── /add-promocode/            -> add_coupon()
│   ├── /checkout/                 -> checkout()
│   └── /verify_payment/           -> verify_payment()
├── Student Portal & Learning Routes
│   ├── /usersignup/               -> signup()
│   ├── /userlogin/                -> login()
│   ├── /userlogout/               -> logout()
│   ├── /userdashboard/            -> userdashboard()
│   ├── /userprofile/              -> userprofile()
│   ├── /edituserprofile/          -> edit_profile()
│   ├── /changepassword/           -> change_password()
│   ├── /users/yourcoursesvideo/<slug>/ -> paid_video()
│   └── /certificate/<cat_slug>/<slug>/ -> usercertificate()
└── WebAdmin Management Routes
    ├── /webadmin/                 -> webadmin()
    ├── /addpost/, /editpost/<id>, /deletepost/<id>, /allposts/
    ├── /addcat/, /editcat/<id>, /deletecat/<id>, /allcat/
    ├── /addvideo/, /editvideo/<id>, /deletevideo/<id>, /allvideos/
    ├── /allorders/, /appprove_cert/<id>, /allusers/
    └── /add_ribbon/, /edit_ribbon/<id>, /allribbon/
```

---

## ⚡ 4. Core View Controllers & Logic

All business logic resides in [`posts/views.py`](file:///D:/PROJECT_S/E-learning-Django/E-learning-Django-/posts/views.py):

### 4.1 Storefront & Catalog Logic
- **`home(request)`**:
  Queries slider posts (`slider_post=True`), recent posts ordered by `-date`, featured categories, active testimonials, and disclaimer flags.
- **`post_details(request, category_slug, slug)`**:
  Fetches target course by slug; increments the `hit` counter (`course.hit += 1`); queries linked relations: `Curriculam.objects.filter(Post=course)`, `faq.objects.filter(Post=course)`, `timing.objects.filter(Post=course)`, `features.objects.filter(Post=course)`, and verified reviews.
- **`search(request)`**:
  Executes case-insensitive keyword lookup: `Post.objects.filter(title__icontains=query)`.

### 4.2 Shopping Cart & Order Lifecycle
- **`add_to_cart(request, slug)`**:
  Verifies user authentication; retrieves or creates an active `Cart` record:
  ```python
  item = get_object_or_404(Post, slug=slug)
  order_item, created = Cart.objects.get_or_create(
      item=item,
      user=request.user,
      purchase=False
  )
  ```
- **`remove_from_cart(request, id)`**:
  Deletes the specified unpurchased cart entry for the logged-in user.
- **`add_coupon(request)`**:
  Validates coupon code from `CouponForm` against [`promocode`](file:///D:/PROJECT_S/E-learning-Django/E-learning-Django-/posts/models.py#L259) (checks `active=True`, current date within `valid_from` and `valid_to`); attaches coupon to current pending `Order`.

---

## 💳 5. Payment Gateway Service (Razorpay Integration)

The application integrates Razorpay via the Python SDK [`razorpay.Client`](file:///D:/PROJECT_S/E-learning-Django/E-learning-Django-/posts/views.py#L22):

```mermaid
sequenceDiagram
    autonumber
    actor Student as Student
    participant View as checkout() View
    participant RZP as Razorpay API
    participant Verify as verify_payment() View
    participant DB as SQLite Database

    Student->>View: GET /checkout/
    View->>DB: Fetch active Cart items & calculate Total (INR)
    View->>RZP: client.order.create(amount=total*100, currency="INR")
    RZP-->>View: Returns {id: "order_xyz123", amount: 150000, ...}
    View->>DB: Create/Update Order(order_id="order_xyz123", ordered=False)
    View-->>Student: Render checkout.html with Razorpay JS SDK options
    Student->>RZP: Complete payment via Card / UPI / NetBanking
    RZP-->>Student: Returns {razorpay_payment_id, razorpay_order_id, razorpay_signature}
    Student->>Verify: POST /verify_payment/ with payment credentials
    Verify->>RZP: client.utility.verify_payment_signature(data)
    alt Valid Signature
        Verify->>DB: Order.objects.get(order_id=...).update(payment_id=..., ordered=True)
        Verify->>DB: Cart.objects.filter(user=..., purchase=False).update(purchase=True)
        Verify-->>Student: Redirect to /userdashboard/ (Success message)
    else Invalid Signature
        Verify-->>Student: Raise Exception / Redirect with error
    end
```

---

## 📜 6. Certificate Generation Service (`xhtml2pdf`)

Certificates are dynamically converted from HTML to PDF in memory without writing temporary files to disk:

```python
# posts/views.py
def render_to_pdf(template_src, context_dict):
    template = get_template(template_src)
    html = template.render(context_dict)
    result = io.BytesIO()
    pdf = pisa.pisaDocument(io.BytesIO(html.encode("ISO-8859-1")), result)
    if not pdf.err:
        return HttpResponse(result.getvalue(), content_type='application/pdf')
    return None
```

### Execution Flow:
1. Student accesses `certificate/<category_slug>/<slug>/`.
2. View checks if the student owns the course and if the certificate has been approved by admin (`cart_item.certificate == True`).
3. View compiles context: student full name, course title, completion date, verification ID.
4. `pisa.pisaDocument` renders HTML/CSS into a binary PDF stream.
5. Response is returned with header `Content-Type: application/pdf`, allowing in-browser preview or immediate download.

---

## 🔒 7. Authentication, Security & Permissions

### 7.1 Access Control Decorators
- **`@login_required(login_url='userlogin')`**: Protects student endpoints (profile, dashboard, video player, checkout).
- **Staff / Superuser Verification**: Custom admin endpoints in `posts/views.py` check:
  ```python
  if not request.user.is_superuser:
      return redirect('userlogin')
  ```

### 7.2 Password Management
- Uses Django's built-in cryptographic hashing (`PBKDF2PasswordHasher` with SHA256).
- Protected with `update_session_auth_hash(request, user)` in `change_password()` so students remain logged in after changing credentials.
