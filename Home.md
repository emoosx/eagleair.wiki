# Eagleair

Eagleair is airline ticketing system written as a group assignment for CS2102 Database Module. The technology stack is Django, Postgres.

# Installation
- Clone the repository
- Make sure you have `python` and `postgres` installed and they are available in the `PATH`.
- Create a `virtualenv`.
```
mkvirtualenv eagleair_env
```
- Install third party dependencies from `requirements.txt`
```
pip install -r requirements.txt
```
- Create a local database.
```
createdb eagleairdb
```
- Sync models and run migrations
```
./manage.py syncdb
./manage.py migrate
```
- Install `bower` packages.
  - If you don't have bower, `npm install -g bower`
```
./manage.py bower install
```

- Run it locally
```
./manage.py runserver
```
- When you're done, deactivate
```
deactivate
```
