# Digital Marketplace

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

A full-stack digital marketplace platform built with **Laravel** and vanilla **HTML, CSS, and JavaScript**. Creators can sell digital products (ebooks, software, templates, music, etc.) and buyers can discover and purchase them securely.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
- [Usage](#usage)
- [API Documentation](#api-documentation)
- [Testing](#testing)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Features

- **User Authentication** – Secure registration, login, and profile management (Laravel Breeze/Jetstream or custom).
- **Product Listings** – Creators can upload, categorize, and manage digital products.
- **Search & Filters** – Full-text search with filters by category, price, rating, etc.
- **Shopping Cart & Checkout** – Add items to cart and checkout via Stripe/PayPal integration.
- **Reviews & Ratings** – Buyers can rate and review products.
- **Order History** – Users can view past purchases and download again.
- **Admin Dashboard** – Manage users, products, and reported issues.
- **Responsive Design** – Optimized for desktop, tablet, and mobile using custom CSS.

## Tech Stack

**Backend**
- [Laravel](https://laravel.com/) (PHP framework)
- MySQL (database)
- Laravel Sanctum / Session-based authentication
- Stripe / PayPal SDK
- Laravel’s Filesystem

**Frontend**
- HTML5
- CSS3 (custom styles, no frameworks)
- JavaScript (ES6+)
- Blade templating engine (for server-side rendering)

**DevOps & Tools**
- Composer (PHP dependency manager)
- NPM (for frontend asset compilation if using Laravel Vite)
- Laravel Vite
- PHPUnit (testing)
- Git & GitHub Actions (CI/CD)

## Getting Started

Follow these instructions to set up the project locally.

### Prerequisites

- PHP >= 8.2
- Composer
- MySQL
- Node.js & NPM 
- Stripe / PayPal account (for payment testing)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/digital-marketplace.git
   cd digital-marketplace

2. **Install dependencies**
    ```bash 
    composer install

3. **Set up environment variables**
    Copy .env.example to .env and configure your database and other services (see next section).

4. **Generate application key**
    ```bash 
    php artisan key:generate

5. **Run database migrations**
   ```bash  
   php artisan migrate

6. **Seed the database with sample data**
   ```bash  
   php artisan db:seed

7. **Start the development server**
   ```bash  
       php artisan serve
The application will be available at http://localhost:8000.

### Environment Variables
Create or update your .env file with the following settings:

APP_NAME="Digital Marketplace"
APP_ENV=local
APP_KEY=base64:...
APP_DEBUG=true
APP_URL=http://localhost:8000

# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=digital_marketplace
DB_USERNAME=root
DB_PASSWORD=

# Stripe
STRIPE_KEY=your_stripe_publishable_key
STRIPE_SECRET=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_webhook_secret

# PayPal (if used)
PAYPAL_CLIENT_ID=your_client_id
PAYPAL_SECRET=your_secret
PAYPAL_MODE=sandbox

# File storage (if using S3 or Cloudinary)
FILESYSTEM_DISK=public   # or s3, etc.

# Mail (for order confirmations)
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=your_username
MAIL_PASSWORD=your_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=noreply@digitalmarketplace.com
MAIL_FROM_NAME="${APP_NAME}"

Contact
Project Maintainer: Yahia Mohammed
GitHub: @yahiaMelegil
Email: yahia.moh.tech@gmail.com
