# Install and configure: EC2 servers with Argo CD, Crossplane and AAP 2.7

This guide sets up one Linux server that creates EC2 servers from a YAML file in Git:

```text
GitHub ──> Argo CD ──> Crossplane ──> AAP 2.7 ──> AWS
order.yaml             JobRun         job         EC2 server
```

| Part | What it does |
| --- | --- |
| GitHub | Holds the order, `ec2/order.yaml` |
| Argo CD | Copies the order from Git into Kubernetes |
| Crossplane with `provider-aap-native` | Launches the AAP job template named in the order |
| AAP 2.7 | Runs `playbooks/create-ec2.yml` with your AWS credential |

Versions used: RHEL 10.3, k3s v1.37.4, Helm v4.3.3, Crossplane 2.5.0,
`provider-aap-native` v0.2.0, Argo CD v3.5.3.

## Before you start

You need:

- AAP 2.7, installed and working, and an administrator login for it
- an AWS account, and an EC2 key pair in the region you will use
- a RHEL 10 server for Crossplane and Argo CD, with `sudo` and internet access. The server
  used here has 4 CPUs and 16 GB of memory.
- network access from that server to AAP on port 443. If both are in the same VPC, use the
  **private IP** of AAP: it does not change when the instance restarts.

Replace these values wherever they appear:

| Placeholder | Meaning |
| --- | --- |
| `<server-ip>` | Public IP of the Crossplane server |
| `<aap-ip>` | IP address of AAP |
| `<key.pem>` | SSH key file for the Crossplane server |
| `<template-id>` | ID of the AAP job template, from step 2 |
| `<key-pair>` | Name of your EC2 key pair in AWS |

## Part A: AAP and AWS

### 1. Connect AAP to AWS

1. In AWS, open IAM and create a user for AAP. For a lab, attach the policies
   `AmazonEC2FullAccess` and `AmazonSSMReadOnlyAccess`. Create an access key.
2. In AAP, open **Automation Execution > Infrastructure > Credentials** and create a
   credential of type **Amazon Web Services** with the access key and secret key.

Never put the AWS keys in Git.

### 2. Create the job template

1. In AAP, open **Automation Execution > Projects** and create a project. Set the source
   control type to **Git** and the URL to `https://github.com/satishnaga1/AWS.git`. Sync it.
2. Open **Automation Execution > Templates** and create a job template:

   | Field | Value |
   | --- | --- |
   | Name | `AWS-Create-EC2` |
   | Inventory | `Demo Inventory` |
   | Project | The project you created |
   | Playbook | `playbooks/create-ec2.yml` |
   | Execution environment | The supported one (`ee-supported`) |
   | Credentials | The AWS credential from step 1 |
   | Extra variables | Turn on **Prompt on launch** |

   Without **Prompt on launch**, Crossplane cannot send the server name, type and key, and
   refuses to launch the job.
3. Note the template ID. It is the number in the page's URL:
   `.../job-template/<template-id>/details`.

### 3. Test it from AAP

Launch the template with these variables:

```yaml
ec2_name: web-01
ec2_type: t3.micro
key_name: <key-pair>
region: ap-south-1
```

The job ends with the ID of the new server, such as `i-0abc...`. Go on only when this works.

## Part B: Kubernetes, Crossplane and Argo CD

Log in to the Crossplane server and run everything in this part there:

```bash
ssh -i <key.pem> ec2-user@<server-ip>
```

### 4. Install Kubernetes (k3s)

Install the packages and kernel modules that RHEL 10 does not include by default:

```bash
sudo dnf -y install git iptables-nft container-selinux "kernel-modules-extra-$(uname -r)"
printf 'br_netfilter\noverlay\n' | sudo tee /etc/modules-load.d/k3s.conf
sudo modprobe -a br_netfilter overlay
```

Install k3s. Its web proxy is turned off, so ports 80 and 443 stay free:

```bash
curl -sfL https://get.k3s.io -o k3s-install.sh
INSTALL_K3S_VERSION="v1.37.4+k3s1" \
INSTALL_K3S_EXEC="server --disable traefik --disable servicelb --selinux" \
  sh k3s-install.sh
```

Let your user run `kubectl`:

```bash
mkdir -p ~/.kube
sudo install -m 600 -o "$(id -un)" -g "$(id -gn)" /etc/rancher/k3s/k3s.yaml ~/.kube/config
echo 'export KUBECONFIG=$HOME/.kube/config' >> ~/.bashrc
export KUBECONFIG=$HOME/.kube/config
kubectl get nodes
```

After a minute or so, the node shows `Ready`.

### 5. Install Helm

```bash
curl -fLO https://get.helm.sh/helm-v4.3.3-linux-amd64.tar.gz
tar xzf helm-v4.3.3-linux-amd64.tar.gz
sudo install -m 755 linux-amd64/helm /usr/local/bin/helm
helm version --short
```

### 6. Install Crossplane

```bash
helm repo add crossplane-stable https://charts.crossplane.io/stable
helm repo update
helm install crossplane crossplane-stable/crossplane \
  --namespace crossplane-system --create-namespace --version 2.5.0 --wait
kubectl get pods -n crossplane-system
```

### 7. Install the AAP provider

```bash
kubectl apply -f - <<'EOF'
apiVersion: pkg.crossplane.io/v1
kind: Provider
metadata:
  name: provider-aap-native
spec:
  package: docker.io/rajeshnimmana/provider-aap-native:v0.2.0
EOF
kubectl wait provider.pkg.crossplane.io/provider-aap-native --for=condition=Healthy --timeout=4m
```

