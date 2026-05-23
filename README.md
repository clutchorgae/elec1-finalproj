# Task Management System

## Setup Instructions

1. Install PHP dependencies:

	```bash
	composer install
	```

2. Install frontend dependencies:

	```bash
	npm install
	```

3. Copy the environment file and configure your database settings in `.env`:

	```bash
	copy .env.example .env
	php artisan key:generate
	```

4. Update `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD` to match your local MySQL setup.

5. Run the database migrations and seed the database. The category records are created during migration:

	```bash
	php artisan migrate --force
	php artisan db:seed
	```

6. Start the app:

	```bash
	php artisan serve
	npm run dev
	```

## Database Summary

The `tasks` table uses `category_id` as a foreign key to `categories.id`. Each task belongs to one category, and each category can have many tasks. The built-in categories are used to group tasks such as Work, Personal, and Study.
