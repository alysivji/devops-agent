# christmas-countdown

A tiny self-contained Helm chart that deploys a festive static web page showing a live countdown to Christmas Day (December 25) in each visitor's local browser time.

## Purpose

This chart deploys:

- a single-replica Deployment
- a ConfigMap containing the HTML/JavaScript page
- a Service exposed as a NodePort by default

The application is served by a lightweight public nginx container image without requiring a separate image build pipeline.

## Default namespace assumptions

Examples in this README assume deployment into the `default` namespace unless you provide `--namespace` during install.

## Install

```bash
helm install christmas-countdown ./helm/charts/christmas-countdown
```

Or into a specific namespace:

```bash
helm install christmas-countdown ./helm/charts/christmas-countdown --namespace default --create-namespace
```

## Default access

By default, the Service is created as:

- `type: NodePort`
- `port: 80`
- `nodePort: 30081`

You can access the app using any Kubernetes node IP and the configured NodePort:

```bash
kubectl get svc christmas-countdown-christmas-countdown
kubectl get nodes -o wide
```

Then open:

```text
http://<node-ip>:30081/
```

If you are using Docker Desktop, Minikube, Kind, or another local cluster, the exact reachable node IP depends on your environment. In some environments, port-forwarding may be simpler:

```bash
kubectl port-forward svc/christmas-countdown-christmas-countdown 8080:80
```

Then open:

```text
http://127.0.0.1:8080/
```

## Configuration

Key defaults from `values.yaml`:

- `replicaCount: 1`
- `service.type: NodePort`
- `service.port: 80`
- `service.nodePort: 30081`
- nginx serves static content mounted from a ConfigMap

## Manual validation

1. Install the chart:

   ```bash
   helm install christmas-countdown ./helm/charts/christmas-countdown
   ```

2. Confirm resources are ready:

   ```bash
   kubectl get deploy,po,svc
   kubectl rollout status deploy/christmas-countdown-christmas-countdown
   ```

3. Fetch the page locally with port-forwarding:

   ```bash
   kubectl port-forward svc/christmas-countdown-christmas-countdown 8080:80
   ```

4. Open `http://127.0.0.1:8080/` in a browser.

5. Verify:

   - the page loads successfully
   - festive content is shown
   - the countdown updates every second
   - the countdown reflects the browser user's local time

6. Optional in-cluster Helm test:

   ```bash
   helm test christmas-countdown
   ```
