# Database Architecture & Workflow

This document provides a comprehensive blueprint of the **Database Persistence Tier** for the E-Learning Platform. The system utilizes SQLite3 (`db.sqlite3`) managed via the Django Object-Relational Mapping (ORM) layer, encompassing 22 models across course catalogs, student accounts, order processing, and administrative controls.

---

## 🗄️ 1. Database Architecture & Configuration

Configured in [`edureka/settings.py`](file:///D:/PROJECT_S/E-learning-Django/E-learning-Django-/edureka/settings.py#L88-L97):

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
```

- **Database File**: [`D:/PROJECT_S/E-learning-Django/E-learning-Django-/db.sqlite3`](file:///D:/PROJECT_S/E-learning-Django/E-learning-Django-/db.sqlite3)
- **Engine Features**: ACID compliant, transactional integrity, foreign key constraint enforcement.
- **ORM Migrations Directory**: [`posts/migrations/`](file:///D:/PROJECT_S/E-learning-Django/E-learning-Django-/posts/migrations/) (60 schema migration steps applied).

---

## 📊 2. Entity-Relationship (ER) Diagram

```mermaid
erDiagram
    User ||--o| Customer : "1:1 Profile"
    User ||--o{ Cart : "creates"
    User ||--o{ Order : "places"
    User ||--o{ Reviews : "writes"
    User ||--o{ Comment : "posts"

    Category ||--o{ Category : "parent/child"
    Category ||--o{ subcat : "has subcategories"
    Category ||--o{ Post : "categorizes"
    Category ||--o{ blog : "classifies"
    Category ||--o{ blankpage : "classifies"

    subcat ||--o{ Post : "sub-categorizes"
    MainCourse }o--o{ Post : "maincourse tags"

    Post ||--o{ video : "contains lectures"
    Post ||--o{ Curriculam : "syllabus modules"
    Post ||--o{ faq : "FAQ items"
    Post ||--o{ timing : "schedule slots"
    Post ||--o{ features : "highlights"
    Post ||--o{ Certificate : "certificate files"
    Post ||--o{ Reviews : "receives ratings"
    Post ||--o{ Comment : "receives comments"
    Post ||--o{ Cart : "purchased via"

    Order }o--o{ Cart : "orderitems"
    promocode ||--o{ Order : "applies discount"

    blankpage ||--o{ tcforblog : "terms and conditions"

    Customer {
        int id PK
        int user_id FK
        string mobile
        string address
        string Country
        string City
    }

    Post {
        int id PK
        string title
        string slug UK
        int price
        int old_price
        int discount
        int category_id FK
        int subcategory_id FK
        boolean slider_post
        int hit
    }

    Category {
        int id PK
        string title
        string slug UK
        int parent_id FK
        boolean top_three_cat
        boolean more
        int hit
    }

    video {
        int id PK
        int post_id FK
        string title
        int serial_number
        string video_id
        boolean is_preview
    }

    Cart {
        int id PK
        int user_id FK
        int item_id FK
        boolean purchase
        boolean certificate
    }

    Order {
        int id PK
        int user_id FK
        decimal total
        string order_id
        string payment_id
        boolean ordered
        int coupon_id FK
    }

    promocode {
        int id PK
        string code UK
        float amount
        datetime valid_from
        datetime valid_to
        boolean active
    }

    offers {
        int id PK
        string off
        string title
        string button_text
        string button_url
        boolean active
    }
```

---

## 📋 3. Core Models & Field Specifications

All models are defined in [`posts/models.py`](file:///D:/PROJECT_S/E-learning-Django/E-learning-Django-/posts/models.py):

### 3.1 Course Management: `Post`
The primary entity representing an educational course:

| Field Name | Type | Key / Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | AutoField | PK | Primary Key |
| `title` | CharField(500) | Not Null | Full course name |
| `slug` | AutoSlugField(500) | Unique | URL slug generated from `title` |
| `category` | ForeignKey(`Category`) | FK, on_delete=CASCADE | Parent primary category |
| `subcategory` | ForeignKey(`subcat`) | FK, Nullable | Subcategory classification |
| `maincourse` | ManyToManyField(`MainCourse`) | Blank=True | Course groupings and certification badges |
| `price` | IntegerField | Default=0 | Current enrollment price in INR |
| `old_price` | IntegerField | Default=0 | Original pre-discount price |
| `discount` | IntegerField | Not Null | Percentage discount display |
| `emi_start_price` | IntegerField | Not Null | Monthly installment starting price |
| `image` | ImageField | upload_to='media/post' | Main course thumbnail banner |
| `logo` | ImageField | upload_to='media/post' | University or certification authority logo |
| `desc` | RichTextField | CKEditor | Full course overview and syllabus HTML |
| `badge` | CharField(70) | Not Null | Display tag (e.g., "Live Class", "Trending") |
| `youtube` | URLField(500) | Default='' | Preview promotional video URL |
| `hit` | PositiveIntegerField | Default=0 | View counter incremented on every detail visit |
| `slider_post` | BooleanField | Default=False | Flag indicating display in homepage hero slider |

---

### 3.2 Category Hierarchy: `Category` & `subcat`
Supports recursive nesting for deep category trees:

| Field Name | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | AutoField | PK | Primary Key |
| `parent` | ForeignKey('self') | Nullable, Blank | Points to parent Category for tree nesting |
| `title` | CharField(100) | Not Null | Category name |
| `slug` | AutoSlugField | Unique | SEO-friendly URL identifier |
| `logo` | ImageField | Optional | Primary icon/logo |
| `top_three_cat` | BooleanField | Default=False | Renders category in the top 3 homepage spotlight |
| `more` | BooleanField | Default=False | Routes category to the right overflow dropdown |
| `hit` | PositiveIntegerField | Default=0 | Popularity counter used in ordering menus |

---

### 3.3 Shopping Cart: `Cart`
Represents an individual student's course enrollment status:

| Field Name | Type | Key / Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | AutoField | PK | Primary Key |
| `user` | ForeignKey(User) | FK, on_delete=CASCADE | Student owner |
| `item` | ForeignKey(`Post`) | FK, on_delete=CASCADE | Course item |
| `purchase` | BooleanField | Default=False | `False` = in active cart; `True` = owned/paid |
| `certificate` | BooleanField | Default=False | Admin verification toggle for certificate download |
| `created` | DateTimeField | auto_now_add=True | Enrollment timestamp |
| `updated` | DateTimeField | auto_now=True | Last status update timestamp |

---

### 3.4 Order Processing: `Order`
Maintains financial and payment gateway transaction records:

| Field Name | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | AutoField | PK | Primary Key |
| `user` | ForeignKey(User) | FK | Ordering student |
| `orderitems` | ManyToManyField(`Cart`) | | Associated cart items |
| `ordered` | BooleanField | Default=False | `True` when payment signature is verified |
| `total` | DecimalField(10, 2) | Default=0 | Total transaction amount in INR |
| `order_id` | CharField(100) | Nullable | Razorpay Order ID (e.g., `order_xxx`) |
| `payment_id` | CharField(100) | Nullable | Razorpay Payment ID (e.g., `pay_xxx`) |
| `coupon` | ForeignKey(`promocode`) | Nullable | Applied discount coupon |
| `phone` | CharField(10) | Not Null | Billing contact phone |
| `emailAddress` | EmailField(250) | Blank | Billing email |

---

### 3.5 Course Modules & Supplementary Models

| Model | ForeignKey To | Key Fields | Purpose |
| :--- | :--- | :--- | :--- |
| `video` | `Post` | `title`, `serial_number`, `video_id`, `is_preview`, `desc` | Lecture video playlist for enrolled student player |
| `Curriculam` | `Post` | `title`, `content` (CKEditor) | Syllabus chapter modules |
| `faq` | `Post` | `title`, `content` (CKEditor) | Course FAQs accordion |
| `timing` | `Post` | `date`, `day_duration`, `time_duration1`, `time_duration2` | Schedule batches & timings |
| `features` | `Post` | `title`, `content` (CKEditor) | Course highlights & takeaways |
| `Certificate` | `Post` | `file` (upload_to='media/certificate') | Course certificate media template |
| `Reviews` | `Post`, `User` | `stars` (1-5), `content`, `created` | Course student reviews |
| `Comment` | `Post`, `User` | `name`, `email`, `body`, `active` | Discussion forum comments |

---

### 3.6 Promotions & Banners: `promocode` & `offers`

| Model | Key Fields | Purpose |
| :--- | :--- | :--- |
| `promocode` | `code`, `amount`, `valid_from`, `valid_to`, `active` | Discount vouchers applied during checkout |
| `offers` | `off`, `title`, `subtitle`, `price`, `button_text`, `button_url`, `active` | Top announcement banner across all site pages |

---

## 🔄 4. Data Lifecycles & State Transitions

### 4.1 Cart & Course Ownership Lifecycle
```mermaid
stateDiagram-v2
    [*] --> InCart : Student clicks 'Add to Cart'
    InCart --> InCart : Student adds promo code
    InCart --> Removed : Student clicks 'Remove from Cart'
    Removed --> [*]
    InCart --> OrderedPending : Checkout initiates Razorpay Order
    OrderedPending --> CourseOwned : Payment Signature Verified
    CourseOwned --> CertificateApproved : Admin verifies coursework & toggles Certificate=True
    CertificateApproved --> [*] : Student downloads Certificate PDF
```

### 4.2 Razorpay Order Lifecycle
```mermaid
stateDiagram-v2
    [*] --> Created : client.order.create() (ordered=False)
    Created --> Verified : verify_payment_signature() matches (ordered=True)
    Created --> Failed : Payment Cancelled / Invalid Signature
    Verified --> [*]
    Failed --> [*]
```
