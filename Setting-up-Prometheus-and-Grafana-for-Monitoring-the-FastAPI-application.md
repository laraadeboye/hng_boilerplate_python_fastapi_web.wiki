## Step 1: Install Prometheus
1. **Download and Install Prometheus:**
```sh
wget https://github.com/prometheus/prometheus/releases/download/v2.31.1/prometheus-2.31.1.linux-amd64.tar.gz
tar xvfz prometheus-*.tar.gz
cd prometheus-*
```
2. **Configure Prometheus:** Edit the prometheus.yml file to scrape metrics from your FastAPI application. Example configuration:
```sh
# prometheus.yml
global:
  scrape_interval: 15s  # How often to scrape targets

scrape_configs:
  - job_name: 'fastapi'  # Name of the job
    static_configs:
      - targets: ['localhost:8000']  # Target to scrape metrics from
```
3. **Move Configuration File:**
```sh
sudo mv prometheus.yml /etc/prometheus/prometheus.yml

```
4. **Start Prometheus:**
```sh
./prometheus --config.file=/etc/prometheus/prometheus.yml
```

## Step 2: Install Grafana
1. **Download and Install Grafana:**
```sh
sudo apt-get install -y software-properties-common
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
sudo apt-get update
sudo apt-get install grafana
```
2. **Start Grafana:**
```sh
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```
3. **Configure Grafana:**Edit the grafana.ini file to set up Prometheus as a data source. Example configuration:
```sh
# grafana.ini
[datasources]
[datasources.prometheus]
type = prometheus  # Type of data source
url = http://localhost:9090  # URL of Prometheus server
access = proxy  # Access method
```
4. Move the Configuration file
```sh
sudo mv grafana.ini /etc/grafana/grafana.ini
```

## Step 3: Create Dashboards
1. **Access Grafana:** Open your browser and go to `http://localhost:3000`. Log in with the default credentials (`admin/admin`).
2. **Add Prometheus Data Source:**
* Go to **Configuration** > **Data Sources** > **Add data source**.
* Select Prometheus and set the URL to `http://localhost:9090`.
3. **Create Dashboards:**
* Go to Create > Dashboard.
* Add panels for key metrics like CPU usage, memory usage, disk I/O, network traffic, and application-specific metrics.

## Step 4: Set Up Alerts
1. Configure Alerts in Grafana:
* Go to your dashboard and click on a panel.
* Click on Edit > Alert > Create Alert.
* Set up alert rules for critical metrics (e.g., high CPU usage, low memory).
2. Set Up Notification Channels:

* Go to Alerting > Notification channels.
* Add channels like email, Slack, or PagerDuty.
3. **Test Alerts:**
* Trigger alerts by simulating conditions that breach thresholds.
* Verify that notifications are sent correctly.

## Step 5: Configure Data Retention and Access Control
1. Set Up Data Retention in Prometheus: Edit the prometheus.yml file to configure data retention:
* If you are starting Prometheus with a configuration file, ensure you include the retention flag:
```sh
./prometheus --config.file=prometheus.yml --storage.tsdb.retention.time=30d
```
or 
* Add the following line to the prometheus.yml file under the global section:
```sh
global:
  scrape_interval: 15s
storage:
  tsdb:
    retention: 30d

```
* Restart Prometheus:
```sh
systemctl restart prometheus
```

sample config file with rentention configuration set:
```sh
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

storage:
  tsdb:
    retention: 30d

```
2. Configure Access Control in Grafana:
- Go to **Server Admin** > **Users**.
- Set up user roles and permissions to control access to dashboards and alerts.

## Step 6: Documentation
1. Document Installation Steps:
* Provide detailed steps for installing Prometheus and Grafana.
* Include configuration details for Prometheus scraping and Grafana dashboards.
2. Document Configuration Details:
* Explain how to access and manage dashboards.
* Provide troubleshooting tips and best practices.

## Other commands when working with Prometheus and Grafana
1. Reload Prometheus Configuration
```sh
kill -HUP $(pgrep prometheus)
```
2. Ensure Prometheus is running by checking the status:
```sh
systemctl status prometheus

```
3. Check the configuration file for errors using:
```sh
./promtool check config prometheus.yml

```

4. Ensure Grafana is running:
```sh
systemctl status grafana-server

```
5. Check logs for errors:
```sh
sudo journalctl -u grafana-server

```
