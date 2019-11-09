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