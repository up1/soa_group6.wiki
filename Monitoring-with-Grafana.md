## Installing Grafana on Windows
1. Download Grafana package from [http://docs.grafana.org/installation/windows/](http://docs.grafana.org/installation/windows/)<br>

![](http://i.imgur.com/VwjePHH.png)

2. Extract downloaded zip file, then get into bin folder of Grafana and run `grafana-server.exe`

![](http://i.imgur.com/K0Mopai.png)

3. Go to `localhost:3000`. There will be the login page.<br> 
Login with username:`admin` and password:`admin`

![](http://i.imgur.com/aYlEUY5.png)

## Add data source (Prometheus)
After you logged in. You'll be at dashboard. to add data source<br>

1.click "Add data source"

![](http://i.imgur.com/xydEgix.png)

2.name the data source then select Type to Prometheus.<br>
in "http settings" add url `localhost:9090`

3.click "Save&Test"

![](http://i.imgur.com/gJdtspe.png)



