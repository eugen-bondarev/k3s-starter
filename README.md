## Prerequisites

- Ansible
- Helm
- Kubectl
- Windows (WSL2) / Linux / MacOS

## Install

```bash
export $(grep -v '^#' .env | xargs)
```

To generate hosts.ini:

```bash
echo "[vms]
main ansible_host=$IP ansible_user=$USER ansible_ssh_private_key_file=$SSH_PRIVATE_KEY" > ansible/hosts.ini
```

```bash
ansible-playbook -i ansible/hosts.ini ansible/1-install-zsh.yaml
```

```bash
ansible-playbook -i ansible/hosts.ini ansible/2-install-k3s.yaml
```

```bash
ansible-playbook -i ansible/hosts.ini ansible/3-install-docker.yaml
```

Get kubeconfig

```bash
ssh $USER@$IP sudo kubectl config view --flatten > ~/.kube/config
```

## Helpful commands

SSH tunnel:

```bash
ssh -N -L 6443:127.0.0.1:6443 $USER@$IP
```

To SSH:

```bash
ssh $USER@$IP
```

## Install Nginx

```bash
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.publishService.enabled=true
```

```bash
helm upgrade --install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true
```
