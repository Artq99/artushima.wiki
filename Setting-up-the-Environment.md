## Prerequisites

The following tools must be installed to run the project locally:
* Python 3.6+
* Node.js 12.13.0

When Node.js and NPM has been installed, the Angular Client can be installed with:

```bash
$ npm install -g @angular/cli
```

## First steps
1. Make sure that the directory `logs` exists in the project directory
2. Create and set up the file `artushima.env`

## Setting up the dockerized database

For development purposes a dockerized MySQL database is used. The following section describes necessary steps for setting up a docker-container with an instance of MySQL database and setting up Flyway for migration management.

For Windows 7 and Windows 10 Home users who use Docker Toolbox it is recommended to create a separate machine for the development of Artushima-app:

```bash
$ docker-machine create artushima-dev
```

To create the container with MySql database we can use the bash script:

```bash
$ cd scripts/development/
$ sh db_build.sh
```

### Testing the database with MySql Workbench

To create the connection with MySql Workbench, we need the address of our docker-machine. This can be retrieved by typing:

```bash
$ docker-machine ls
```

The output is the list of existing machines. The currently running machine have the address and port assigned:

```
NAME            ACTIVE   DRIVER       STATE     URL                         SWARM   DOCKER     ERRORS
artushima-dev   *        virtualbox   Running   tcp://192.168.99.100:2376           v19.03.5
default         -        virtualbox   Stopped                                       Unknown
```

When configuring a new connection in MySql Workbench, we need only the hostname, in this case it is `192.168.99.100`. The port is the default port for MySql server: `3306`. The credentials that should be used in this case are:

* Username: `admin`
* Password: `dev` (this is the default value specified in the `properties.txt` in the `scripts\development` directory.

### Setting up Flyway

For development purposes, we use Flyway for the management of the database migrations. To properly set up Flyway so that it can work with our dockerized database follow the steps:
1. First, download the standalone Flyway command-line tool 6.3.0.
2. Copy all the files and directories, except `sql/` from the downloaded archive into `artushima-db/flyway/`
3. Edit the file `artushima-db/flyway/conf/flyway.conf`. The content of the file should look as follows:

```
flyway.url=jdbc:mysql://<<host>>:3306/artushimadb
flyway.user=flyway
flyway.password=dev
```

`<<host>>` should be the same as in the connection configured in MySQL Workbench and the password can be different if it has been changed in the file `scripts/development/properties.txt`

Now Flyway can be started with the following commands:

```bash
$ cd artushima-db/flyway/
$ ./flyway migrate
```

This should apply all existing migrations to our database.

## Setting up the Python virtual environment

To initialise the environment, the following command must be executed in the project directory:

```bash
$ python -m venv venv
```

When the virtual environment is ready, the next command must be executed from the Windows command line (Git Bash will not work). Firstly we activate the virtual environment:

```bash
$ venv\Scripts\activate.bat
```

Now we can install all the dependencies:

```bash
$ pip install -r requirements.txt
```

When this step is done, the backend can be started with:

```bash
$ python main.py
```

If everything has been set up correctly, the output should be:

```bash
 * Serving Flask app "artushima.application" (lazy loading)
 * Environment: development
 * Debug mode: on
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: 273-762-246
 * Running on http://localhost:5000/ (Press CTRL+C to quit)
```

The backend application can be now tested with Postman.

## Setting up the frontend

Before we can run the frontend app, we have to go to the `artushima-web` subdirectory and run the following command:

```bash
$ npm install
```

This will install all the Node modules required by the app. Now Angular can be served locally:

```bash
$ ng serve
```

The application should be available on `localhost:4200` and can be tested in the browser.

## Serving the frontend from Flask

The Angular app can be also served directly by flask, as it happens in production. Then it is not required to start the client by `ng serve`. To do that, the frontend must be built and packed first, by calling the bash script in the directory `scripts`:

```bash
$ sh build_webapp.sh
```

Then, after the Flask application has been run by `$ python main.py`, the client can be used on the host and port specified in the `artushima.env` file.