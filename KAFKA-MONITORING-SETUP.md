# Kafka Monitoring Setup with Prometheus and Alertmanager

This guide contains all manifests needed to monitor your Kafka cluster running in the `kraft-kafka` namespace with Prometheus and Alertmanager.

## Overview

Your setup:
- **Kafka Cluster**: Strimzi-based KRaft cluster in `kraft-kafka` namespace
  - 3 Brokers: `kraft-kafka-cluster-brokers-0,1,2`
  - 3 Controllers: `kraft-kafka-cluster-controllers-3,4,5`
  - Topic: `my-topic`
- **Prometheus**: Community Helm chart in `monitoring` namespace
- **Alertmanager**: Included with Prometheus

## Files Created

1. **1-kafka-exporter.yaml** - Kafka Exporter deployment for consumer lag metrics
2. **2-prometheus-kafka-scrape-config.yaml** - Scrape config reference (for documentation)
3. **3-kafka-alert-rules.yaml** - Kafka alert rules (ConfigMap format, for reference)
4. **4-alertmanager-config.yaml** - Alertmanager routing and notification configuration
5. **5-values-updated.yaml** - Complete Prometheus values.yaml with Kafka monitoring integrated
6. **values.yaml** - Original basic Prometheus values (backup)

## What Gets Monitored

### Metrics Sources

1. **Kafka Exporter** (port 9308)
   - Consumer group lag
   - Topic partition metrics
   - Consumer group status

2. **Strimzi Kafka Brokers** (port 9090)
   - JMX metrics exposed by Strimzi
   - Broker health, partition status
   - Request rates, latency
   - ISR metrics

### Alert Rules

**Critical Alerts:**
- KafkaBrokerDown - When less than 3 brokers are available
- KafkaOfflinePartitions - Offline partitions detected
- KafkaConsumerLagCritical - Consumer lag > 10,000 messages

**Warning Alerts:**
- KafkaUnderReplicatedPartitions - Partitions not fully replicated
- KafkaConsumerLagHigh - Consumer lag > 1,000 messages
- KafkaISRShrink/Expand - ISR changes
- KafkaTopicLowInSyncReplicas - Less than 2 in-sync replicas
- KafkaHighProduceLatency - P99 produce latency > 1s
- KafkaHighFetchLatency - P99 fetch latency > 1s

**Info Alerts:**
- KafkaHighRequestRate - High request rate (for capacity planning)

## Deployment Steps

### Step 1: Deploy Kafka Exporter

```bash
kubectl apply -f 1-kafka-exporter.yaml
```

Verify:
```bash
kubectl get pods -n monitoring | grep kafka-exporter
kubectl logs -n monitoring -l app=kafka-exporter
```

### Step 2: Update Alertmanager Configuration (Optional)

Edit `4-alertmanager-config.yaml` to configure notification channels (Slack, email, webhook):

```yaml
# Example: Slack notifications
global:
  slack_api_url: 'https://hooks.slack.com/services/YOUR/WEBHOOK/URL'

receivers:
  - name: 'kafka-critical-alerts'
    slack_configs:
      - channel: '#kafka-alerts'
        title: 'Kafka Alert: {{ .GroupLabels.alertname }}'
        send_resolved: true
```

Then apply:
```bash
kubectl apply -f 4-alertmanager-config.yaml
```

### Step 3: Upgrade Prometheus with Kafka Monitoring

**Option A: Use the updated values file (Recommended)**

```bash
helm upgrade prometheus prometheus-community/prometheus \
  --namespace monitoring \
  --values 5-values-updated.yaml
```

**Option B: Manually merge with existing values**

If you have custom settings in your current `values.yaml`, merge the Kafka-specific sections from `5-values-updated.yaml`:
- `serverFiles.prometheus.yml.scrape_configs` - Add Kafka scrape jobs
- `serverFiles.alerting_rules.yml` - Add Kafka alert rules
- `alertmanager.configMapOverrideName` - Reference Alertmanager config

Then upgrade:
```bash
helm upgrade prometheus prometheus-community/prometheus \
  --namespace monitoring \
  --values values.yaml
```

### Step 4: Verify Setup

Check Prometheus is scraping Kafka metrics:
```bash
# Port-forward Prometheus
kubectl port-forward -n monitoring svc/prometheus-server 9090:80
```

Visit `http://localhost:9090`:
1. Go to **Status > Targets**
2. Verify these jobs are up:
   - `kafka-exporter` (1 target)
   - `kafka-brokers` (3 targets)

3. Go to **Graph** and test queries:
   ```promql
   # Check broker count
   kafka_brokers

   # Check consumer lag
   kafka_consumergroup_lag

   # Check under-replicated partitions
   kafka_server_replicamanager_underreplicatedpartitions
   ```

### Step 5: Verify Alertmanager

```bash
# Port-forward Alertmanager
kubectl port-forward -n monitoring svc/prometheus-alertmanager 9093:9093
```

