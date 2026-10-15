| Title | Command | Description |
|---|---|---|
| List Pods | `kubectl get pods` | Lists pods in the current namespace. |

> ## Use Case
>
> **Scenario:** You want to check which pods are running in Kubernetes.
>
> **Command:**
> ```bash
> kubectl get pods -o wide
> ```
>
> **Explanation:**
> - `kubectl get pods` lists the pods.
> - `-o wide` displays additional details, such as the node where each pod is running.
>
> **Example:** Use this command to troubleshoot a pod that is not running or to identify which worker node hosts a pod.
| Deployments | `kubectl get deployments` | Lists deployments in the current namespace. |
| Services | `kubectl get services` | Lists services and their types and cluster IPs. |
| Namespaces | `kubectl get namespaces` | Lists all namespaces in the cluster. |
| All Pods | `kubectl get pods -A` | Lists pods across all namespaces. |