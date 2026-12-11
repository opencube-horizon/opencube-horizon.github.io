# Dashboard

The Kubernetes dashboard [Headlamp](https://headlamp.dev) is available at [dashboard.compute.pt.horizon-opencube.eu](https://dashboard.compute.pt.horizon-opencube.eu). 

The dashboard provides an overview of your workloads in real-time and can show you their configuration, status, and logs, among others. You can also use it to upload workload descriptions.

## Access
Access from the same network you use to access the Kubernetes API. Sign in with your OpenCUBE account. Your permissions are equivalent to the permissions used to access the cluster via `kubectl`.

## Configuration

Since you cannot list the namespaces of the cluster, configure Headlamp to show your environments.

Go to Headlamp's settings, select the cluster `p1` and enter `ns-$OPENCUBE_USER` and `ns-group-$OPENCUBE_GROUPNAME` (each of your groups) under **Allowed namespaces**. Headlamp then shows the resources in these namespaces. The setting is stored in your browser.