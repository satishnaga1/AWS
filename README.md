# Create EC2 servers with Argo CD, Crossplane and AAP 2.7

`ec2/order.yaml` in Git -> Argo CD -> Crossplane `JobRun` -> AAP job template -> EC2 server

Setting up from nothing? Follow [docs/INSTALL.md](docs/INSTALL.md), step by step.

| File | Purpose |
| --- | --- |
| `ec2/order.yaml` | The servers to create: template ID, name, type, key |
| `playbooks/create-ec2.yml` | Playbook that the AAP job template runs |
| `argocd/application.yaml` | Tells Argo CD to apply the `ec2` folder |

## 1. Connect AAP to AWS

1. In AWS IAM, create a user for AAP. For a lab, attach `AmazonEC2FullAccess` and
   `AmazonSSMReadOnlyAccess`. Create an access key for it.
2. In AAP, create a credential of type **Amazon Web Services** with that access key and
   secret key. Never put the keys in this repository.

## 2. Create the job template in AAP

1. Create a project: source control type **Git**, URL of this repository. Sync it.
2. Create a job template:
   - Inventory: any, for example `Demo Inventory`
   - Project: the project above; playbook: `playbooks/create-ec2.yml`
   - Credential: the AWS credential
   - Execution environment: one that contains the `amazon.aws` collection
   - Variables: turn on **Prompt on launch**
3. Note the ID in the template's URL: `.../job-template/<ID>/details`.

## 3. Order a server

Crossplane needs the `provider-aap-native` provider, v0.2.0 or later, connected to AAP.

1. In `ec2/order.yaml`, set `jobTemplateId` and `key_name`. Commit and push to `main`.
2. Once only, run `kubectl apply -f argocd/application.yaml`.
3. Watch it:

```bash
kubectl get application ec2-orders -n argocd
kubectl get jobruns.native.aap.m.crossplane.io -n ec2-orders -w
```

The server is created in the region's default VPC with its default security group, which
normally does not allow SSH from the internet.

Deleting an order from Git does not delete the EC2 server.
