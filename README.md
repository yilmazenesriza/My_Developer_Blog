# MyDeveloperBlog

A modern, lightweight, and dynamic developer blog platform built with **PHP** and **MySQL**, designed for sharing software development processes, technical articles, code snippets, and personal engineering experiences.

## Features

* **Dynamic Content Management:** Create, edit, and delete blog posts easily through a PHP-powered admin dashboard.
* **Categories & Tags:** Organize and filter articles by topic, programming language, or technology stack.
* **Code Snippet Support:** Clean and readable formatting for sharing technical code blocks within posts.
* **Comment System:** Allows visitors to engage with posts while giving administrators moderation controls.
* **Responsive Design:** Fully adaptable layout optimized for desktop, tablet, and mobile screens.

## Tech Stack

* **Backend:** PHP (8.x)
* **Database:** MySQL
* **Frontend:** HTML5, CSS3, JavaScript (Bootstrap / Tailwind CSS)
* **Web Server:** Apache / Nginx (Compatible with XAMPP, WAMP, Laragon, or Docker)

## Project Structure

```text
My_Developer_Blog/
├── admin/                  # Admin panel files (post creation, editing, authentication)
├── assets/                 # Static files (CSS, JavaScript, images, post media)
│   ├── css/
│   ├── js/
│   └── img/
├── config/                 # Database connection configuration (db.php / config.php)
├── includes/               # Reusable UI components (header.php, footer.php, navbar.php)
├── database.sql            # Database schema and sample data
├── index.php               # Homepage (blog post feed)
├── post.php                # Single article view page
└── README.md               # Project documentation
```

### Prerequisites

* PHP 8.0 or higher
* MySQL 5.7+ or MariaDB
* Apache Web Server

## License

This project is licensed under the [MIT License](LICENSE).
