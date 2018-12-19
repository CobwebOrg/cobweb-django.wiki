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
    ```bash
    docker-compose run web python manage.py migrate
    docker-compose run web python manage.py loaddata languages_data.json.gz
    ```
   (The second bit installs language data from [Django-Languages-Plus](https://github.com/cordery/django-languages-plus)

1. Install node packages:
(Only needed if you're editing scss / js / jsx files.)
    ```bash
    docker-compose run node npm install
    ```

1. `docker-compose up`