# kOps AWS Kubernetes Lab — Complete Verified Runbook

> **Final status:** The AWS lab was built, tested, and subsequently **deleted**. The original sections 1–23 are preserved as a historical execution record. Creation and deletion commands must not be rerun without reviewing the target account and resources.

> **Security:** Access keys, OAuth secrets, SSH private keys and service-account tokens are intentionally excluded. Public IPs, account IDs and retired lab hostnames are historical references.

## Document status and corrections

- **Sections 1–23:** Reconstructed from the supplied original Word runbook, preserving commands, results, and caveats. Statements such as “no teardown executed”, “cluster remains running”, “Nginx not yet deployed”, and “credits not supplied” describe earlier checkpoints and are superseded by later sections.
- **Sections 24–29:** Added from the later verified terminal output, billing screenshot, and Hyper-V planning conversation.
- **Do not treat lab IAM policies or the cluster-admin Headlamp token as production security recommendations.**

---

Consolidated from the user-provided commands, screenshots and outputs in this conversation. Commands are a reproducible record, not instructions to rerun creation commands on existing resources. Secret keys and passphrases are intentionally excluded.

## Environment and outcome

Management client: devops@Client101, Ubuntu 20.04.4 LTS, x86_64, WSL2 kernel reported by AWS CLI. Earlier AlmaLinux 10.2 and RHEL 9.8 clients were superseded.

AWS account: 107859012983; IAM user/profile: kops101; IAM group: kops-admins101; region eu-west-1, zone eu-west-1a.

Cluster: k8s.myforest5.com; Kubernetes v1.37.4; kOps 1.37.0; kubectl 1.38.0; AWS CLI 2.44.8.

Topology: 1 control-plane and 2 worker nodes, all m7i-flex.large, Ubuntu 24.04.5 LTS, containerd 2.3.6, Cilium.

Final outcome: kops validate reported cluster ready; kubectl showed 3/3 nodes Ready and 21 listed kube-system pods Running and fully ready.

Main DNS remains at WordPress.com; k8s.myforest5.com delegated to AWS Route 53.

## 1. Client prerequisites and binaries

### Client architecture and utilities

```bash
cat /etc/os-release
uname -m
sudo apt update
sudo apt install -y curl wget unzip tar git jq dnsutils ca-certificates
curl --version
jq --version
```

Observed / verified: Ubuntu 20.04.4, x86_64, curl 7.68.0 and jq 1.6 confirmed. Package install was instructed; individual apt output was not supplied.

### Install kOps v1.37.0

```bash
KOPS_VERSION=$(curl -fsSL https://api.github.com/repos/kubernetes/kops/releases/latest | jq -r '.tag_name')
echo "$KOPS_VERSION"
curl -fLo kops "https://github.com/kubernetes/kops/releases/download/v1.37.0/kops-linux-amd64"
ls -lh kops
chmod +x kops
sudo mv kops /usr/local/bin/kops
kops version
```

Observed / verified: Version v1.37.0 retrieved; 79 MB binary downloaded; Client version 1.37.0 verified. Initial mistyped url command failed harmlessly.

### Install kubectl and check checksum

```bash
curl -fsSL https://dl.k8s.io/release/stable.txt
curl -fLo kubectl "https://dl.k8s.io/release/v1.38.0/bin/linux/amd64/kubectl"
curl -fLo kubectl.sha256 "https://dl.k8s.io/release/v1.38.0/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
aws --version
```

Observed / verified: kubectl: OK; client v1.38.0, Kustomize v5.8.3; AWS CLI 2.44.8 installed.

## 2. AWS IAM and client authentication

### Create IAM user and group in AWS CloudShell

```bash
aws sts get-caller-identity
aws iam create-user --user-name kops101
aws iam create-group --group-name kops-admins101
aws iam add-user-to-group --user-name kops101 --group-name kops-admins101
aws iam get-group --group-name kops-admins101 --query 'Users[].UserName' --output table
```

Observed / verified: CloudShell was signed in as root of account 107859012983. User kops101 and group kops-admins101 created; membership verified.

### Attach the seven lab IAM policies

```bash
GROUP=kops-admins101
for POLICY in AmazonEC2FullAccess AmazonRoute53FullAccess AmazonS3FullAccess IAMFullAccess AmazonVPCFullAccess AmazonSQSFullAccess AmazonEventBridgeFullAccess; do
aws iam attach-group-policy --group-name "$GROUP" --policy-arn "arn:aws:iam::aws:policy/$POLICY" || break
done
aws iam list-attached-group-policies --group-name kops-admins101 --query 'AttachedPolicies[].PolicyName' --output table
```

Observed / verified: All seven policies shown. These are broad lab permissions, not least privilege.

### Authenticate Ubuntu client

```bash
# Access key for kops101 was created privately in CloudShell.
aws configure --profile kops101
aws sts get-caller-identity --profile kops101
```

Observed / verified: Identity ARN arn:aws:iam::107859012983:user/kops101 confirmed. No credentials reproduced.

## 3. DNS delegation

### Create Route 53 public hosted zone

```bash
aws route53 list-hosted-zones --profile kops101 --output table
aws route53 create-hosted-zone --name k8s.myforest5.com --caller-reference "kops101-$(date +%s)" --profile kops101 --output json
```

