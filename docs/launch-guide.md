# Launch the Application

[← Back to the main README](../README.md)

Before proceeding, make sure you [install Java and Docker](prerequisites.md), [download the application JAR](download-guide.md) and **Docker is running**.

## Open the JAR Folder in a Terminal

Open a terminal and change to the folder containing `insafedare-web-application-v10.jar`.

**Linux and macOS:** If the JAR is in your Downloads folder, run:

```bash
cd ~/Downloads
```

**Windows:** Open PowerShell. If the JAR is in your Downloads folder, run:

```powershell
cd "$HOME\Downloads"
```

If you saved the JAR elsewhere, replace `Downloads` with the path to that folder. Keep the terminal open for the following steps.

## First Launch

### 1. Create and Start the PostgreSQL Container

Choose a password for the database, using letters and digits only. In the commands of this guide, replace `YOUR_DB_PASSWORD` with it.

Run this command once to create the database container. It only accepts connections from your own computer:

```bash
docker run -d --name insafedare-postgres -p 127.0.0.1:5433:5432 -e POSTGRES_DB=sirius-web-db -e POSTGRES_USER=dbuser -e POSTGRES_PASSWORD=YOUR_DB_PASSWORD -v insafedare-pg-data:/var/lib/postgresql/data postgres:16
```

Verify that PostgreSQL is ready:

```bash
docker exec insafedare-postgres pg_isready -U dbuser -d sirius-web-db
```

The response should say that PostgreSQL is **accepting connections**.

### 2. Launch the Application

From the folder containing the JAR, run:

```bash
java -jar insafedare-web-application-v10.jar --spring.datasource.password=YOUR_DB_PASSWORD
```

Keep the terminal open while using the application. Once startup is complete, open <http://localhost:8080> in your browser.

## Subsequent Launches

Start Docker if it is not already running. Then start the existing PostgreSQL container:

```bash
docker start insafedare-postgres
```

From the folder containing the JAR, launch the application:

```bash
java -jar insafedare-web-application-v10.jar --spring.datasource.password=YOUR_DB_PASSWORD
```

Open <http://localhost:8080> in your browser.

## Container Created With an Earlier Version of This Guide

Earlier versions of this guide created the container with the password `dbpwd` and let other computers on your network connect to it. Your data is kept in the `insafedare-pg-data` volume, so you can recreate the container without losing it.

Remove the container and create it again, bound to your own computer:

```bash
docker rm -f insafedare-postgres
docker run -d --name insafedare-postgres -p 127.0.0.1:5433:5432 -e POSTGRES_DB=sirius-web-db -e POSTGRES_USER=dbuser -e POSTGRES_PASSWORD=dbpwd -v insafedare-pg-data:/var/lib/postgresql/data postgres:16
```

The existing volume keeps its old password, so change it to your own:

```bash
docker exec insafedare-postgres psql -U dbuser -d sirius-web-db -c "ALTER USER dbuser PASSWORD 'YOUR_DB_PASSWORD'"
```

From then on, launch the application with `--spring.datasource.password=YOUR_DB_PASSWORD` as shown above.

## Stop the Application

Return to the terminal running the application and press **Ctrl+C**.

To stop the PostgreSQL container as well, run this command in a separate terminal:

```bash
docker stop insafedare-postgres
```

Stopping the container does not delete its stored data.

If a step fails, see the [Troubleshooting Guide](troubleshooting.md).

Next: **[Create Pipeline →](create-pipelines.md)**
