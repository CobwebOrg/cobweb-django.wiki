# Setting up a development environment

## Installation with Docker Compose

Untested, but try:

1. Install [Docker](https://docs.docker.com/install/) and [Docker Compose](https://docs.docker.com/compose/install/)

1. Clone the repository:
    ```bash
    git clone https://github.com/CobwebOrg/cobweb-django
    cd cobweb-django
    ```

1. Set up the database:

   First run `docker-compose run web bash` to get a shell inside the `web` container. Then, inside that shell:
    1. `python manage.py migrate` to set up the database.
    1. `python manage.py loaddata languages_data.json.gz` to load data from [Django-Languages-Plus](https://github.com/cordery/django-languages-plus)
    1. `python manage.py createsuperuser` to create an admin account.

1. Install node packages (only needed if you're editing scss / javascript):
    ```bash
    docker-compose run node npm install
    ```

1. `docker-compose up`

Cobweb should be running at http://127.0.0.1:8000, and the Django admin site at http://127.0.0.1:8000/admin