Observed / verified: Initially no zones; hosted zone Z06340482FCZZZBK3NDXQ created.

In WordPress.com DNS records, four NS records were added with name k8s (not to the root domain nameserver settings): ns-510.awsdns-63.com; ns-1826.awsdns-36.co.uk; ns-1184.awsdns-20.org; ns-685.awsdns-21.net.

### Verify delegated nameservers

dig NS k8s.myforest5.com +short

Observed / verified: All four Route 53 nameservers returned. Parent WordPress.com nameservers retained.

## 4. S3 state and OIDC discovery

### Create private state bucket

```bash
export AWS_PROFILE=kops101
export AWS_REGION=eu-west-1
export NAME=k8s.myforest5.com
export BUCKET=myforest5-kops-state-107859012983
export KOPS_STATE_STORE=s3://$BUCKET
aws s3api head-bucket --bucket "$BUCKET"
aws s3api create-bucket --bucket "$BUCKET" --region "$AWS_REGION" --create-bucket-configuration LocationConstraint="$AWS_REGION"
aws s3 ls
aws s3api put-bucket-versioning --bucket "$BUCKET" --versioning-configuration Status=Enabled
aws s3api put-bucket-encryption --bucket "$BUCKET" --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
aws s3api get-bucket-versioning --bucket "$BUCKET"
aws s3api get-bucket-encryption --bucket "$BUCKET"
```

Observed / verified: Initial head-bucket 404; bucket created and listed; versioning Enabled; AES256 server-side encryption verified.

### Create separate OIDC bucket

```bash
export OIDC_BUCKET=myforest5-kops-oidc-107859012983
aws s3api create-bucket --bucket "$OIDC_BUCKET" --region eu-west-1 --create-bucket-configuration LocationConstraint=eu-west-1 --object-ownership BucketOwnerPreferred
aws s3api head-bucket --bucket "$OIDC_BUCKET"
aws s3api get-public-access-block --bucket "$OIDC_BUCKET"
aws s3control get-public-access-block --account-id 107859012983
```

Observed / verified: OIDC bucket created; initial bucket-level BlockPublicAcls/IgnorePublicAcls/BlockPublicPolicy/RestrictPublicBuckets all true; no account-level block configuration found.

### Configure OIDC discovery public read policy

```bash
aws s3api put-public-access-block --bucket "$OIDC_BUCKET" --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false
cat > ~/kops-oidc-policy.json <<'EOF'
{
"Version": "2012-10-17",
"Statement": [{"Sid":"PublicReadOIDCDiscovery","Effect":"Allow","Principal":"*","Action":"s3:GetObject","Resource":"arn:aws:s3:::myforest5-kops-oidc-107859012983/k8s.myforest5.com/discovery/*"}]
}
```

EOF

```bash
aws s3api put-bucket-policy --bucket "$OIDC_BUCKET" --policy file://$HOME/kops-oidc-policy.json
aws s3api get-bucket-policy --bucket "$OIDC_BUCKET" --query Policy --output text | jq .
export KOPS_DISCOVERY_STORE="s3://myforest5-kops-oidc-107859012983/k8s.myforest5.com/discovery"
echo "$KOPS_DISCOVERY_STORE"
```

Observed / verified: Public-read policy for discovery prefix verified. ACLs remain blocked. The kOps-generated path adds /k8s.myforest5.com beneath this prefix. Never put secrets there.

## 5. Region, SSH, configuration

### Check zones and create SSH key

```bash
aws ec2 describe-availability-zones --region eu-west-1 --query 'AvailabilityZones[?State==`available`].[ZoneName]' --output table
ls -l ~/.ssh/*.pub
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C "kops101-client"
ls -l ~/.ssh/id_ed25519*
```

Observed / verified: Zones eu-west-1a/b/c available. SSH private file mode 600, public mode 644. Private key excluded from this document.

### Verify environment and empty state

```bash
echo "AWS Profile: $AWS_PROFILE"
echo "AWS Region: $AWS_REGION"
echo "Cluster Name: $NAME"
echo "State Store: $KOPS_STATE_STORE"
kops get clusters
```

Observed / verified: All variables correct. Initially: Error: no clusters found.

### Verify chosen instance offering

```bash
aws ec2 describe-instance-type-offerings --location-type availability-zone --filters Name=location,Values=eu-west-1a Name=instance-type,Values=m7i-flex.large --query 'InstanceTypeOfferings[].InstanceType' --output table
kops create cluster --help | grep -E 'discovery-store|control-plane-size|node-size|node-count|dns-zone|networking|ssh-public-key'
```

Observed / verified: m7i-flex.large offered in eu-west-1a. Chosen: 1 control plane and 2 workers, all m7i-flex.large.

### Generate and review initial dry-run YAML

```bash
kops create cluster --name="$NAME" --cloud=aws --zones=eu-west-1a --control-plane-zones=eu-west-1a --control-plane-size=m7i-flex.large --node-size=m7i-flex.large --node-count=2 --networking=cilium --dns-zone=k8s.myforest5.com --discovery-store="$KOPS_DISCOVERY_STORE" --ssh-public-key="$HOME/.ssh/id_ed25519.pub" --dry-run -o yaml > ~/kops-cluster-preview.yaml
ls -lh ~/kops-cluster-preview.yaml
cat ~/kops-cluster-preview.yaml
```

