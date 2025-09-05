# To deploy Prometheus in your Kubernetes cluster, you have a few options:


The kube-prometheus-stack Helm chart includes:
* Prometheus
* Alertmanager
* Node Exporter
* kube-state-metrics
* Grafana (optional)
* Preconfigured dashboards and alerts

🛠️ Steps to Deploy Prometheus with Helm
1. Prerequisites
* A working Kubernetes cluster (kubectl configured)
* Helm installed (helm version)

2. Add the Helm Repo

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

3. Create a Namespace (optional)

kubectl create namespace monitoring

4. Install Prometheus Stack

helm install prometheus \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring
This installs Prometheus, Alertmanager, Grafana, etc., in the monitoring namespace.

5. Access Prometheus UI
Prometheus is deployed as a Kubernetes Service. You can port-forward to access it:

kubectl port-forward svc/prometheus-kube-prometheus-prometheus 9090 -n monitoring
Then go to: http://localhost:9090

6. Access Grafana (Optional)
Grafana is also included in the stack:

kubectl port-forward svc/prometheus-grafana 4000:80 -n monitoring
Then go to: http://localhost:4000
Default Login:
* Username: admin
* Password: Get with:
kubectl get secret --namespace monitoring prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 --decode