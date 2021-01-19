### Kubernetes
- Architecture of kubernetes, Kubernetes components, Configuration management in kubernetes cluster, Container management.
- Node, pod, namespace, kubectl, deploy, minikube, secrets.

Cluster - Multiple worker nodes and one (or more) master nodes.

Node - Server where docker images are run:
- Worker node
    - kubelet (communicate to master)
    - kube-proxy (network interface)
- Master node (controls worker nodes)
    - kube-apiserver
    - kube-controller-manager
    - kube-scheduler
    
Pod - smallest unit of deployment (one or more images).
    
Docker container registry - image store. Master node knows about the registry and manages images.

K8s capabilities:
- Service discovery (access via ip or dns name to container) and load balancing
- Disk mounting
- Secrets management
- Rollouts rollbacks
- Automatic container distribution among nodes based on resources usage
- Self healing - restart containers on failure