Observed / verified: 2.5 KB YAML; Kubernetes 1.37.4; public subnet 172.20.0.0/16; API and SSH initially 0.0.0.0/0 and ::/0. Corrected before registration.

### Restrict API and SSH ingress; regenerate secure YAML

```bash
curl -4 -fsSL https://checkip.amazonaws.com
kops create cluster --name="$NAME" --cloud=aws --zones=eu-west-1a --control-plane-zones=eu-west-1a --control-plane-size=m7i-flex.large --node-size=m7i-flex.large --node-count=2 --networking=cilium --dns-zone=k8s.myforest5.com --discovery-store="$KOPS_DISCOVERY_STORE" --ssh-public-key="$HOME/.ssh/id_ed25519.pub" --admin-access=109.76.238.1/32 --ssh-access=109.76.238.1/32 --dry-run -o yaml > ~/kops-cluster-secure.yaml
grep -A 2 -E 'kubernetesApiAccess:|sshAccess:' ~/kops-cluster-secure.yaml
```

Observed / verified: Home public IPv4 109.76.238.1 at time of setup. Both access lists restricted to /32.

Troubleshooting: kubectl apply --dry-run=client failed against localhost:8080 because no Kubernetes API server existed yet. kops create -f ... --dry-run failed because that flag is unsupported; no resources were registered by those failed commands.

### Register configuration (no EC2 yet)

```bash
kops create -f ~/kops-cluster-secure.yaml
kops get clusters
```

Observed / verified: Cluster, two instance groups and SSH credential created in kOps state store; cluster listing showed k8s.myforest5.com, aws, eu-west-1a.

## 6. Storage optimisation and deployment

### First infrastructure preview

```bash
kops update cluster --name k8s.myforest5.com
```

Observed / verified: 114/114 planning tasks, proposed 3 m7i-flex.large nodes; default 64 GiB control-plane root, 128 GiB per worker root, and two 20 GiB etcd volumes. CA private key warning appeared before initial CA generation.

### Edit instance group root volumes

```bash
kops create cluster --help | grep -E 'node-volume-size|control-plane-volume-size'
# Attempt with --set failed: field spec.rootVolumeSize not found in *InstanceGroup
EDITOR=nano kops edit ig control-plane-eu-west-1a --name k8s.myforest5.com
# In spec add: rootVolumeSize: 40
kops get ig control-plane-eu-west-1a --name k8s.myforest5.com -o yaml | grep -E 'machineType:|rootVolumeSize:'
EDITOR=nano kops edit ig nodes-eu-west-1a --name k8s.myforest5.com
# In spec add: rootVolumeSize: 40
kops get ig nodes-eu-west-1a --name k8s.myforest5.com -o yaml | grep -E 'machineType:|rootVolumeSize:'
```

Observed / verified: Both instance groups showed m7i-flex.large and rootVolumeSize 40. No AWS EC2 resources were applied by the edit.

### Final preview and deployment

```bash
kops update cluster --name k8s.myforest5.com 2>&1 | tee ~/kops-update-preview.log
kops update cluster --name k8s.myforest5.com --yes --admin
```

Observed / verified: Final preview 114/114 tasks; launch templates RootVolumeSize 40 for both groups; two 20 GiB etcd volumes. Deployment completed 114/114, generated CA certificates, pre-created DNS, exported kubeconfig and set kubectl context.

## 7. Cluster validation and AWS inventory

### Validate cluster

```bash
kops validate cluster --wait 10m
```

Observed / verified: Initial retries showed node NotReady and pending Cilium, CoreDNS, EBS CSI, termination handler pods. Later all 3 nodes Ready and final message: Your cluster k8s.myforest5.com is ready.

### Read-only AWS inventory

```bash
aws ec2 describe-instances --region eu-west-1 --filters "Name=tag:KubernetesCluster,Values=k8s.myforest5.com" --query 'Reservations[].Instances[].[InstanceId,InstanceType,State.Name,PrivateIpAddress,PublicIpAddress]' --output table
aws autoscaling describe-auto-scaling-groups --region eu-west-1 --query 'AutoScalingGroups[?contains(AutoScalingGroupName, `k8s.myforest5.com`)].[AutoScalingGroupName,MinSize,MaxSize,DesiredCapacity]' --output table
aws ec2 describe-volumes --region eu-west-1 --filters "Name=tag:KubernetesCluster,Values=k8s.myforest5.com" --query 'Volumes[].[VolumeId,Size,VolumeType,State,Encrypted]' --output table
```

Observed / verified: 3 running m7i-flex.large instances, ASGs desired 1 and 2, 5 in-use encrypted gp3 volumes totalling 160 GiB.

Worker i-05ee8fe593438fec6: 172.20.136.244 private, 18.201.10.180 public.

Worker i-0dad8cea392a12f41: 172.20.44.210 private, 34.247.107.49 public.

Control plane i-09ac222985787b9d7: 172.20.78.193 private, 52.50.239.82 public.

EBS: vol-00cc7a97ef08236ca 20 GiB; vol-0e3ff771facb5fb5a 40 GiB; vol-011b76d28a6782276 40 GiB; vol-040a26d9c17d6807c 20 GiB; vol-00709efe65d684a6b 40 GiB.

### Verify Kubernetes nodes and system pods

