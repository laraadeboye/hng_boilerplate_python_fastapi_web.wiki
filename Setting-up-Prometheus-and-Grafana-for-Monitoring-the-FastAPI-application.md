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

## Monitoring system-level metrics and Application level metrics
In prometheus system level metrics are measured with node exporter.
- Step 1: Install Node Exporter
```sh
# Download Node Exporter
wget https://github.com/prometheus/node_exporter/releases/download/v1.5.0/node_exporter-1.5.0.linux-amd64.tar.gz

# Extract the archive
tar xvfz node_exporter-1.5.0.linux-amd64.tar.gz

# Move the binary to /usr/local/bin
sudo mv node_exporter-1.5.0.linux-amd64/node_exporter /usr/local/bin/

# Clean up
rm -rf node_exporter-1.5.0.linux-amd64.tar.gz node_exporter-1.5.0.linux-amd64
```
- Step 2: Create a systemd service for Node Exporter
Create a systemd service file to manage Node Exporter:
```sh
sudo nano /etc/systemd/system/node_exporter.service
```
Add the following content:
```sh
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```
- Step 3: Start and enable Node Exporter
```sh
sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl enable node_exporter
```
- Step 4: Configure Prometheus to scrape Node Exporter
Edit your Prometheus configuration file (usually `/etc/prometheus/prometheus.yml`) to add the Node Exporter target:
```sh
scrape_configs:
  - job_name: 'node_exporter'
    static_configs:
      - targets: ['localhost:9100']  # Adjust if Node Exporter is on a different host
```
Restart Prometheus to apply the changes:

```sh
sudo systemctl restart prometheus
```
- Step 5: Create a Grafana dashboard

Log in to Grafana
Click on "Create" (+) icon and select "Dashboard"
Click "Add new panel"

Now, let's look at some metrics you can measure and how to visualize them in Grafana:
**Host related metrics**
1. **CPU Usage**:
Query: `100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)`
2. **Memory Usage**:
Query: `100 * (1 - ((node_memory_MemFree_bytes + node_memory_Cached_bytes + node_memory_Buffers_bytes) / node_memory_MemTotal_bytes))`
3. **Disk Usage**:
Query: `100 - ((node_filesystem_avail_bytes{mountpoint="/"} * 100) / node_filesystem_size_bytes{mountpoint="/"})`
4. **Disk I/O**: `rate(node_disk_read_bytes_total[5m])` and `rate(node_disk_written_bytes_total[5m])`
5. **Network Traffic**:
- Incoming: `rate(node_network_receive_bytes_total[5m])` \
- Outgoing: `rate(node_network_transmit_bytes_total[5m])`
6. **Number of processes**: `node_processes_state`
7. **File descriptors**: `node_filefd_allocated`
8. **Systemd service status**: `node_systemd_unit_state`
9. **System Load**:
Query: `node_load1`(1-minute load average)

## Grafana tips for effective layout:
For each metric, you can create a new panel in Grafana:

1. In the query editor, select your Prometheus data source
2. Enter the PromQL query for the metric you want to visualize
3. Choose an appropriate visualization (e.g., Graph, Gauge, Stat)
4. Set the panel title and adjust other settings as needed

To create a comprehensive dashboard:

1. Add multiple panels for different metrics
2. Organize panels into rows for better layout
3. Use variables to make the dashboard dynamic (e.g., to select different instances)
4. Add text panels to provide context or instructions

To create custom dashboards effectively:

1. Plan your layout: Decide which metrics are most important and how they should be arranged
2. Use appropriate visualizations: Choose the right type of panel for each metric (e.g., graphs for time-series data, gauges for current values)
3. Set meaningful thresholds: Use Grafana's alerting features to highlight when metrics exceed certain values
4. Utilize templates: Create template variables to make your dashboard more flexible and reusable
5. Add documentation: Use text panels to explain complex metrics or provide context for the data being displayed

Application related:
FastAPI provides a way to expose metrics through the [Prometheus FastAPI Instrumentator](https://github.com/trallnag/prometheus-fastapi-instrumentator).

1. Install the Instrumentator:
```sh
pip install prometheus-fastapi-instrumentator

```
2. Update FastAPI Application:
```sh
from fastapi import FastAPI
from prometheus_fastapi_instrumentator import Instrumentator

app = FastAPI()

@app.get("/")
def read_root():
    return {"Hello": "World"}

# Add the Instrumentator middleware
Instrumentator().instrument(app).expose(app)

```
3. Configure Prometheus to Scrape Fast API Metrics
Edit `prometheus.yml` to include FastAPI metrics endpoint:
```sh
scrape_configs:
  - job_name: 'fastapi'
    static_configs:
      - targets: ['localhost:8000']  # Update with your FastAPI service address

```
- ** FastApi Application related**
    - **HTTP request total**:`sum(rate(http_requests_total[1m]))`
    - **Request latencies**: `histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))`

    - **Error rates**: number of HTTP requests that resulted in errors (e.g., 4xx and 5xx status codes). `sum(rate(http_requests_total{status=~"4.."}[1m]))`  
`sum(rate(http_requests_total{status=~"5.."}[1m]))`

    - **Database query performance**: `histogram_quantile(0.95, sum(rate(sql_query_duration_seconds_bucket[5m])) by (le))`


## Other commands for troubleshooting when working with Prometheus and Grafana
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
