## Development Installation

Getting the source:

```
git clone git@github.com:comet-ml/kangas.git
```

## Backend - Python REST API

Install the Python backend from the above github clone:

```
cd kangas/backend
pip install -e .
```

## Frontend - React Server Components

Run the frontend live from source:

```
cd kangas/frontend
yarn
yarn dev
```

You can run the backend without starting the frontend with:

```
kangas server --frontend no --open no --debug
```