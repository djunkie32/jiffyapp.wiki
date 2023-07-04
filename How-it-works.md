## Built with:
![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white)  ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)  ![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white)

### Codebase Structure

***

Ina-Jiffy project follows a common codebase structure for web apps built with Python. The main components and directories include:

`Jiffy`: Contains the site's logic and routes.

`__init.py__`: Configuration file for the application.

`Jiffya`: Contains the virtual environment's files.

`Static`: Contains static files such as CSS, logos, and screenshots.

`Migrations`: Manages database migrations using Flask-Migrate.

`Requirements.txt`: Lists the required Python dependencies.

### Database
***

Ina-Jiffy uses an online PostgreSQL database, a free service from [Render](https://render.com/docs/databases). The two tables/models in the database are User and Link, which respectively store user details and URL-related data.

### Deployment

***

The Scissor web service is deployed automatically on [Render](https://render.com/docs/web-services) from [the GitHub repository](https://github.com/djunkie32/jiffyapp).

### Authentication

***
Users are required to be logged in to use the website. This is to enable the database to map generated links and QR codes to the specific users who created them; thus making sure that each user can only view, edit or delete the links they created.

** Routes: 
## Routes:
- [sign up](https://ina-jiffy-app.onrender.com/signup)
- [log in](https://ina-jiffy-app.onrender.com/login) 
- [log out](https://ina-jiffy-app.onrender.com/logout)

If an unauthenticated user tries to access a protected route, they get redirected to the [login](https://sciz.site/login) page with an error message.


***

## Authorization

***

By including `user_id=current_user.id` as a parameter in the `Link.query.filter_by()` function, Ina-Jiffy ensures that users can only interact with the links they created by themselves when visiting the dashboard, history, analytics, update, delete and QR code generation routes.


***

### Link Shortening
This is the main purpose of the Scissor web app, so a URL-shortening form is displayed on the [homepage](https://sciz.site/) if the user is logged in. On this form, the original URL field is required to be filled in, while the custom back half field is optional.

If a custom back-half is provided by the user, the site saves this in the database as both the short link and custom path, then maps the custom path to the original URL. If no custom path is given, an algorithm creates a five-character 'short link' string that will be globally unique and then permanently linked to the original URL in the database.

### QR Code Generation

***

Scissor generates QR codes via the `https://ina-jiffy-app.onrender.com/<short_link>/qr_code` route. A new QR code image is generated every time this route is called (with a limit of 10 calls per minute), and stored as in-memory bytes data using `io.BytesIO()`.

Note: Changing the color of the QR code image to match the site's theme via the [QRCode class](https://pypi.org/project/qrcode) stopped the link from being loaded properly, so that feature was depreciated.

### Link Display
Upon QR code and short/custom link generation on the homepage, the user is redirected to their [dashboard](https://ina-jiffy-app.onrender.com/dashboard).

### Dashboard


***

The dashboard uses cards to display each generated link's QR code, original link, shortened/custom link, clicks, and creation date. Users will also be able to edit or delete their links and download their QR code images.


### Analytics

***

This page - accessed via `https://ina-jiffy-app.onrender.com/<short_link>/dashboard` - shows the details of a specified shortened link and its QR code in the same format as the dashboard but optimized for a single card.

If the link passed into the route does not exist, the 404 template is rendered instead.

### History

***

The user's `https://ina-jiffy-app.onrender.com/<short_link>/history` is displayed in a responsive table.

### Link Management

***

Link management is carried out via the `https://ina-jiffy-app.onrender.com/<short_link>/edit` and `https://ina-jiffy-app.onrender.com/<short_link>/delete` routes. The edit route allows a user to pass a new custom path into their generated link, then it replaces the existing custom path and short link in the database with the updated path.

### Link Redirection

***

When a short/custom URL is visited on any web client, Ina-Jiffy confirms this link's existence in the database and then redirects the client to the original URL. In the database, the number of clicks for that route is then incremented by one.

If the short URL does not exist, the 404 template is rendered instead.

### Extra Features

## Caching

[Flask-Caching](https://flask-caching.readthedocs.io/en/latest) is used to speed up some routes by storing results in a cache layer.

The global default timeout for the cache is set at 5 minutes, while most routes using caching have their cache timeout set at 30 seconds.

## Rate Limiting

Rate limiting is achieved via [Flask-Limiter](https://flask-limiter.readthedocs.io/en/stable) on the link generation (homepage), QR code generation, and link update routes.

Users are limited to 10 visits to these routes per minute.

