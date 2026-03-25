# MeTime Management System

MeTime is a web application built with Laravel for managing products, categories, and cafe/restaurant operations.

## Features

- Product Management: CRUD operations for menu items and photo uploads.
- Category System: Organizing products into categories.
- Activity Logs: Tracking administrative actions.
- User Roles: Support for different roles like Admin and Staff.
- Stock Tracking: Monitoring item availability.

## Technical Details

- Framework: Laravel
- Frontend: Blade, CSS
- Database: MySQL
- PHP Version: 8.1 or higher

## Installation Steps

1. Clone the project from the repository.
2. Install the necessary PHP packages:
   composer install
3. Install and compile frontend assets:
   npm install && npm run build
4. Create your environment file:
   cp .env.example .env
5. Generate an app key:
   php artisan key:generate
6. Update your database settings in the .env file.
7. Run migrations and seed the database:
   php artisan migrate --seed
8. Link the storage folder (important for photos to appear):
   php artisan storage:link
9. Start the server:
   php artisan serve

## Notes

Uploaded files are stored in storage/app/public. The public/storage folder is a symbolic link that connects the storage to the web directory. Make sure to run the storage:link command after cloning the project.