## Kangas server

If you are running from inside a notebook, or even in a Python environment, you can start
the Kangas server by simply calling:

```python
dg.show()
```
However, you may also start Kangas from the command-line:

```
kangas server
kangas server filename.datagrid
```

In addition, you can use a URL (in a supported archive format) that is a datagrid, CSV, or HuggingFace dataset name. Examples:

```
kangas server https://github.com/dsblank/examples/raw/main/mnist-60000-after-5-epochs.datagrid.zip
kangas server https://github.com/caleb-kaiser/kangas_examples/raw/master/coco-500.datagrid
kangas server https://github.com/WillKoehrsen/Hands-On-Machine-Learning/raw/master/handson-ml-master/datasets/housing/housing.csv
```

And also using a HuggingFace dataset:

```
kangas server cppe-5 --split test
```

Full description of server options:

```
usage: kangas server [-h] 
                     [-r ROOT] 
                     [-b BACKEND] 
                     [-bp BACKEND_PORT] 
                     [--backend-proxy BACKEND_PROXY] 
                     [-f FRONTEND] 
                     [-fp FRONTEND_PORT] 
                     [-o OPEN] [--host HOST] 
                     [--debug] 
                     [--terminate] 
                     [--protocol PROTOCOL]
                     [--colab COLAB]
                     [DATAGRID]

positional arguments:
  DATAGRID              Open a particular DataGrid; optional, you can select which DataGrid to use in UI

optional arguments:
  -h, --help            show this help message and exit
  -r ROOT, --root ROOT  The directory from which to server datagrid files; also can use KANGAS_ROOT env variable
  -b BACKEND, --backend BACKEND
                        The backend to use; use 'no' for no backend
  -bp BACKEND_PORT, --backend-port BACKEND_PORT
                        The backend port to use; default is frontend port + 1
  --backend-proxy BACKEND_PROXY
                        The backend proxy URL to use
  -f FRONTEND, --frontend FRONTEND
                        The frontend to use; use 'no' for no frontend
  -fp FRONTEND_PORT, --frontend-port FRONTEND_PORT
                        The frontend port to use
  -o OPEN, --open OPEN  How to open page in a webbrowser; 'tab', 'window', or 'no'
  --host HOST           The name or IP the servers will listen on
  --debug               Use this flag to display output from servers
  --terminate           Kill the Kangas servers
  --protocol PROTOCOL, -p PROTOCOL
                        Use this flag to set a protocol for server requests. Defaults to http
  --colab COLAB         Use this flag to specify if Kangas is in a Colab environment. Defaults to false
```

## Kangas Viewer

The Kangas CLI viewer is provided for debugging and other testing. Normally, you would use the web-based UI.

To run the viewer:

```
kangas viewer
kangas viewer filename.datagrid
```

Full description of viewer options:

```
usage: kangas viewer [-h] 
                     [--port PORT] 
                     [--host HOST] 
                     [--protocol PROTOCOL] 
                     [--debug] 
                     [--width WIDTH] 
                     [--offset OFFSET] 
                     [--group-by GROUP_BY] 
                     [--where-expr WHERE_EXPR] 
                     [--limit LIMIT] 
                     [--sort-by SORT_BY]
                     [--sort-desc] 
                     [--select SELECT [SELECT ...]] 
                     [--query-type QUERY_TYPE] 
                     [--column-name COLUMN_NAME] 
                     [--column-value COLUMN_VALUE] 
                     [--column-offset COLUMN_OFFSET]
                     [--column-limit COLUMN_LIMIT] 
                     [--asset-id ASSET_ID] 
                     [--computed-columns COMPUTED_COLUMNS]
                     [dgid]

positional arguments:
  dgid

optional arguments:
  -h, --help            show this help message and exit
  --port PORT
  --host HOST
  --protocol PROTOCOL
  --debug
  --width WIDTH
  --offset OFFSET
  --group-by GROUP_BY
  --where-expr WHERE_EXPR
  --limit LIMIT
  --sort-by SORT_BY
  --sort-desc
  --select SELECT [SELECT ...]
  --query-type QUERY_TYPE
  --column-name COLUMN_NAME
  --column-value COLUMN_VALUE
  --column-offset COLUMN_OFFSET
  --column-limit COLUMN_LIMIT
  --asset-id ASSET_ID
  --computed-columns COMPUTED_COLUMNS
```