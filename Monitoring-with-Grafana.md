## Installing Grafana on Windows
1. Download Grafana package from [here](http://docs.grafana.org/installation/windows/)

2. Extract downloaded zip file, then get into bin folder of Grafana and run `grafana-server.exe`

3. Go to `localhost:3000`. There will be the login page.<br> 
Login with username:`admin` and password:`admin`

## Add data source (Prometheus)
After you logged in. You'll be at dashboard. to add data source<br>

1.click "Add data source"

2.name the data source then select Type to Prometheus.<br>
in "http settings" add url `localhost:9090`

3.click "Save&Test"



