<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="Tennis-Reservation-System icon"></p>

<div align="center">

# Tennis Club Reservation System

A Django app where tennis club members sign up for events and staff organise the courts.

[How it works](#how-it-works) · [Features](#features) · [Installation](#installation) · [Usage](#usage)

</div>

## How it works

1. Staff create events and clinics, once or on a recurring schedule.
2. Members register, log in and sign up for the dates they want.
3. Staff assign courts to the participants of the next date.

## Features

- **Accounts:** register, log in, edit your profile with a picture, reset your password by email.
- **Events and clinics:** one-off or recurring dates, with capacity.
- **Sign-up:** members see the events open to them, search them and pick dates.
- **Courts:** participants of the next date are split between court and waiting list.
- **Calendar:** scheduled events on a calendar view.

## Installation
To run this application locally, make sure you have Docker installed on your system.

#### Clone this repository to your local machine:

```bash
git clone https://github.com/GambetaClub/Tennis-Reservation-System.git
```
#### Navigate to the project directory:

```bash
cd Tennis-Reservation-System
```
#### Build the Docker image:
```bash
docker compose build
```
#### Start the Docker containers:
```bash
docker compose up
```
#### Create an admin account:
```bash
docker compose run --rm app sh -c "python manage.py createsuperuser"
```
Access the application in your web browser at http://localhost:8000.

## Usage
Once the application is running, you can access the following endpoints:

/admin: Access the Django admin panel to manage users, events, courts, and other data.
/login, /register, /reset_password: User authentication.
/edit_profile: Profile management.
/, /my_events, /event/<id>: View events and register for dates.
/create_event, /create_clinic, /edit_all_events: Create and manage events (staff only).
/event/<id>/participants: Court assignment for the next date.
/calendar: Visualize scheduled events.

### Dependencies
This application is built with Django, and PostgreSQL as the database backend. Additional dependencies can be found in the requirements.txt file.

### Configuration
Development settings live in docker-compose.yml. For deployment, copy .env.sample to .env and fill it in; docker-compose-deploy.yml reads it. Settings:

DEBUG: Set to True to enable debug mode.
SECRET_KEY: Secret key used for cryptographic signing.
DB_NAME, DB_USER, DB_PASS: PostgreSQL database credentials.
ALLOWED_HOSTS: Comma-separated list of allowed hosts for the application.
EMAIL_HOST_USER, EMAIL_HOST_PASSWORD: Gmail account and app password used to send password reset emails.

## Contributing
Contributions are welcome! If you would like to contribute to this project, please fork the repository, make your changes, and submit a pull request.

Feel free to reach out to the project maintainers for any questions or support.
