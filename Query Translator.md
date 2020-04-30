# Query Translator
Query Translator is a tool that allows the developer to view the underlying calls that are made towards the SIL when they submit a query for historical data. Given a query, the tool shows the underlying REST API calls and allows the user to call them individually.

## Deployment
Before deploying the tool, the file transfer server must be first deployed: https://git.activageproject.eu/Deployment/DT-AIOTES_docker/src/master/Files_Transfer

In order to deploy the Query Translator using Docker, download the `docker-compose.yml` in a local directory. Modify the environment variables and ports to reflect your configuration. Specifically:
* The ***LOGINPATH*** environment variable defines the login address of the file transfer server—e.g., http://localhost:3000/api/activage/login
* The ***TRANFSER_FILES*** environment variable defines the address of the file transfer server—e.g., http://localhost:3000/api/activage
* The ***ANALYTICS_URL*** environment variable defines the address (host and port) of a running instance of AIOTES data analytics component—e.g., https://iti-263.iti.gr:9081/analytics

Then run the following command from the same directory:

```
docker-compose up -d
```

## Usage
By default, the application will be available from a web browser at the following URL: http://localhost:4653/. In case you use a Windows machine, you may have to replace "localhost" with 192.168.99.100.