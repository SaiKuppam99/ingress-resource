# Copilot Instructions for Kubernetes Ingress Codebase

## Overview
This repository contains Kubernetes manifests for deploying and configuring AWS Load Balancer Controller, cert-manager, and related RBAC resources. The architecture is declarative, with YAML files representing cluster roles, bindings, controllers, and webhook configurations. There is no application code; all logic is managed by Kubernetes and AWS integrations.

## Major Components
- **AWS Load Balancer Controller**: Manifests for deployment, RBAC, service account, and webhook setup (`aws-alb-controller-fixed.yaml`, `ingress-controller.yaml`).
- **cert-manager**: CRDs, service accounts, roles, and bindings for certificate management (`cert-manager.yaml`).
- **RBAC Resources**: ClusterRoles and ClusterRoleBindings for controller permissions and event creation (`cluster-bonding.yaml`, `cluster-role-event-allow-creation.yaml`, `role-binding-service-account`, `aws-cluster-role-binding.yaml`).

## Key Patterns & Conventions
- **Namespace**: Most resources are deployed in the `kube-system` namespace. Service accounts and bindings reference this namespace explicitly.
- **Service Account Integration**: The AWS controller uses a service account annotated with an IAM role for AWS permissions (`eks.amazonaws.com/role-arn`).
- **RBAC Granularity**: Permissions are split across multiple ClusterRoles and RoleBindings for least-privilege access. Event creation is handled by a dedicated role.
- **Webhook TLS**: Webhook certificates are managed via cert-manager, with Issuer and Certificate resources. Webhook configurations reference the cert-manager-injected CA.
- **VPC Integration**: The controller deployment requires a VPC ID argument (`--aws-vpc-id`) for AWS resource management.
- **CustomResourceDefinitions**: CRDs for TargetGroupBinding and cert-manager resources are included for extensibility.

## Developer Workflows
- **Apply Manifests**: Use `kubectl apply -f <file>` to deploy or update resources. Apply files in dependency order: cert-manager, RBAC, service accounts, then controller deployments.
- **Debugging**: Use `kubectl describe <resource>` and `kubectl logs <pod>` for troubleshooting. Check webhook and controller pod health endpoints.
- **Certificate Renewal**: cert-manager automatically manages TLS certificates for webhooks; verify certificate status with `kubectl get certificates -n kube-system`.

## Integration Points
- **AWS IAM**: Service account annotations link Kubernetes to AWS IAM roles for controller access.
- **cert-manager**: Handles webhook TLS and certificate injection for secure admission control.
- **Kubernetes API**: All resources interact via standard Kubernetes APIs; no custom controllers in this repo.

## Example: Deploying the Controller
1. Apply cert-manager resources: `kubectl apply -f cert-manager.yaml`
2. Apply RBAC and service account files: `kubectl apply -f cluster-bonding.yaml`, `kubectl apply -f cluster-role-event-allow-creation.yaml`, `kubectl apply -f role-binding-service-account`, `kubectl apply -f aws-cluster-role-binding.yaml`
3. Deploy the controller: `kubectl apply -f aws-alb-controller-fixed.yaml` or `kubectl apply -f ingress-controller.yaml`

## File Reference
- `aws-alb-controller-fixed.yaml`: Main controller deployment, VPC integration
- `ingress-controller.yaml`: Full controller stack, including CRDs, RBAC, webhook, and cert-manager integration
- `cert-manager.yaml`: cert-manager CRDs and RBAC
- `cluster-bonding.yaml`, `cluster-role-event-allow-creation.yaml`, `role-binding-service-account`, `aws-cluster-role-binding.yaml`: RBAC resources

---

**If any section is unclear or missing important workflow details, please provide feedback to improve these instructions.**
