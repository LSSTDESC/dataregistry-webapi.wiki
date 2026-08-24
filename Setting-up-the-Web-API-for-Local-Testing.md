# Setting up the Web API for Local Testing

## 1. Clone the `dataregistry-webapi` repository

We will be working within this repo, first we need to make a local copy. Then within this directory add a `database` folder (where we will put our database docker image and sql file, see #2) and make a `docker-compose.yml` file  and a `datareg_config` file (see #3). This should be all we need.

## 2. Database Configuration

The Web API assumes a backend PostgreSQL database exists, but for local testing, we need to create our own database environment. For this purpose, we create a simple Postgres Docker image. Put these in the `database` folder.

### Database Dockerfile
```dockerfile
FROM postgres:latest
COPY init.sql /docker-entrypoint-initdb.d/
```

This Dockerfile is very simple - it pulls the latest PostgreSQL image and copies our initialization script. When the container starts, any SQL files in the `/docker-entrypoint-initdb.d/` directory are automatically executed.

### Database Initialization Script (init.sql)
```sql
CREATE DATABASE desc_data_registry;
CREATE USER reg_admin with PASSWORD 'reg_admin_password';
CREATE USER reg_writer WITH PASSWORD 'reg_writer_password';
ALTER USER reg_writer WITH SUPERUSER;
CREATE USER reg_reader WITH PASSWORD 'reg_reader_password';
GRANT CONNECT ON DATABASE desc_data_registry TO reg_reader;
```

This script:
- Creates a database called `desc_data_registry`
- Sets up three users with different permission levels
- Grants necessary privileges

When the database container starts, it will automatically create this database structure, making it ready for our Web API to connect.

### `dataregistry` config file

To connect to the `dataregistry` we need a config file, put this in a file called `datareg_config_local` in the `database` folder.

```ini
sqlalchemy.url : postgresql://reg_writer:reg_writer_password@<database_ip>:5432/desc_data_registry
```

Note you'll have to replace `<database_ip>` with the ip address of the database docker image, which you can inspect after the images are running. 

For example, issue command `docker network ls` to see what's running.  You should see something named `dataregistry-webapi_default`.  Then do

`docker network inspect dataregistry-webapi_default`

Look for an IP address in the output.  In my case it was `172.18.0.2`

To recap, the `database` folder should now have a `Dockerfile`, `init.sql` `datareg_config_local` and file.

## 3. Docker Compose Configuration

Our Docker Compose file orchestrates both the database and Web API services, make a `docker-compose.yaml` file in the base repository directory: 

```yaml
services:
  web:
    build: .  # Build the Flask app from the current directory
    ports:
      - "5000:5000"  # Expose Flask on port 5000
    depends_on:
      database:  # Ensure database starts first
        condition: service_healthy
    volumes:
      - .:/app  # Sync code for live reload
      - ./database/datareg_config_local:/app/datareg_config_files/datareg_config

  database:
    build: ./database/
    environment:
      - POSTGRES_PASSWORD=password
    ports:
      - "5432:5432"  # Expose PostgreSQL on port 5432

    healthcheck:
      test: ["CMD", "pg_isready", "-U", "postgres"]
      interval: 5s
      retries: 5
      timeout: 3s

    stop_grace_period: 5s
```

## 4. Running the Stack

To start both services:

```bash
docker-compose up -d
```

This command:
- Builds both Docker images if needed
- Creates and starts the containers
- Sets up the network between them
- Runs them in detached mode

## 5. Database Schema Setup

The database now exists, but we still need to create the schema. This is done from the host. You'll need a working installation of the `dataregistry` repo and a new config file.

1. Go to the root of your `dataregistry` installation.

2. Create a configuration file, say called datareg_config_host.  It can go anywhere, but assume it's
   in the root directory of dataregistry
   ```ini
   sqlalchemy.url : postgresql://reg_writer:reg_writer_password@127.0.0.1:5432/desc_data_registry
   ```

3. Set the environment variable for the config:
   ```bash
   export DATAREG_CONFIG=$PWD/datareg_config_host
   ```

4. Create the schemas and their tables:
   One way to do this is to run the schema creation script:
   ```bash
      cd scripts
      python3 create_registry_schema.py --create_both
   ```

   Another option is to back up schemas lsst_desc_production and lsst_desc_working from
   NERSC, copy to your local machine and restore to your database. In this case you should
   install postgres if it's not already on your local machine:

   ```bash
      conda install -c conda-forge postgresql
   ```

   Use the reg_writer account to run psql and do

   ```bash
      desc_data_registry=# \i the-backup-file.sql
   ```

## 6. Adding Test Data

If you have created schemas and tables from a back-up you may skip this step. Otherwise
assume you have just run the schema creation script and are in the `scripts` folder
Add test entries by running the unit tests:
```bash
cd ../tests/end_to_end_tests/
pytest *.py
```

## 7. Accessing the Web API

Open your browser and navigate to `http://localhost:5000` to access the Data Registry interface.