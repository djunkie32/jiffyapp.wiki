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

### Databse
***

Scissor uses an online PostgreSQL database, a free service from [Render](https://render.com/docs/databases). The two tables/models in the database are User and Link, which respectively store user details and URL-related data.

### Deployment

***

The Scissor web service is deployed automatically on [Render](https://render.com/docs/web-services) from [the GitHub repository](https://github.com/djunkie32/jiffyapp).

### Authentication

***
Users are required to be logged in to use the website. This is to enable the database to map generated links and QR codes to the specific users who created them; thus making sure that each user can only view, edit or delete the links they created.

* Routes: [sign up](https://ina-jiffy-app.onrender.com/signup) . [log in](https://ina-jiffy-app.onrender.com/login) . [[log out](https://sciz.site/logout](https://ina-jiffy-app.onrender.com/logout)

If an unauthenticated user tries to access a protected route, they get redirected to the [login](https://sciz.site/login) page with an error message.