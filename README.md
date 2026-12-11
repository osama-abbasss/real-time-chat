# real-time-chat

A small real-time chat built with Django Channels in April 2020, my first WebSocket project.

## What it does

- Chat rooms over WebSockets (Django Channels)
- Messages are saved and loaded back when you rejoin a room
- Messages are filtered by room name
- Automatic reconnect on the client

## Stack

Django 3.2, Channels 4, channels-redis, SQLite.

## Running it

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cd src
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Then open http://127.0.0.1:8000/ and create a room.

Configuration is read from the environment: `DJANGO_SECRET_KEY` and `DJANGO_DEBUG`.

## Note

This is a learning project from 2019-2020, started from the Django Channels tutorial and extended with room filtering and message history. No automated tests.
