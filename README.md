# Northfield University announcements

A small Flask and PostgreSQL website for UMBB Boumerdès. It has a home page, department list, announcements page and a password-protected admin area for adding, editing and deleting announcements. The sample departments are from the Faculty of Technology, including Maintenance Industrielle, which is associated with the former INIM.

## Run with Docker Compose

Run these commands in the project folder. In the assignment setup, run them in the Ubuntu VM, with Docker installed in that VM.

```sh
docker compose up --build -d
docker compose ps
```

Open `http://localhost:5000` from inside the VM. To open the app from the physical host, configure VirtualBox networking so the host can reach the VM, then visit `http://VM_ADDRESS:5000`. With NAT, add a VirtualBox port-forward rule from host port `5000` to guest port `5000`. With bridged networking, use the VM's LAN address if the local network permits it.

The admin page is at `/admin/login`. The sample Compose password is `change-this-password`. Change `ADMIN_PASSWORD` and `SECRET_KEY` before using the app beyond a classroom demo.

PostgreSQL is in its own container. Compose connects the containers on a private network; the web app uses the service name `db`, and the database has no published host port. The `university_data` named volume keeps the database files when the database container is removed.

To check persistence manually, sign in and add an announcement, then run:

```sh
docker compose up -d --force-recreate db
```

After the database is ready, reload the announcements page and confirm the announcement is still there. To stop the containers while keeping the database volume, use `docker compose down`. `docker compose down -v` deletes that volume and its data.

## Deploy on Render

The included `render.yaml` describes a Docker web service and a PostgreSQL database. Create a new Blueprint in Render from the repository containing this folder, review the service and database plans in the Render dashboard, and set `ADMIN_PASSWORD` when prompted. Render supplies `DATABASE_URL` from the database service and generates `SECRET_KEY`.

Render plan features and limits can change. Check the current dashboard before choosing a plan. After deployment, open the service's public URL, visit `/admin/login`, and check that you can add an announcement and see it after reloading.

The same source is used in both environments. On the VM, Compose and Docker run the containers and the team manages the VM, network, updates and volume backups. On Render, Render manages the hosting platform and database service; the team still manages the source, credentials, application behavior and data.

## Project files

- `app.py` contains the routes, database setup and admin operations.
- `templates/` contains the HTML pages.
- `static/style.css` contains the page styling.
- `Dockerfile` builds the web container.
- `compose.yaml` starts the web app and PostgreSQL with a persistent volume.
- `render.yaml` describes the Render services.

## Local development without Docker

Use Python 3.12 or newer and a PostgreSQL database. Install the packages and set the connection settings before starting the app:

```sh
pip install -r requirements.txt
```

Set `DATABASE_URL`, `ADMIN_PASSWORD` and `SECRET_KEY` in your shell, then run:

```sh
python app.py
```

The first run creates the tables and sample records automatically.
