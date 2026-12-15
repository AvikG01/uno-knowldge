# End-to-End Operational Workflows

This document traces the complete end-to-end operational workflows across the Frontend, Backend, and Database tiers. Each workflow includes sequence diagrams, component interactions, and data state transitions.

---

## 🚀 1. User Registration & Authentication Workflow

```mermaid
sequenceDiagram
    autonumber
    actor User as Prospective Student
    participant Browser as Frontend (signup.html / login.html)
    participant View as signup() / login() Views
    participant Auth as Django Auth Engine
    participant DB as SQLite (User & Customer)

    User->>Browser: Fill out signup form (username, email, password, phone)
    Browser->>View: POST /usersignup/ with csrf_token
    View->>Auth: User.objects.create_user(username, email, password)
    Auth->>DB: Insert into auth_user table
    View->>DB: Insert into posts_customer (user, mobile, address)
    View-->>Browser: Redirect to /userlogin/ with Success Message

    User->>Browser: Enter credentials on login.html
    Browser->>View: POST /userlogin/
    View->>Auth: authenticate(username, password)
    alt Valid Credentials
        Auth-->>View: Returns User instance
        View->>Auth: loginUser(request, user)
        Note over Auth: Creates session key in django_session table
        View-->>Browser: Redirect to /userdashboard/ with session cookie
    else Invalid Credentials
        View-->>Browser: Render login.html with error alert
    end
```

---

## 🛒 2. Course Browsing & Cart Management Workflow

```mermaid
sequenceDiagram
    autonumber
    actor Student as Student
    participant UI as Storefront (details.html / cart.html)
    participant View as add_to_cart() / add_coupon()
    participant CP as cart_total Context Processor
    participant DB as Database (Post, Cart, promocode)

    Student->>UI: Clicks "Add To Cart" on Course Page
    UI->>View: GET /add/<slug>
    View->>DB: Post.objects.get(slug=slug)
    View->>DB: Cart.objects.get_or_create(item=course, user=request.user, purchase=False)
    View-->>UI: Redirect to /cart/
    
    Note over UI,CP: Cart count badge updates via cart_total processor
    CP->>DB: Cart.objects.filter(user=request.user, purchase=False)
    CP-->>UI: Re-render header with updated cart item counter

    opt Apply Coupon Code
        Student->>UI: Enter promo code "SALE50" on cart.html
        UI->>View: POST /add-promocode/ with code
        View->>DB: promocode.objects.get(code="SALE50", active=True)
        View->>DB: Attach coupon to pending order & recalculate total
        View-->>UI: Refresh cart.html showing discounted total
    end
```

---

## 💳 3. Checkout & Razorpay Payment Verification Workflow

```mermaid
sequenceDiagram
    autonumber
    actor Student as Student
    participant Browser as Frontend Checkout (checkout.html)
    participant Backend as Django Backend (posts/views.py)
    participant RZP as Razorpay Payment Gateway API
    participant DB as SQLite Database

    Student->>Browser: Clicks "Proceed to Checkout"
    Browser->>Backend: GET /checkout/
    Backend->>DB: Calculate cart sum minus coupon discount
    Backend->>RZP: client.order.create(amount=total*100, currency="INR")
    RZP-->>Backend: Return {id: "order_K7x98aBC1", amount: 499900}
    Backend->>DB: Create Order(order_id="order_K7x98aBC1", total=4999, ordered=False)
    Backend-->>Browser: Render checkout.html with Razorpay JavaScript Checkout options

    Student->>RZP: Completes payment (UPI / Card / NetBanking)
    RZP-->>Browser: Returns {razorpay_payment_id, razorpay_order_id, razorpay_signature}

    Browser->>Backend: POST /verify_payment/ with payment signature payload
    Backend->>RZP: client.utility.verify_payment_signature(payload)
    alt Verification Successful
        Backend->>DB: Update Order SET payment_id=..., ordered=True WHERE order_id=...
        Backend->>DB: Update Cart SET purchase=True WHERE user=... AND purchase=False
        Backend-->>Browser: Redirect to /userdashboard/ with Success flash message
    else Verification Failed
        Backend-->>Browser: Render payment failure warning
    end
```

---

## 🎥 4. Student Video Learning Workflow

```mermaid
sequenceDiagram
    autonumber
    actor Student as Enrolled Student
    participant UI as Learning Suite (templates/users/video.html)
    participant View as paid_video() View
    participant DB as SQLite Database

    Student->>UI: Clicks "Start Learning" on Dashboard
    UI->>View: GET /users/yourcoursesvideo/<slug>/
    View->>DB: Verify Cart.objects.filter(user=request.user, item__slug=slug, purchase=True).exists()
    alt Verified Enrollment
        View->>DB: video.objects.filter(post=course).order_by('serial_number')
        DB-->>View: Returns playlist of lecture videos
        View-->>UI: Render video.html (Player + Sidebar Lecture Playlist)
        Student->>UI: Selects lecture #3 from playlist
        UI->>UI: Swaps active video frame to selected video_id
    else Unenrolled Access Attempt
        View-->>UI: Redirect to Course details with purchase prompt
    end
```

---

## 🎓 5. Certificate Approval & PDF Generation Workflow

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Admin
    actor Student as Student
    participant WebAdmin as WebAdmin Portal
    participant UserDash as Student Dashboard
    participant CertView as usercertificate() View
    participant PDF as xhtml2pdf / Pisa Engine
    participant DB as SQLite Database

    Admin->>WebAdmin: Reviews student course completion in /allorders/
    Admin->>WebAdmin: Toggles Certificate status to True for student cart
    WebAdmin->>DB: Update Cart SET certificate=True WHERE id=cart_id

    Student->>UserDash: Refreshes /userdashboard/
    UserDash->>DB: Check Cart certificate flag
    Note over UserDash: Green "Download Certificate" button appears
    Student->>UserDash: Clicks "Download Certificate"
    UserDash->>CertView: GET /certificate/<cat_slug>/<slug>/
    CertView->>DB: Fetch student name, course title, and completion date
    CertView->>PDF: render_to_pdf('users/certificate.html', context)
    PDF->>PDF: Parse HTML/CSS into in-memory PDF stream
    PDF-->>CertView: Binary PDF buffer
    CertView-->>Student: Returns Content-Type: application/pdf (Prompt Download)
```

---

## 🛠️ 6. Administrator Course Publishing Workflow

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrator
    participant UI as WebAdmin Portal (templates/webadmin/)
    participant View as WebAdmin Controllers
    participant Form as ModelForms (PostForm, Curriculamform, etc.)
    participant DB as SQLite Database
    participant Media as Media Storage (/media/)

    Admin->>UI: Navigate to /webadmin/addpost/
    Admin->>UI: Fill course details (title, category, price, badge, CKEditor desc) & attach image
    UI->>View: POST /addpost/ with multipart/form-data
    View->>Form: PostForm(request.POST, request.FILES)
    Form->>Media: Save course banner to /media/post/
    Form->>DB: Insert new Post record (generates slug automatically)
    View-->>UI: Redirect to /allposts/ with success notice

    Admin->>UI: Add Curriculum Modules via /webadmin/add_curriculam/
    UI->>View: POST /webadmin/add_curriculam/
    View->>DB: Insert Curriculam records linked to Post

    Admin->>UI: Add Video Lectures via /webadmin/addvideo/
    UI->>View: POST /addvideo/ (video_id, serial_number, title)
    View->>DB: Insert video records linked to Post

    Note over DB,UI: Course is now live across the homepage, category lists, and search queries!
```
