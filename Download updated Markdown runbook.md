# Kubernetes Lab Runbook — Verified Addendum and Teardown

**Scope:** AWS kOps lab `k8s.myforest5.com`, Helm lifecycle testing, Kubernetes self-healing, final validation and subsequent AWS cleanup.  
**Status:** Lab successfully tested and deleted.  
**Important:** This Markdown file reconstructs the verified updates from the conversation. It is **not** a verbatim conversion of the earlier Word/HTML runbook, which was not available as an editable source here. Append or merge these sections with the original runbook to retain earlier installation instructions.

## Lab environment reference

| Item | Value |
| --- | --- |
| AWS account | `107859012983` |
| AWS CLI profile | `kops101` |
| AWS region / availability zone | `eu-west-1` / `eu-west-1a` |
| Cluster | `k8s.myforest5.com` |
| Kubernetes version | `v1.37.4` |
| kOps state store (deleted) | `s3://myforest5-kops-state-107859012983` |
| OIDC bucket (deleted) | `myforest5-kops-oidc-107859012983` |
| Route 53 hosted zone (deleted) | `Z06340482FCZZZBK3NDXQ` |
| Nodes | One control plane and two workers, all `m7i-flex.large` |
| Management tools | `kubectl`, Helm, Headlamp, Tailscale |

## 21. Helm lifecycle test and cleanup — PASSED

Test release: `nginx-helm-test` in namespace `default`, chart `nginx-lab-0.1.0`.

1. Initial Helm install: revision **1**, one Nginx replica.
2. Upgrade: revision **2**, deployment scaled to **2/2 Ready**.
3. Rollback to revision 1: created revision **3**, returning to **1/1 Ready**.
4. Uninstall: temporary Helm release removed; original `nginx-demo` deployment remained **1/1 Ready**.

Representative commands used:

```bash
helm history nginx-helm-test -n default
kubectl get deployments -n default
helm rollback nginx-helm-test 1 --namespace default --wait --timeout 180s
helm uninstall nginx-helm-test -n default
helm list -n default
```

**Observed result:** `Rollback was a success! Happy Helming!`, then `release "nginx-helm-test" uninstalled`. After uninstall, only `nginx-demo` remained in `default`.

## 22. Nginx pod self-healing — PASSED

Original pod:

- `nginx-demo-7dfd846795-j2thj`, `1/1 Running`, IP `100.96.2.65`.

Test command:

```bash
kubectl delete pod nginx-demo-7dfd846795-j2thj -n default
kubectl get pods -n default -o wide
```

Replacement pod:

- `nginx-demo-7dfd846795-9fw2j`, `1/1 Running`, IP `100.96.2.12`, observed at age 5 seconds.
- Both pods were scheduled on node `i-05ee8fe593438fec6`.

**Outcome:** The Deployment's controller restored the desired replica count after the pod was deleted. This tested pod-level recovery, **not** physical-host failure tolerance.

## 23. Final cluster validation — PASSED (before teardown)

Commands:

```bash
kubectl get nodes
kubectl get pods -A
helm list -A
```

Observed:

- **3/3 nodes Ready:** control plane `i-09ac222985787b9d7`, workers `i-05ee8fe593438fec6` and `i-0dad8cea392a12f41`.
- **25/25 pods Running** across the listed namespaces (counting pod entries, not individual containers).
- **2 deployed Helm releases:** `headlamp` in namespace `headlamp`, and `tailscale-operator` in namespace `tailscale`.
- Nginx, Headlamp, Cilium, CoreDNS, etcd and other listed platform components were healthy at the time of validation.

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