```bash
kubectl get nodes -o wide
kubectl get pods -n kube-system
```

Observed / verified: All three nodes Ready on Kubernetes v1.37.4, Ubuntu 24.04.5 LTS, containerd 2.3.6. All 21 listed kube-system pods Running with ready container counts, including Cilium, CoreDNS, EBS CSI, etcd, API server, controller manager, scheduler.

## 8. Outstanding actions and safeguards

Sample nginx-demo deployment was suggested but has NOT been run in the shared output.

Keep the SSH private key and AWS access key secure. Public IP 109.76.238.1 may change; review ingress rules when it does.

Free Tier eligible does not mean unlimited free use. Monitor EC2, 160 GiB EBS, public IPv4, S3 and Route 53 costs/credits.

Single-AZ, single-control-plane cluster is not high availability.

For longer-term use, reduce broad IAM permissions and plan backup, upgrade and teardown procedures.

Reference: https://github.com/kubernetes/kops/blob/master/docs/getting_started/aws.md

## 9. Nginx deployment and validation

#### Deploy and check rollout

```bash
kubectl create deployment nginx-demo --image=nginx:stable
kubectl rollout status deployment/nginx-demo --timeout=180s
kubectl get pods -o wide
```

Observed: deployment.apps/nginx-demo created; rollout successfully completed. Pod nginx-demo-7dfd846795-j2thj was 1/1 Running with zero restarts, IP 100.96.2.65, scheduled on worker i-05ee8fe593438fec6.

#### Local tunnel and browser test

```bash
kubectl port-forward deployment/nginx-demo 8080:80
# In another Ubuntu terminal:
curl -I http://localhost:8080
# Or Windows PowerShell:
curl.exe -I http://localhost:8080
```

Observed: Windows curl.exe returned HTTP/1.1 200 OK, Server: nginx/1.30.9; Windows browser displayed the default Welcome to nginx page. Ctrl+C stopped the temporary tunnel without deleting the pod. PowerShell 5.1 curl is an alias for Invoke-WebRequest; use curl.exe.

#### Inspect all pods and nodes

```bash
kubectl get pods -A -o wide
kubectl get nodes
kubectl get nodes -o wide
```

Troubleshooting: kubectl get pods -A wide failed because wide needs -o; correct form is -A -o wide. All three nodes remained Ready.

## 10. Network and cluster IP reference

#### Cluster API and services

```bash
kubectl cluster-info
kubectl get svc -A -o wide
```

Observed API endpoint: https://api.k8s.myforest5.com. Kubernetes Service ClusterIP 100.64.0.1:443; CoreDNS/kube-dns ClusterIP 100.64.0.10:53 UDP/TCP (and 9153/TCP). EBS CSI Service IPs: controller 100.70.101.60; attacher 100.70.71.142; liveness 100.68.209.172; provisioner 100.64.101.111; resizer 100.64.227.108; snapshotter 100.65.158.131. These are internal Service IPs, not the EC2 addresses.

#### Nginx Service not yet created

```bash
kubectl get svc -A -o wide
# Proposed but not confirmed as executed:
kubectl expose deployment nginx-demo --name=nginx-service --port=80 --target-port=80 --type=ClusterIP
```

No nginx-service was shown in the supplied Service inventory. Do not mark it as deployed until verified. A ClusterIP Service does not provision an AWS Load Balancer.

## 11. Helm installation and Headlamp deployment

