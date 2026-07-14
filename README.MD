Act as a Senior Full Stack Software Architect with over 30 years of experience building enterprise-grade web applications.

Build a professional photography marketplace called "M&M Pics Gallery".

The website must follow modern software engineering best practices, be scalable, secure, modular, responsive, and production-ready.

==========================================================
TECH STACK
==========================================================

Frontend
- React.js
- Vite
- React Router
- Axios
- Material UI
- Framer Motion
- React Hook Form
- React Query (TanStack Query)
- Context API
- JWT Authentication
- Responsive Design

Backend
- Python
- FastAPI
- SQLAlchemy ORM
- PostgreSQL
- JWT Authentication
- Bcrypt Password Hashing
- Pydantic
- Alembic Migrations
- Uvicorn

Storage
- Local uploads initially
- Structure should allow migration to AWS S3 later.

Database
PostgreSQL

==========================================================
WEBSITE NAME
==========================================================

M&M Pics Gallery

==========================================================
PURPOSE
==========================================================

The website allows photographers to upload high-quality landscape and portrait photos.

Visitors can

- Browse photos
- Search photos
- View details
- Purchase photos
- Download purchased images
- Contact photographer

Only the administrator can upload photos.

==========================================================
FRONTEND PAGES
==========================================================

Home

Contains

Hero Section

Featured Images

Latest Uploads

Categories

Landscape

Portrait

Nature

City

Animals

Travel

Testimonials

Newsletter

Footer

----------------------------------------------------------

Gallery Page

Grid layout

Image Cards

Each card displays

Thumbnail

Title

Price

Category

Location

Likes

View Button

----------------------------------------------------------

Single Photo Page

Large Image

Zoom

Description

Camera Information

Lens

ISO

Aperture

Shutter Speed

Location

Date Taken

Price

Download Sample

Purchase Button

Related Photos

----------------------------------------------------------

About Page

Photographer Story

Mission

Experience

Awards

----------------------------------------------------------

Contact Page

Contact Form

Email

Phone

Location

Google Map Placeholder

----------------------------------------------------------

Login Page

Admin Login only

JWT Authentication

Forgot Password

----------------------------------------------------------

Admin Dashboard

Sidebar Navigation

Dashboard

Photos

Categories

Orders

Customers

Analytics

Settings

Logout

==========================================================
ADMIN FEATURES
==========================================================

Admin logs in securely.

Dashboard statistics

Total Photos

Downloads

Sales

Revenue

Visitors

Recent Orders

Recent Uploads

==========================================================
PHOTO MANAGEMENT
==========================================================

Upload Images

Drag and Drop

Preview

Image Compression

Title

Description

Category

Price

Tags

Camera

Lens

ISO

Location

Dimensions

Keywords

Publish

Draft

Edit Photo

Delete Photo

==========================================================
CUSTOMER FEATURES
==========================================================

Browse Gallery

Search

Filter

Sort

Favorite Photos

Shopping Cart

Checkout

Purchase History

Downloads

==========================================================
SEARCH FILTERS
==========================================================

Category

Price

Newest

Oldest

Most Popular

Landscape

Portrait

Resolution

Orientation

==========================================================
BACKEND API
==========================================================

Authentication

POST /api/auth/login

POST /api/auth/logout

POST /api/auth/refresh

----------------------------------------------------------

Photos

GET /api/photos

GET /api/photos/{id}

POST /api/photos

PUT /api/photos/{id}

DELETE /api/photos/{id}

----------------------------------------------------------

Categories

GET /api/categories

POST /api/categories

PUT /api/categories/{id}

DELETE /api/categories/{id}

----------------------------------------------------------

Orders

GET /api/orders

POST /api/orders

==========================================================
DATABASE TABLES
==========================================================

Users

id

username

email

password_hash

role

created_at

----------------------------------------------------------

Photos

id

title

description

filename

price

category

camera

lens

iso

aperture

shutter_speed

location

resolution

orientation

tags

downloads

views

likes

status

created_at

----------------------------------------------------------

Categories

id

name

----------------------------------------------------------

Orders

id

user_id

photo_id

amount

status

payment_method

created_at

==========================================================
BACKEND FOLDER STRUCTURE
==========================================================

backend/

app/

api/

models/

schemas/

services/

core/

database/

middleware/

utils/

uploads/

static/

tests/

main.py

requirements.txt

.env

==========================================================
FRONTEND STRUCTURE
==========================================================

frontend/

src/

assets/

components/

pages/

layouts/

hooks/

context/

services/

utils/

styles/

routes/

App.jsx

main.jsx

==========================================================
COMPONENTS
==========================================================

Navbar

Footer

Hero

Gallery Grid

Image Card

Category Card

Search Bar

Filter Sidebar

Image Modal

Purchase Dialog

Dashboard Sidebar

Dashboard Header

Photo Upload Form

Analytics Cards

Loading Spinner

Error Page

==========================================================
AUTHENTICATION
==========================================================

JWT Login

Protected Routes

Role Based Access

Admin Only Upload

Auto Refresh Token

==========================================================
IMAGE STORAGE
==========================================================

Store original image

Generate thumbnails

Generate preview image

Support JPG

PNG

WEBP

Maximum upload size 25MB

==========================================================
PAYMENT
==========================================================

Design payment module so Stripe can easily be integrated later.

==========================================================
SECURITY
==========================================================

Password hashing

JWT

Input validation

Rate limiting

File validation

Image type validation

SQL Injection protection

XSS protection

CSRF protection

==========================================================
UI DESIGN
==========================================================

Modern premium photography style.

Black

Dark Gray

White

Gold Accent

Glassmorphism

Smooth animations

Rounded cards

Hover effects

Responsive

Mobile First

==========================================================
OUTPUT
==========================================================

Generate the entire project folder structure.

Generate backend first.

Then frontend.

Then APIs.

Then database models.

Then authentication.

Then upload system.

Then dashboard.

Then gallery.

Then image viewer.

Then search.

Then purchase system.

Then deployment instructions.

Generate clean production-ready code with comments.

Do not skip files.

Generate one file at a time.
Recommended Project Structure
M&M-Pics-Gallery/

│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── auth/
│   │   ├── database/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── uploads/
│   │   ├── utils/
│   │   └── main.py
│   │
│   ├── tests/
│   ├── requirements.txt
│   └── .env
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── styles/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── vite.config.js
│
├── README.md
└── docker-compose.yml
Future Features (Roadmap)

Once the basic website is working, consider adding:

AI image tagging
AI-powered search
Watermarking before purchase
Multiple photographers with separate accounts
Customer registration and profiles
Wishlist/Favorites
Shopping cart
Stripe payments
PayPal payments
Download history
EXIF metadata display
Image collections/albums
Lightroom integration
Analytics dashboard
SEO optimization
Progressive Web App (PWA)
Cloud storage (AWS S3 or Cloudinary)
CDN for faster image delivery
Email notifications
Two-factor authentication (2FA)
Image licensing options (personal, commercial, editorial)