Visit `http://localhost:9093`:
1. Check **Status** - verify configuration loaded
2. Check **Alerts** - see if any Kafka alerts are firing

## Testing Alerts

### Test Consumer Lag Alert

Create a consumer group that doesn't consume:

```bash
# Produce messages to my-topic
kubectl run kafka-producer -ti --rm=true --restart=Never \
  --image=quay.io/strimzi/kafka:latest-kafka-4.0.0 \
  -n kraft-kafka -- bin/kafka-console-producer.sh \
  --bootstrap-server kraft-kafka-cluster-kafka-bootstrap:9092 \
  --topic my-topic

# Type some messages and exit

# Wait 10+ minutes, check if KafkaConsumerLagHigh fires
```

### Test Broker Down Alert

```bash
# Scale down brokers (DO NOT DO IN PRODUCTION!)
kubectl scale statefulset kraft-kafka-cluster-brokers -n kraft-kafka --replicas=2

# Wait 5+ minutes, check if KafkaBrokerDown fires

# Scale back up
kubectl scale statefulset kraft-kafka-cluster-brokers -n kraft-kafka --replicas=3
```

## Customization

### Adjust Alert Thresholds

Edit `5-values-updated.yaml` and modify the alert expressions:

```yaml
# Change consumer lag threshold from 1000 to 5000
- alert: KafkaConsumerLagHigh
  expr: kafka_consumergroup_lag > 5000  # Changed from 1000
  for: 10m
```

### Add More Notification Channels

Edit `4-alertmanager-config.yaml` to add:
- PagerDuty
- OpsGenie
- Custom webhooks
- Microsoft Teams

Example PagerDuty:
```yaml
receivers:
  - name: 'critical-alerts'
    pagerduty_configs:
      - service_key: 'YOUR_PAGERDUTY_SERVICE_KEY'
```

### Monitor Specific Topics Only

Edit Kafka Exporter deployment args in `1-kafka-exporter.yaml`:

```yaml
args:
  - "--topic.filter=^(my-topic|important-topic)$"  # Only these topics
  - "--group.filter=^my-consumer-group$"           # Only this consumer group
```

## Troubleshooting

### Kafka Exporter not showing metrics

```bash
# Check logs
kubectl logs -n monitoring -l app=kafka-exporter

# Test connectivity to Kafka
kubectl run -it --rm kafka-test --image=busybox -n monitoring -- \
  nc -zv kraft-kafka-cluster-kafka-bootstrap.kraft-kafka.svc.cluster.local 9092
```

### Prometheus not scraping Kafka brokers

```bash
# Check if port 9090 is accessible
kubectl run -it --rm test-scrape --image=curlimages/curl -n monitoring -- \
  curl http://kraft-kafka-cluster-kafka-brokers-0.kraft-kafka-cluster-kafka-brokers.kraft-kafka.svc.cluster.local:9090/metrics
```

### Alerts not firing

1. Check Prometheus rules are loaded:
   - Visit Prometheus UI > Status > Rules
   - Look for "kafka" rule group

2. Check if metrics exist:
   ```promql
   kafka_brokers
   kafka_consumergroup_lag
   ```

3. Check Alertmanager is receiving alerts:
   - Visit Alertmanager UI > Alerts

### Alertmanager notifications not sending

1. Check Alertmanager config:
   ```bash
   kubectl get cm alertmanager-config -n monitoring -o yaml
   ```

2. Check Alertmanager logs:
   ```bash
   kubectl logs -n monitoring -l app.kubernetes.io/name=alertmanager
   ```

## Cleanup

To remove Kafka monitoring:

```bash
# Remove Kafka Exporter
kubectl delete -f 1-kafka-exporter.yaml

# Restore original Prometheus values
helm upgrade prometheus prometheus-community/prometheus \
  --namespace monitoring \
  --values values.yaml

# Remove Alertmanager config
kubectl delete cm alertmanager-config -n monitoring
```

## Next Steps

1. **Add Grafana Dashboards**
   - Import Kafka JMX dashboard (ID: 7589)
   - Import Kafka Exporter dashboard (ID: 7589)

2. **Set up Log Aggregation**
   - Deploy Loki or ELK stack
   - Collect Kafka broker logs

3. **Configure Backup/Recovery Monitoring**
   - Monitor topic retention
   - Alert on backup failures

4. **Capacity Planning**
   - Monitor disk usage trends
   - Set up predictive alerts

## References

- [Strimzi Metrics Documentation](https://strimzi.io/docs/operators/latest/deploying.html#assembly-metrics-str)
- [Kafka Exporter](https://github.com/danielqsj/kafka_exporter)
- [Prometheus Kafka Alerts](https://awesome-prometheus-alerts.grep.to/rules#kafka)
- [Alertmanager Configuration](https://prometheus.io/docs/alerting/latest/configuration/)