#### Install Helm 3 on Client101

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
less get_helm.sh
./get_helm.sh
helm version
```

Observed: checksum verification succeeded, helm installed into /usr/local/bin/helm; helm version v3.22.2. A mistyped heml version failed harmlessly.

#### Repository and Helm chart

```bash
helm repo add headlamp https://kubernetes-sigs.github.io/headlamp/
helm repo update
helm search repo headlamp/headlamp
```

Observed: repository added and updated; chart 0.47.0, app 0.47.0.

#### Install and inspect Headlamp

```bash
helm install headlamp headlamp/headlamp --namespace headlamp --create-namespace --version 0.47.0
kubectl get pods -n headlamp
kubectl get svc -n headlamp
```

Observed: Helm release headlamp, revision 1, status deployed. Pod headlamp-5bcc7bb7d9-wl8lj 1/1 Running; Service headlamp ClusterIP 100.69.222.188, 80/TCP, no external IP.

#### Browser tunnel

```bash
kubectl port-forward -n headlamp svc/headlamp 8081:80
```

Initial browser access on localhost:8080 displayed Nginx; port 8081 separated Headlamp from the earlier Nginx test. Windows browser reached http://localhost:8081 and displayed the Headlamp token login screen. Keep port-forward running in Terminal 1.

## 12. Headlamp authentication and least-privilege RBAC

#### Read-only account

```bash
kubectl create serviceaccount headlamp-viewer -n headlamp
kubectl create clusterrolebinding headlamp-viewer --clusterrole=view --serviceaccount=headlamp:headlamp-viewer
kubectl create token headlamp-viewer -n headlamp --duration=1h
```

The read-only account setup was instructed; successful login and namespace/workload views were subsequently shown. Paste the token into Headlamp locally; never share or document the token. Token lifetime is subject to API-server limits. Built-in view role excludes secrets and some cluster-scoped resources.

#### Fix Nodes permission

```bash
kubectl create clusterrole headlamp-node-reader --verb=get,list,watch --resource=nodes
kubectl create clusterrolebinding headlamp-node-reader --clusterrole=headlamp-node-reader --serviceaccount=headlamp:headlamp-viewer
kubectl auth can-i list nodes --as=system:serviceaccount:headlamp:headlamp-viewer
```

Observed: both RBAC objects created; can-i returned yes. The warning that nodes are not namespace-scoped was informational. After refresh, Headlamp Nodes page displayed all 3 Ready nodes.

#### Multiple Ubuntu terminals

```bash
kubectl port-forward -n headlamp svc/headlamp 8081:80
# Open another Ubuntu WSL tab, or from Windows PowerShell run: wsl
kubectl config current-context
kubectl get nodes
```

Keep the first terminal occupied by the port-forward; use a second WSL terminal for kubectl. Expected context k8s.myforest5.com. Do not install kubectl again.

## 13. Headlamp Web UI validation

#### Verified UI views

```bash
kubectl get pods -A -o wide
kubectl get nodes -o wide
```

Screenshots confirmed 5 Active namespaces (headlamp, default, kube-node-lease, kube-public, kube-system), 3 Ready nodes, and Workloads summary of 23 healthy pods, 8 running deployments, 8 ReplicaSets, 4 DaemonSets. Nginx and Headlamp each appeared 1/1 Running on worker i-05ee8fe593438fec6. Workloads overview also displayed two permission notices; some cluster-scoped views are still limited by read-only RBAC. Event warnings were largely from initial startup and should be assessed by age and current status.

#### What Headlamp manages

```bash
kubectl get deployments -A
kubectl get pods -A
kubectl get svc -A
```

Headlamp is a Kubernetes API UI. With headlamp-viewer it can inspect permitted nodes, pods, deployments, services, events and some logs; it cannot create/delete/scale workloads without additional RBAC. It does not replace kOps for infrastructure, AWS Console for EC2/IAM/billing, or kubectl/Helm for automation.

## 14. Final status and operational safeguards

#### Final checkpoint

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
helm list -n headlamp
kubectl auth can-i list nodes --as=system:serviceaccount:headlamp:headlamp-viewer
```

Verified through supplied outputs and screenshots: 3 Ready nodes; nginx-demo deployed; HTTP 200 OK and browser welcome page; Headlamp 0.47.0 installed; browser access at localhost:8081; read-only account node listing fixed. Do not confuse the internal Service IPs with the API DNS or EC2 IPs.

#### Security and costs

```bash
kubectl get svc -A
```

Keep access tokens, SSH keys and AWS credentials private. Do not publish Headlamp publicly without proper authentication and TLS. Monitor EC2, gp3 volumes, public IPv4 and supporting AWS services. Cluster remains single AZ and single control plane.

## 15. Tailscale private remote access: account and policy

Goal: authorised tailnet administrators access Headlamp over private HTTPS. No public AWS LoadBalancer, Funnel, or publicly exposed Headlamp Service.

Windows host client101 joined the tailnet (100.69.111.110). Ubuntu Client101 runs in WSL2; Tailscale client was installed on Windows, not in WSL2.

#### Tailscale policy configured

```bash
{
  "tagOwners": {
    "tag:k8s-operator": ["autogroup:admin"],
    "tag:k8s": ["tag:k8s-operator"]
  },
  "grants": [
    {"src": ["autogroup:admin"], "dst": ["tag:k8s"], "ip": ["tcp:443"]}
  ],
  "ssh": [
    {"action": "check", "src": ["autogroup:member"], "dst": ["autogroup:self"], "users": ["autogroup:nonroot", "root"]}
  ]
}
```

The default unrestricted * to * grant was removed. The screenshot of Tailscale Policies showed only autogroup:admin -> tag:k8s -> tcp:443. This is a configured restriction; denial from a separate non-admin device has not been tested.

Tailscale HTTPS Certificates were enabled. The user created an OAuth trust credential tagged tag:k8s-operator with General/Services Write, Devices/Core Write, and Keys/Auth Keys Write. Never include OAuth client IDs, secrets, or tokens in documentation.

## 16. Install and troubleshoot Tailscale Kubernetes Operator

#### Helm repository and chart

```bash
helm repo add tailscale https://pkgs.tailscale.com/helmcharts
helm repo update
helm search repo tailscale/tailscale-operator
# Observed chart/app: 1.106.6 / v1.106.6
```

Helm release tailscale-operator in namespace tailscale, revision 1, initially deployed but Operator pod was 0/1 Error. Log: creating operator authkey: not found (404).

#### Corrected credentials and restarted operator

```bash
# Enter credentials interactively; do not paste them into shared transcripts.
read -r -p "New OAuth Client ID: " TS_CLIENT_ID
read -r -s -p "New OAuth Client Secret: " TS_CLIENT_SECRET
echo
kubectl create secret generic operator-oauth -n tailscale \
  --from-literal=client_id="$TS_CLIENT_ID" \
  --from-literal=client_secret="$TS_CLIENT_SECRET" \
  --dry-run=client -o yaml | kubectl apply -f -
unset TS_CLIENT_ID TS_CLIENT_SECRET
kubectl get secret operator-oauth -n tailscale
kubectl rollout restart deployment/operator -n tailscale
kubectl get pods -n tailscale
```

