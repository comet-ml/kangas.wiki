## Backend - Python REST API

You can edit the backend Python code without reinstalling by using:

```
git clone git@github.com:comet-ml/kangas.git
```

Install it locally:

```
cd kangas/backend
pip install -e .
```

## Frontend - React Server Components

```
cd kangas/frontend
yarn
yarn dev
```

You can run the backend without starting the frontend with:

```
kangas server --frontend no --open no --debug
```