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