Observed: operator-oauth Opaque Secret with 2 data keys; apply annotation warning was informational. After restart operator-65bbb8df9c-dzvv5 became 1/1 Running, zero restarts. Tailscale Machines showed tailscale-operator connected at 100.84.10.71 with tag:k8s-operator.

Caution: original Helm installation used --set-string oauth.clientSecret and may retain old credential material in Helm release metadata. Rotate/revoke the old OAuth client after confirming the new one works, and review Helm-managed Secret ownership before future upgrades. Do not publish Helm values or Secret data.

## 17. Expose Headlamp privately using Tailscale HTTPS Ingress

Existing Headlamp Service: headlamp namespace, ClusterIP 100.69.222.188, port 80/TCP, no external IP.

```bash
cat <<'EOF' > headlamp-tailscale-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: headlamp-tailscale
  namespace: headlamp
spec:
  ingressClassName: tailscale
  tls:
    - hosts:
        - headlamp-admin
  rules:
    - host: headlamp-admin
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: headlamp
                port:
                  number: 80
EOF
kubectl apply -f headlamp-tailscale-ingress.yaml
kubectl get ingress -n headlamp
kubectl get pods -n tailscale
```

Observed: Ingress headlamp-tailscale, class tailscale, hostname headlamp-admin.tail3cb151.ts.net, ports 80 and 443. Proxy pod ts-headlamp-tailscale-7h2s9-0 and Operator pod both 1/1 Running. Browser screenshots verified private HTTPS Headlamp token login and authenticated UI.

Tailscale Machines showed headlamp-admin connected, tag:k8s, Tailscale IP 100.108.99.102. Windows browser reached https://headlamp-admin.tail3cb151.ts.net. Tailscale policy limits tcp:443 to autogroup:admin; no public AWS LoadBalancer was created.

## 18. Headlamp RBAC: viewer and full lab administration

Existing headlamp-viewer remains read-only, with built-in view ClusterRole and separate headlamp-node-reader get/list/watch nodes permission. The Headlamp pod ServiceAccount headlamp was checked: wildcard all namespaces, list Secrets in headlamp, and create ClusterRoleBindings all returned no.

#### Separate cluster administrator login for the lab

```bash
kubectl create serviceaccount headlamp-admin -n headlamp
kubectl create clusterrolebinding headlamp-admin \
  --clusterrole=cluster-admin \
  --serviceaccount=headlamp:headlamp-admin
kubectl create token headlamp-admin -n headlamp --duration=1h
```

The above commands were provided to enable full access. Subsequent screenshots demonstrate successful create, scale and delete actions in Headlamp, but the exact admin token identity was not independently displayed. Keep tokens private. cluster-admin is unrestricted Kubernetes API access; this is a lab choice, not a production recommendation.

In Headlamp, log out of viewer, authenticate with the temporary admin token, and use Workloads, Network, Storage, Security and Configuration menus for authorised actions. Tailscale admin controls network reachability, while Kubernetes RBAC controls API operations.

## 19. Verified Headlamp UI administration exercise

#### Create nginx-ui-test from the Web UI

```bash
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-ui-test
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-ui-test
  template:
    metadata:
      labels:
        app: nginx-ui-test
    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - containerPort: 80
```

In Headlamp: + Create -> YAML -> apply manifest. Screenshot confirmed nginx-ui-test in default namespace, 1/1 pods, Available, nginx:stable.

#### Scale and delete

In Workloads -> Deployments, selected nginx-ui-test and scaled from 1 to 5 replicas. Screenshot confirmed 5/5 pods, 5 replicas, Available. Then deleted nginx-ui-test through the UI. Final screenshot no longer showed nginx-ui-test; nginx-demo, headlamp and tailscale operator remained 1/1 Available.

The create, scale and delete workflow verifies effective write access to Deployments in the default namespace. It does not prove every cluster-wide administrative permission. No nginx-service creation was confirmed.

## 20. Final verification and follow-up safeguards

```bash
kubectl get nodes -o wide
kubectl get pods -n tailscale
kubectl get ingress -n headlamp
kubectl get svc headlamp -n headlamp
kubectl auth can-i create deployments --as=system:serviceaccount:headlamp:headlamp-admin -n default
kubectl auth can-i '*' '*' --as=system:serviceaccount:headlamp:headlamp-admin --all-namespaces
```

Latest Headlamp screenshot showed 3/3 Ready nodes, 25/25 requested pods, 6 CPU units and 22.78 GB memory. A BackOff warning for the earlier failing operator pod was historical; the replacement Operator was running.

Follow-up: test denial from a separate non-admin Tailscale member; review and revoke superseded OAuth credentials; check Helm release metadata; prefer individual identity/OIDC and least privilege for production. This single-AZ kOps lab is not a highly available production platform.

## 21. Helm chart lifecycle test: installation, upgrade, rollback and cleanup

On Ubuntu Client101, Helm v3.22.2 was used to create a local chart. The chart passed lint with 0 failed charts; the optional icon recommendation was informational.

```bash
helm create nginx-lab
ls -la nginx-lab
helm lint ./nginx-lab
```

The following temporary release was deployed in default. Helm revision 1 deployed successfully and the nginx-helm-test-nginx-lab pod was 1/1 Running. The original nginx-demo was unaffected.