### 8. Connect Crossplane to AAP

Check that the server can reach AAP. This must print `200`:

```bash
curl -sk -m 10 -o /dev/null -w '%{http_code}\n' https://<aap-ip>/api/
```

In AAP, open your user, then **Tokens**, and create a token with **Write** scope. Save it in
the cluster. The script asks for the token and does not show it:

```bash
curl -fLO https://raw.githubusercontent.com/satishnaga1/AAP2.7-provider/main/scripts/create-credentials.sh
bash create-credentials.sh https://<aap-ip> --insecure
```

`--insecure` turns off certificate checks, because AAP uses a self-signed certificate by
default. Use it only in a lab.

Tell the provider to use that token:

```bash
kubectl apply -f - <<'EOF'
apiVersion: native.aap.m.crossplane.io/v1alpha1
kind: ClusterProviderConfig
metadata:
  name: default
spec:
  credentials:
    source: Secret
    secretRef:
      namespace: crossplane-system
      name: aap-native-credentials
      key: credentials
EOF
```

### 9. Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.3/manifests/install.yaml
kubectl wait -n argocd deployment --all --for=condition=Available --timeout=5m
```

Show the first password of the user `admin`:

```bash
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath='{.data.password}' | base64 -d; echo
```

To open the web page, run this **on your own computer** and leave it running:

```bash
ssh -i <key.pem> -L 8080:localhost:8080 ec2-user@<server-ip> "KUBECONFIG=~/.kube/config /usr/local/bin/kubectl port-forward -n argocd svc/argocd-server 8080:443"
```

Open <https://localhost:8080>, accept the certificate warning, log in and change the password.

## Part C: Order EC2 servers

### 10. Write the order

Edit `ec2/order.yaml` in this repository:

```yaml
apiVersion: native.aap.m.crossplane.io/v1alpha1
kind: JobRun
metadata:
  name: web-02                 # name of the order, unique
  namespace: ec2-orders
spec:
  providerConfigRef:
    kind: ClusterProviderConfig
    name: default              # the connection from step 8
  forProvider:
    jobTemplateId: 10          # <template-id>
    extraVars:
      ec2_name: web-02         # name of the server in AWS
      ec2_type: t3.micro
      key_name: my-key         # <key-pair>
      region: ap-south-1
    triggers:
      run: "1"                 # change to "2" to run the job again
```

The names under `extraVars` must be the variable names used in `playbooks/create-ec2.yml`.

### 11. Choose how to send the order

**Without Argo CD**, to test Crossplane and AAP only. On the Crossplane server:

```bash
git clone https://github.com/satishnaga1/AWS.git ~/AWS   # later: git -C ~/AWS pull
kubectl create namespace ec2-orders
kubectl apply -f ~/AWS/ec2/order.yaml
```

**With Argo CD.** Push `ec2/order.yaml` to the `main` branch, then run this once on the
Crossplane server:

```bash
kubectl apply -f https://raw.githubusercontent.com/satishnaga1/AWS/main/argocd/application.yaml
```

From then on, Argo CD applies every push to the `ec2` folder within a few minutes.

**Both ways create a real server in AWS, which may cost money.**

### 12. Check the result

```bash
kubectl get application ec2-orders -n argocd              # with Argo CD only
kubectl get jobruns.native.aap.m.crossplane.io -n ec2-orders -w
```

```text
NAME     READY   SYNCED   JOB   STATUS       AGE
web-02   True    True     10    successful   24s
```

`JOB` is the job number in AAP. Open that job in AAP to see the ID of the new server.

## Daily use

| Task | How |
| --- | --- |
| Order another server | In `ec2/order.yaml`, add a line with `---`, then a copy of the whole block with a new `metadata.name` and `ec2_name`. Push it. |
| Run a job again | Change `run: "1"` to `run: "2"`. The playbook finds servers by name, so it does not create a second one. |
| Delete a server | Terminate it in the AWS console. Removing the order from Git or Kubernetes does **not** delete it. |
| Replace the AAP token | Run step 8's `create-credentials.sh` command again |

If you remove an order and add it again, the AAP job runs again.

## If something does not work

```bash
kubectl describe jobruns.native.aap.m.crossplane.io <name> -n ec2-orders
kubectl describe application ec2-orders -n argocd
```

| Problem | Fix |
| --- | --- |
| `modprobe: Module br_netfilter not found` | Install `kernel-modules-extra` for the running kernel, as in step 4 |
| `does not allow extraVars to be set at launch` | Turn on **Prompt on launch** for the variables in the AAP template |
| `HTTP 401` | The AAP token is wrong or expired. Create a new one and repeat step 8. |
| Timeout when connecting to AAP | Allow port 443 from the Crossplane server in the security group of AAP |
| `couldn't resolve module/action 'amazon.aws.ec2_instance'` | Choose the supported execution environment in the AAP template |
| `UnauthorizedOperation` or `AccessDenied` in the AAP job | Check the policies of the IAM user |
| `InvalidKeyPair.NotFound` | Use a key pair that exists in the region of the order |
| Cannot log in to the new server with SSH | Allow port 22 from your IP in the server's security group |

## Security

- Never commit tokens, AWS keys or `.pem` files.
- For anything other than a lab, use an AAP user with only the permissions it needs instead
  of an administrator, and a narrower AWS policy.
- Do not open port 6443 (Kubernetes) to the internet.
