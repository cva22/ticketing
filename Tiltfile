## //Define a base directory for Kubernetes YAML files
k8s_base_dir = "infra/k8s"

## //Load Kubernetes YAML for your services and deployments
k8s_yaml(k8s_base_dir + "/auth-depl.yaml")
docker_build('auth', 'auth')

k8s_yaml(k8s_base_dir + "/client-depl.yaml")
docker_build('client', 'client')

k8s_yaml(k8s_base_dir + "/auth-mongo-depl.yaml")
k8s_yaml(k8s_base_dir + "/ingress-srv.yaml")