```bash
helm install nginx-helm-test ./nginx-lab \
  --namespace default \
  --set replicaCount=1 \
  --set image.repository=nginx \
  --set image.tag=stable \
  --set service.type=ClusterIP
helm list -n default
kubectl get pods -n default
```

Upgraded the release from 1 to 2 replicas, preserving existing values. Helm history showed revision 2 deployed; Kubernetes showed 2/2 Ready.

```bash
helm upgrade nginx-helm-test ./nginx-lab \
  --namespace default --reuse-values \
  --set replicaCount=2 --wait --timeout 180s
helm history nginx-helm-test -n default
kubectl get deployments -n default
```

Rolled back to revision 1. Helm created revision 3 (Rollback to 1) and the Deployment returned to 1/1 Ready.

```bash
helm rollback nginx-helm-test 1 --namespace default --wait --timeout 180s
helm history nginx-helm-test -n default
kubectl get deployments -n default
```

Uninstalled the temporary release to conserve cluster capacity. helm list -n default returned no releases, and only nginx-demo remained in default at 1/1 Ready. Local chart files remain on Client101 unless manually removed.

```bash
helm uninstall nginx-helm-test -n default
helm list -n default
kubectl get deployments -n default
```

## 22. Kubernetes self-healing test

Original nginx-demo pod nginx-demo-7dfd846795-j2thj was 1/1 Running, zero restarts, IP 100.96.2.65, on worker i-05ee8fe593438fec6.

```bash
kubectl get pods -n default -o wide
kubectl delete pod nginx-demo-7dfd846795-j2thj -n default
kubectl get pods -n default -o wide
```

Observed: deletion succeeded; replacement nginx-demo-7dfd846795-9fw2j appeared 1/1 Running, zero restarts, age 5s, IP 100.96.2.12, on the same worker i-05ee8fe593438fec6. The Deployment itself was not deleted. This verified automatic replica replacement.

## 23. Final verified cluster state and cost-aware handoff

```bash
kubectl get nodes
kubectl get pods -A
helm list -A
```

All three nodes Ready on Kubernetes v1.37.4: control plane i-09ac222985787b9d7, workers i-05ee8fe593438fec6 and i-0dad8cea392a12f41. All 25 listed pods were Running and their containers Ready. This included nginx-demo replacement, Headlamp, Cilium, CoreDNS, EBS CSI, Kubernetes control plane components, Tailscale Operator and Headlamp Tailscale proxy.

Helm list -A showed exactly two deployed releases: headlamp in headlamp, revision 1, chart headlamp-0.47.0, app 0.47.0; and tailscale-operator in tailscale, revision 1, chart tailscale-operator-1.106.6, app v1.106.6. The temporary nginx-helm-test release had been removed.

All three learning exercises completed: Helm lifecycle (install/upgrade/rollback/uninstall), Nginx pod self-healing, and final validation. No additional EC2, EBS or public LoadBalancer was requested for these tests.

Cost caution: the 3 m7i-flex.large instances, 160 GiB gp3 EBS, public IPv4 and supporting AWS services can continue consuming credits while provisioned. Actual credit balance and AWS charges were not supplied. No kOps teardown has been executed or confirmed. Do not manually terminate kOps-managed EC2 instances; preserve documentation and plan a deliberate kOps deletion with inventory review when finished.

---

# Post-lab teardown and next project

The following updates supersede the earlier cost and cluster-running status notes.

## 24. kOps cluster teardown — COMPLETED

**Destructive operation:** The following command was run only after reviewing the kOps deletion preview:

```bash
export AWS_PROFILE=kops101
export KOPS_STATE_STORE=s3://myforest5-kops-state-107859012983
kops delete cluster --name k8s.myforest5.com --state "$KOPS_STATE_STORE" --yes
```

The command reported `Deleted cluster: "k8s.myforest5.com"`. Temporary AWS dependency warnings were retried and resolved by kOps. The deletion covered the three EC2 instances, Auto Scaling Groups, launch templates, two etcd EBS volumes, cluster VPC and networking, roles and associated records.

Follow-up verification:

```bash
aws ec2 describe-instances --region eu-west-1 \
  --filters 'Name=tag:KubernetesCluster,Values=k8s.myforest5.com' \
  --query 'Reservations[].Instances[].[InstanceId,State.Name]' --output table

aws ec2 describe-volumes --region eu-west-1 \
  --filters 'Name=tag:KubernetesCluster,Values=k8s.myforest5.com' \
  --query 'Volumes[].[VolumeId,State,Size]' --output table
```

All three instance IDs showed **terminated**. The cluster-tagged EBS volume query returned no rows. This does not by itself audit unrelated or untagged AWS resources.

## 25. S3 state and OIDC cleanup — COMPLETED

The state bucket initially showed **0 current objects**, but version history contained **80 object versions and 76 delete markers** (156 entries total). Those entries were prepared with `list-object-versions` and `jq`, then deleted using `aws s3api delete-objects`. A subsequent listing showed no versions or markers.

Both buckets were then deleted:

```bash
aws s3api delete-bucket --bucket myforest5-kops-state-107859012983 --region eu-west-1 --profile kops101
aws s3api delete-bucket --bucket myforest5-kops-oidc-107859012983 --region eu-west-1 --profile kops101
aws s3 ls --profile kops101
```

**Verified result:** `aws s3 ls --profile kops101` returned no buckets.

## 26. DNS delegation and Route 53 cleanup — COMPLETED

The user confirmed removal of the obsolete `k8s.myforest5.com` NS delegation from WordPress.com DNS. The main `myforest5.com` domain was not targeted.

Before hosted-zone deletion, Route 53 contained only default `NS` and `SOA` records. The zone was deleted:

```bash
aws route53 delete-hosted-zone --id Z06340482FCZZZBK3NDXQ --profile kops101
aws route53 list-hosted-zones --profile kops101 --output table
aws route53 wait resource-record-sets-changed \
  --id /change/C1006827TJIQV6DLPUAP --profile kops101
aws route53 get-change --id /change/C1006827TJIQV6DLPUAP \
  --profile kops101 --query 'ChangeInfo.Status' --output text
```

**Verified result:** Hosted-zone listing was empty; change status was **INSYNC**.

## 27. AWS credits and final cost review

The AWS Credits screenshot displayed:

| Credit metric | Amount |
| --- | ---: |
| Total available credit | $120.00 |
| Estimated remaining | $116.13 |
| Estimated used | $3.87 |
| Finalised used at screenshot time | $0.00 |

The screenshot also showed **2 active credits**; one visible $20 credit had an expiration date of **19 December 2027**. These are time-specific dashboard figures, not a final invoice. The AWS console notes that estimates update approximately every 24 hours.

**Remaining operational check:** Review AWS Bills / Cost Explorer for any charges already incurred and any unrelated or untagged resources. Cluster teardown does not guarantee a zero account bill.

## 28. Lessons learned and future on-premises direction

- kOps managed the AWS cluster lifecycle; Helm managed Kubernetes application releases; Kubernetes controllers provided pod self-healing.
- Helm is not a substitute for cluster provisioning, infrastructure management, backup or security governance.
- Proposed next project: an enterprise-style Kubernetes environment on Hyper-V using multiple control-plane VMs, workers, kubeadm, Cilium, GitOps, monitoring and tested backups.
- Initial Hyper-V host assessment: 24 logical processors, approximately 93.6 GiB RAM, and approximately 504.1 GiB free on drive E:. Actual VM inventory and host configuration still need confirmation.
- A single physical Hyper-V host can demonstrate logical HA, but cannot provide resilience to failure of that host.

## Final status checklist

- [x] Helm install / upgrade / rollback / uninstall
- [x] Nginx pod self-healing
- [x] Cluster health validation
- [x] kOps cluster deleted
- [x] EC2 termination verified
- [x] Cluster-tagged EBS absence verified
- [x] kOps state and OIDC S3 buckets deleted
- [x] WordPress.com subdomain delegation removed (user confirmed)
- [x] Route 53 zone deleted and `INSYNC`
- [ ] Final AWS billing / unrelated-resource audit
- [ ] Hyper-V host and existing-VM inventory for next project


## 29. Hyper-V enterprise-style Kubernetes planning — NOT YET DEPLOYED

The next project is an on-premises Hyper-V Kubernetes environment. **No new cluster or VM provisioning has been confirmed.** A proposed six-VM design uses three kubeadm control-plane VMs with stacked etcd and three worker VMs; an API load balancer, Cilium, on-premises service load balancing, persistent storage, GitOps, RBAC, monitoring and tested backups would be configured in later stages. This is a design proposal, not an installed platform.

### Host discovery results

| Check | Observed |
| --- | --- |
| Manufacturer / model | Micro Computer (HK) Tech Limited / AI Series |
| Logical processors | 24 |
| Physical memory | 100,521,586,688 bytes (~93.6 GiB) |
| Drive C: free / capacity | 227,076,517,888 / 994,169,581,568 bytes |
| Drive E: free / capacity | 541,251,899,392 / 1,001,359,667,200 bytes |
| Virtual switches | External (External), Default Switch (Internal), WSL (Hyper-V firewall) (Internal) |
| Get-VMHost | Failed because VMware PowerCLI Get-VMHost was selected; not evidence that Hyper-V is broken |

### Outstanding read-only Hyper-V inventory

```powershell
Get-Command Get-VMHost -All | Select-Object Name,Source
Hyper-V\Get-VMHost | Select-Object ComputerName,VirtualMachinePath,VirtualHardDiskPath
Hyper-V\Get-VM | Select-Object Name,State,Generation,ProcessorCount,MemoryAssigned
```

**Architecture caveat:** Three control-plane VMs on one physical Hyper-V host provide control-plane redundancy only at the VM level; failure of that host still takes down all VMs. Production physical HA requires separate failure domains, a resilient API endpoint, storage, network and backup design.

## Historical evidence and verification rules

- Commands in sections 1–23 reflect the original Word document, including some exploratory or failed commands. Read their adjacent “Observed” and “Troubleshooting” notes before reuse.
- The user confirmed WordPress.com subdomain delegation removal, but the parent DNS change was not independently queried after removal.
- The AWS credit screenshot is a point-in-time estimate, not a guarantee of zero billing.
- Review remaining AWS IAM user/group permissions, any stale Tailscale machines or OAuth clients, and the AWS Bills page separately; those cleanups were not verified in the conversation.
