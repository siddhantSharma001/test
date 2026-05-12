# Migration Plan: ALB Ingress → NGINX Ingress Controller

**Project:** Farmlogix Platform Infrastructure Migration  
**Author:** Siddhant Sharma  
**Date:** May 2026  
**Status:** In Review  
**Repository:** github.com/farmlogix/farmlogix-platform-argocd

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Current State](#2-current-state)
3. [Target State](#3-target-state)
4. [Pre-Migration Checklist](#4-pre-migration-checklist)
5. [Phase 1 - Install NGINX Ingress Controller](#5-phase-1---install-nginx-ingress-controller)
6. [Phase 2 - Git Changes (All Files)](#6-phase-2---git-changes-all-files)
7. [Phase 3 - Tenant Values Files](#7-phase-3---tenant-values-files)
8. [Phase 4 - Migration Execution](#8-phase-4---migration-execution)
9. [Phase 5 - Rollback Plan](#9-phase-5---rollback-plan)
10. [Appendix - Complete File Change List](#10-appendix---complete-file-change-list)

---

## 1. Executive Summary

### Problem Statement

The current setup has 30 separate ALBs (one per ingress) and 34 NLB services (one per LoadBalancer service), resulting in high AWS costs and operational overhead.

### Solution

- Replace 30 individual ALBs with 1 single ALB fronting NGINX Ingress Controller
- Replace 34 NLB services with ClusterIP services
- Replace nginx-reverse-proxy pods with NGINX Ingress Controller annotations
- Migrate one namespace at a time with zero downtime

### Cost Impact

| Resource | Before | After | Saving |
|----------|--------|-------|--------|
| ALBs | 30 | 1 | 29 ALBs |
| NLBs | 34 | 0 | 34 NLBs |
| nginx-reverse-proxy pods | 11 | 0 | 11 pods |
| **Total LB cost reduction** | **~$1,400/month** | **~$22/month** | **~94%** |

### Key Constraints

- Zero downtime during migration
- Test via new ALB DNS before switching DNS
- Migrate one namespace at a time
- ArgoCD auto-sync disabled throughout
- Rollback available at every step

---

## 2. Current State

### Architecture

```
Internet → Route53 → ALB (×30, one per ingress)
                   → nginx-reverse-proxy NodePort:81
                   → farmlogix Service (LoadBalancer/NLB)

Internet → Route53 → ALB (×30)
                   → reporting/sendria Service (LoadBalancer/NLB)
```

### nginx-reverse-proxy Logic (all namespaces except lrr-uat)

```
location /          → proxy_pass to farmlogix service
location /login     → rewrite to /
location /sso       → rewrite to /
location /resetpassword/* → rewrite to /
location /health    → return 200
```

### lrr-uat nginx-reverse-proxy (SPECIAL - has CORS)

```
location /api/ → CORS headers + proxy_pass to farmlogix
location /     → proxy_pass to farmlogix
location /login /sso /resetpassword → rewrite to /
```

### Repository Structure

```
github.com/farmlogix/farmlogix-platform-argocd
├── bundles/<tenant>/application-uat.yaml  (ArgoCD app definitions)
└── root/
    ├── Chart.yaml                         (platform-bundle umbrella)
    ├── charts/
    │   ├── farmlogix/                     (sub-chart)
    │   ├── farmlogix-rating/
    │   ├── maetadata-reporting/
    │   ├── sendria/
    │   ├── self-import-backend/
    │   └── stripe-integration/
    └── tenants/
        ├── branded-partnerships/
        ├── carbon-labels/                 (MISSING - must create)
        ├── cloudslot/
        ├── delta/
        ├── demo/                          (= compliancedemo-uat)
        ├── lrr/
        ├── maetadata/
        ├── nacufs/
        ├── ny30/
        ├── spa/
        ├── supplier-diversity/
        ├── sustainable-insights/          (= sustainable-uat)
        ├── sustainable-insights-vendor/   (= sustainable-vendor-uat)
        ├── sysco/
        └── ucop/
```

### ArgoCD Applications

| ArgoCD App | Namespace | Tenant Folder |
|-----------|-----------|---------------|
| branded-partnerships-bundle-uat | branded-partnerships-uat | branded-partnerships |
| carbon-labels-bundle-uat | carbon-labels-uat | carbon-labels |
| cloudslot-bundle-uat | cloudslot-uat | cloudslot |
| compliancedemo-bundle-uat | compliancedemo-uat | demo |
| delta-bundle-uat | delta-uat | delta |
| lrr-bundle-uat | lrr-uat | lrr |
| maetadata-bundle-demo | maetadata-demo | maetadata |
| maetadata-bundle-uat | maetadata-uat | maetadata |
| nacufs-bundle-uat | nacufs-uat | nacufs |
| ny30-bundle-uat | ny30-uat | ny30 |
| spa-bundle-uat | spa-uat | spa |
| supplier-diversity-bundle-uat | supplier-diversity-uat | supplier-diversity |
| sustainable-bundle-uat | sustainable-uat | sustainable-insights |
| sustainable-vendor-bundle-uat | sustainable-vendor-uat | sustainable-insights-vendor |
| sysco-bundle-uat | sysco-uat | sysco |
| ucop-bundle-uat | ucop-uat | ucop |

### Complete Hostname Inventory

| Namespace | Service Type | Hostname | Has Ingress |
|-----------|--------------|----------|-------------|
| branded-partnerships-uat | farmlogix | branded-partnerships-uat.aggrega8.com | YES |
| branded-partnerships-uat | reporting | branded-partnerships-reporting-backend-uat.aggrega8.com | YES |
| branded-partnerships-uat | sendria | branded-partnerships-sendria-uat.aggrega8.com | YES |
| carbon-labels-uat | farmlogix | carbonlabels-uat.aggrega8.com | YES |
| carbon-labels-uat | sendria | carbonlabels-sendria-uat.aggrega8.com | YES |
| cloudslot-uat | farmlogix | cloudslot-uat.aggrega8.com | YES |
| cloudslot-uat | reporting | cloudslot-reporting-backend-uat.aggrega8.com | YES |
| cloudslot-uat | sendria | TBD - verify | YES |
| compliancedemo-uat | farmlogix | compliancedemo-uat.aggrega8.com | YES |
| compliancedemo-uat | sendria | compliancedemo-sendria-uat.aggrega8.com | YES |
| delta-uat | farmlogix | delta-uat.aggrega8.com | YES |
| delta-uat | sendria | delta-sendria-uat.aggrega8.com | YES |
| lrr-uat | farmlogix (CORS) | aramark-uat.aggrega8.com | YES |
| lrr-uat | rating | aramark-surveys-uat.aggrega8.com | YES |
| lrr-uat | sendria | NO INGRESS - internal only | NO |
| maetadata-demo | reporting | maetadata-reporting-demo.aggrega8.com | YES |
| maetadata-uat | reporting | maetadata-reporting-uat.aggrega8.com | YES |
| maetadata-uat | self-import | self-import-uat-backend.aggrega8.com | YES |
| nacufs-uat | reporting | nacufs-reporting-backend-uat.aggrega8.com | YES |
| ny30-uat | farmlogix | ny30-uat.aggrega8.com | YES |
| ny30-uat | reporting | ny30-reporting-backend-uat.aggrega8.com | YES |
| spa-uat | farmlogix | spa-uat.aggrega8.com | YES |
| spa-uat | sendria | spa-sendria-uat.aggrega8.com | YES |
| supplier-diversity-uat | farmlogix | supplier-diversity-uat.aggrega8.com | YES |
| supplier-diversity-uat | sendria | supplier-diversity-sendria-uat.aggrega8.com | YES |
| sustainable-uat | farmlogix | sustainable-uat.aggrega8.com | YES |
| sustainable-uat | reporting | sustainable-insights-reporting-backend-uat.aggrega8.com | YES |
| sustainable-uat | self-import | sustainable-self-import-backend-uat.aggrega8.com | YES |
| sustainable-uat | sendria | NO INGRESS - internal only | NO |
| sustainable-vendor-uat | farmlogix | sustainable-vendor-uat.aggrega8.com | YES |
| sysco-uat | reporting | sysco-reporting-backend-uat.aggrega8.com | YES |
| ucop-uat | reporting | ucop-reporting-backend-uat.aggrega8.com | YES |

---

## 3. Target State

### Architecture

```
Internet → Route53 → Single ALB (nginx-ingress-alb)
                   → NGINX Ingress Controller (ClusterIP)
                   → Routes by Host header
                   → farmlogix Service (ClusterIP)
                   → reporting Service (ClusterIP)
                   → sendria Service (ClusterIP)

SMTP (port 1025) → sendria-smtp ClusterIP (unchanged - already ClusterIP)
```

### What Changes

| Component | Before | After |
|-----------|--------|-------|
| ALBs | 30 | 1 |
| NLB services | 34 | 0 |
| Service type | LoadBalancer | ClusterIP |
| nginx-reverse-proxy pods | 11 | 0 |
| Ingress class | alb | nginx |
| SSL termination | Per ALB | Central ALB |
| WAF | Per ALB (same ACL repeated) | Central ALB |
| SPA routing (/login /sso) | nginx-reverse-proxy | NGINX IC annotations |

### Traffic Flow Change

**Before:**
```
Request → ALB → nginx-reverse-proxy:81 → farmlogix-svc (NLB) → farmlogix pod
```

**After:**
```
Request → ALB → NGINX IC → farmlogix-svc (ClusterIP) → farmlogix pod
```

---

## 4. Pre-Migration Checklist

### Step 4.1: Disable ArgoCD Auto-Sync (ALL APPS)

⚠️ Do this FIRST before any changes

```bash
for app in $(kubectl get applications -n argocd \
  -o jsonpath='{.items[*].metadata.name}'); do
  kubectl patch application $app -n argocd \
    --type merge -p '{"spec":{"syncPolicy":null}}'
  echo "Disabled: $app"
done

# Verify all disabled
kubectl get applications -n argocd \
  -o custom-columns='NAME:.metadata.name,SYNC:.spec.syncPolicy'
```

**Expected result:** All apps show null syncPolicy

### Step 4.2: Take Full Backup

```bash
DATE=$(date +%Y%m%d-%H%M%S)
BACKUP="backup-$DATE"
mkdir -p $BACKUP

kubectl get ingress -A -o yaml    > $BACKUP/ingress-all.yaml
kubectl get svc -A -o yaml        > $BACKUP/services-all.yaml
kubectl get deployment -A -o yaml > $BACKUP/deployments-all.yaml
kubectl get configmap -A -o yaml  > $BACKUP/configmaps-all.yaml
kubectl get applications -n argocd -o yaml > $BACKUP/argocd-apps.yaml

for ns in branded-partnerships-uat carbon-labels-uat cloudslot-uat \
          compliancedemo-uat delta-uat lrr-uat maetadata-demo \
          maetadata-uat nacufs-uat ny30-uat spa-uat \
          supplier-diversity-uat sustainable-uat \
          sustainable-vendor-uat sysco-uat ucop-uat; do
  mkdir -p $BACKUP/$ns
  kubectl get ingress -n $ns -o yaml    > $BACKUP/$ns/ingress.yaml 2>/dev/null
  kubectl get svc -n $ns -o yaml        > $BACKUP/$ns/services.yaml 2>/dev/null
  kubectl get configmap -n $ns -o yaml  > $BACKUP/$ns/configmaps.yaml 2>/dev/null
  kubectl get deployment -n $ns -o yaml > $BACKUP/$ns/deployments.yaml 2>/dev/null
done

ZONE_ID=$(aws route53 list-hosted-zones \
  --query 'HostedZones[?contains(Name,`aggrega8.com`)].Id' \
  --output text | sed 's|/hostedzone/||')

aws route53 list-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --output json > $BACKUP/route53-all-records.json

echo "ZONE_ID=$ZONE_ID" > $BACKUP/zone-id.txt
tar -czf $BACKUP.tar.gz $BACKUP/
echo "Backup complete: $BACKUP.tar.gz"
```

### Step 4.3: Pre-Migration Verification Checklist

| Check | Command | Expected |
|-------|---------|----------|
| ArgoCD sync disabled | `kubectl get applications -n argocd` | All syncPolicy: null |
| Backup created | `ls backup-*.tar.gz` | File exists |
| Route53 records saved | `cat backup-*/route53-all-records.json` | JSON with all records |
| AWS ALBs documented | `cat backup-*/aws-albs-before.txt` | 30 ALBs listed |
| NGINX IC not yet installed | `kubectl get ingressclass` | Only alb class |

---

## 5. Phase 1 - Install NGINX Ingress Controller

### Step 5.1: Install via Helm

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --version 4.10.1 \
  --set controller.replicaCount=2 \
  --set controller.service.type=ClusterIP \
  --set controller.ingressClassResource.name=nginx \
  --set controller.ingressClassResource.enabled=true \
  --set controller.ingressClassResource.default=false \
  --set controller.config.use-forwarded-headers="true" \
  --set controller.config.compute-full-forwarded-for="true" \
  --set controller.config.ssl-redirect="false" \
  --set controller.config.proxy-body-size="5m" \
  --set controller.config.proxy-read-timeout="60" \
  --set controller.config.real-ip-header="X-Forwarded-For" \
  --set controller.allowSnippetAnnotations=true \
  --set controller.podDisruptionBudget.enabled=true \
  --set controller.podDisruptionBudget.minAvailable=1 \
  --wait
```

### Step 5.2: Create Custom Headers ConfigMap

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: custom-headers
  namespace: ingress-nginx
data:
  Host: "\$host"
  X-Real-IP: "\$remote_addr"
  X-Forwarded-For: "\$proxy_add_x_forwarded_for"
  X-Forwarded-Proto: "\$scheme"
EOF
```

### Step 5.3: Create Single ALB

```bash
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress-alb
  namespace: ingress-nginx
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:740931732731:certificate/2802660b-e1fe-4a78-ba19-ab05511995cc
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443},{"HTTP":80}]'
    alb.ingress.kubernetes.io/ssl-policy: ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09
    alb.ingress.kubernetes.io/actions.ssl-redirect: '{"Type":"redirect","RedirectConfig":{"Protocol":"HTTPS","Port":"443","StatusCode":"HTTP_301"}}'
    alb.ingress.kubernetes.io/wafv2-acl-arn: arn:aws:wafv2:us-east-1:740931732731:regional/webacl/waf-aramark/8eab2af9-bd99-4057-ab2f-76427d4ef95e
    alb.ingress.kubernetes.io/healthcheck-path: /healthz
    alb.ingress.kubernetes.io/healthcheck-protocol: HTTP
    alb.ingress.kubernetes.io/healthcheck-port: "80"
    alb.ingress.kubernetes.io/success-codes: "200"
    alb.ingress.kubernetes.io/healthcheck-interval-seconds: "15"
    alb.ingress.kubernetes.io/healthy-threshold-count: "2"
    alb.ingress.kubernetes.io/unhealthy-threshold-count: "3"
spec:
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: ssl-redirect
            port:
              name: use-annotation
      - path: /
        pathType: Prefix
        backend:
          service:
            name: ingress-nginx-controller
            port:
              number: 80
EOF

# Save new ALB DNS - CRITICAL
export NEW_ALB=$(kubectl get ingress -n ingress-nginx nginx-ingress-alb \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "NEW ALB DNS: $NEW_ALB"
```

### Step 5.4: Verify Installation

| Check | Command | Expected Result |
|-------|---------|-----------------|
| NGINX IC pods running | `kubectl get pods -n ingress-nginx` | 2/2 Running |
| Both ingress classes exist | `kubectl get ingressclass` | alb AND nginx |
| Single ALB created | `kubectl get ingress -n ingress-nginx` | nginx-ingress-alb with ADDRESS |
| ALB DNS available | `echo $NEW_ALB` | xxxx.us-east-1.elb.amazonaws.com |

---

## 6. Phase 2 - Git Changes (All Files)

### Overview of Changes

**Rule: Change shared chart templates ONCE → affects all 16 tenants**

| File | Action | Reason |
|------|--------|--------|
| farmlogix/templates/ingress.yaml | MODIFY | Replace ALB → nginx class |
| farmlogix/templates/service-loadbalancer.yaml | MODIFY | LoadBalancer → ClusterIP |
| farmlogix/templates/nginx-reverse-proxy-config.yaml | DELETE | Logic moved to nginx annotations |
| farmlogix/templates/nginx-reverse-proxy-deployment.yaml | DELETE | Pod no longer needed |
| farmlogix/templates/nginx-reverse-proxy-service.yaml | DELETE | Service no longer needed |
| farmlogix/values.yaml | MODIFY | Add ingress.host, corsEnabled defaults |
| maetadata-reporting/templates/ingress.yaml | MODIFY | Replace ALB → nginx class |
| maetadata-reporting/templates/service-loadbalancer.yaml | MODIFY | LoadBalancer → ClusterIP |
| maetadata-reporting/values.yaml | MODIFY | Add ingress.enabled, ingress.host |
| sendria/templates/ingress.yaml | MODIFY | Replace ALB → nginx, remove port 1025 |
| sendria/templates/service-loadbalancer.yaml | MODIFY | LoadBalancer → ClusterIP |
| sendria/values.yaml | MODIFY | Add ingress.enabled, ingress.host |
| self-import-backend/templates/ingress.yaml | MODIFY | Replace ALB → nginx class |
| self-import-backend/templates/service-loadbalancer.yaml | MODIFY | LoadBalancer → ClusterIP |
| self-import-backend/values.yaml | MODIFY | Add ingress.host |
| farmlogix-rating/templates/ingress.yaml | MODIFY | Replace ALB → nginx class |
| farmlogix-rating/templates/service-loadbalancer.yaml | MODIFY | LoadBalancer → ClusterIP |
| farmlogix-rating/values.yaml | MODIFY | Add ingress.host |
| stripe-integration/templates/ingress.yaml | MODIFY | Replace ALB → nginx class |
| stripe-integration/templates/service-loadbalancer.yaml | MODIFY | LoadBalancer → ClusterIP |

### 6.1 farmlogix ingress.yaml (MODIFIED)

**File:** `root/charts/farmlogix/templates/ingress.yaml`

**Key changes:**

- REMOVE: all alb.ingress.kubernetes.io annotations
- REMOVE: ssl-redirect backend, nginx-reverse-proxy-service backend
- REMOVE: kubernetes.io/ingress.class: alb
- ADD: ingressClassName: nginx
- ADD: spec.rules[].host field
- ADD: nginx rewrite annotations (replaces nginx-reverse-proxy)
- ADD: CORS annotations block (for lrr-uat only, controlled by value)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "platform-bundle.fullname" . }}
  labels:
    {{- include "platform-bundle.labels" . | nindent 4 }}
  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/configuration-snippet: |
      rewrite ^/login$              / last;
      rewrite ^/sso$                / last;
      rewrite ^/resetpassword/(.*)$ / last;
    nginx.ingress.kubernetes.io/proxy-body-size: "5m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "10"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "60"
    nginx.ingress.kubernetes.io/proxy-set-headers: "ingress-nginx/custom-headers"
    nginx.ingress.kubernetes.io/custom-http-errors: "500,502,503,504"
    {{- if .Values.ingress.corsEnabled }}
    nginx.ingress.kubernetes.io/enable-cors: "true"
    nginx.ingress.kubernetes.io/cors-allow-origin: {{ .Values.ingress.corsAllowOrigin | quote }}
    nginx.ingress.kubernetes.io/cors-allow-methods: "GET, HEAD, POST, PUT, DELETE, TRACE, OPTIONS"
    nginx.ingress.kubernetes.io/cors-allow-headers: "Origin, Authorization, Accept, Content-Type, X-Requested-With"
    nginx.ingress.kubernetes.io/cors-expose-headers: "Content-Type, X-hedtech-totalCount, X-hedtech-pageOffset, X-hedtech-pageMaxSize, X-hedtech-message, X-hedtech-Media-Type, X-Request-ID, X-Status-Reason, X-error-code, X-User-Profile-Last-Updated, X-User-Config-Hash"
    nginx.ingress.kubernetes.io/cors-allow-credentials: "true"
    nginx.ingress.kubernetes.io/cors-max-age: "3600"
    {{- end }}
spec:
  ingressClassName: nginx
  rules:
    - host: {{ .Values.ingress.host }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: {{ include "platform-bundle.fullname" . }}
                port:
                  number: 80
```

### 6.2 farmlogix service-loadbalancer.yaml (MODIFIED)

**File:** `root/charts/farmlogix/templates/service-loadbalancer.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "platform-bundle.fullname" . }}
  labels:
    {{- include "platform-bundle.labels" . | nindent 4 }}
spec:
  type: ClusterIP
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
  selector:
    {{- include "platform-bundle.selectorLabels" . | nindent 4 }}
```

### 6.3 Files to DELETE

```bash
git rm root/charts/farmlogix/templates/nginx-reverse-proxy-config.yaml
git rm root/charts/farmlogix/templates/nginx-reverse-proxy-deployment.yaml
git rm root/charts/farmlogix/templates/nginx-reverse-proxy-service.yaml
```

### 6.4 farmlogix values.yaml (ADD to existing)

```yaml
ingress:
  host: ""
  corsEnabled: false
  corsAllowOrigin: ""
```

### 6.5 maetadata-reporting ingress.yaml (MODIFIED)

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "platform-bundle.fullname" . }}
  labels:
    {{- include "platform-bundle.labels" . | nindent 4 }}
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "120"
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "10"
spec:
  ingressClassName: nginx
  rules:
    - host: {{ .Values.ingress.host }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: {{ include "platform-bundle.fullname" . }}
                port:
                  number: 80
{{- end }}
```

### 6.6 sendria ingress.yaml (MODIFIED)

```yaml
{{- if .Values.ingress.enabled -}}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "platform-bundle.fullname" . }}
  labels:
    {{- include "platform-bundle.labels" . | nindent 4 }}
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
spec:
  ingressClassName: nginx
  rules:
    - host: {{ .Values.ingress.host }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: {{ include "platform-bundle.fullname" . }}
                port:
                  number: 80
{{- end }}
```

**Note:** sendria-smtp ClusterIP service (port 1025) is UNCHANGED. Apps connect to it internally.

### 6.7 self-import-backend ingress.yaml (MODIFIED)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "platform-bundle.fullname" . }}
  labels:
    {{- include "platform-bundle.labels" . | nindent 4 }}
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "100m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "300"
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "10"
spec:
  ingressClassName: nginx
  rules:
    - host: {{ .Values.ingress.host }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: {{ include "platform-bundle.fullname" . }}
                port:
                  number: 80
```

### 6.8 farmlogix-rating ingress.yaml (MODIFIED)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "platform-bundle.fullname" . }}
  labels:
    {{- include "platform-bundle.labels" . | nindent 4 }}
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "5m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
spec:
  ingressClassName: nginx
  rules:
    - host: {{ .Values.ingress.host }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: {{ include "platform-bundle.fullname" . }}
                port:
                  number: 80
```

**All service-loadbalancer.yaml files follow same pattern:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "platform-bundle.fullname" . }}
  labels:
    {{- include "platform-bundle.labels" . | nindent 4 }}
spec:
  type: ClusterIP
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
  selector:
    {{- include "platform-bundle.selectorLabels" . | nindent 4 }}
```

---

## 7. Phase 3 - Tenant Values Files

### Values to REMOVE from all tenant-values.yaml files

- `farmlogix.ingress.wafv2AclArn` (handled by central ALB)
- `farmlogix.nginx.proxyPass` (nginx-reverse-proxy deleted)
- `ingress.certificateArn` (handled by central ALB)

### Values to ADD to tenant values-uat.yaml files

- `farmlogix.ingress.host`
- `maetadata-reporting.ingress.enabled` + `host`
- `sendria.ingress.enabled` + `host`
- `farmlogix-rating.ingress.host` (lrr only)
- `self-import-backend.ingress.host` (maetadata, sustainable)

### All Tenant Values Files

#### root/tenants/branded-partnerships/values-uat.yaml

```yaml
farmlogix:
  ingress:
    host: branded-partnerships-uat.aggrega8.com
maetadata-reporting:
  ingress:
    enabled: true
    host: branded-partnerships-reporting-backend-uat.aggrega8.com
sendria:
  ingress:
    enabled: true
    host: branded-partnerships-sendria-uat.aggrega8.com
```

#### root/tenants/carbon-labels/tenant-values.yaml (CREATE NEW)

```yaml
global:
  tenant: carbon-labels
farmlogix:
  enabled: true
  ingress:
    host: ""
sendria:
  enabled: true
  ingress:
    host: ""
maetadata-reporting:
  enabled: false
farmlogix-rating:
  enabled: false
self-import-backend:
  enabled: false
stripe-integration:
  enabled: false
```

#### root/tenants/carbon-labels/values-uat.yaml (CREATE NEW)

```yaml
farmlogix:
  ingress:
    host: carbonlabels-uat.aggrega8.com
sendria:
  ingress:
    enabled: true
    host: carbonlabels-sendria-uat.aggrega8.com
```

#### root/tenants/cloudslot/values-uat.yaml

```yaml
farmlogix:
  ingress:
    host: cloudslot-uat.aggrega8.com
maetadata-reporting:
  ingress:
    enabled: true
    host: cloudslot-reporting-backend-uat.aggrega8.com
sendria:
  ingress:
    enabled: true
    host: cloudslot-sendria-uat.aggrega8.com
```

#### root/tenants/delta/values-uat.yaml

```yaml
farmlogix:
  ingress:
    host: delta-uat.aggrega8.com
sendria:
  ingress:
    enabled: true
    host: delta-sendria-uat.aggrega8.com
maetadata-reporting:
  ingress:
    enabled: false
```

#### root/tenants/demo/values-uat.yaml (compliancedemo-uat)

```yaml
farmlogix:
  ingress:
    host: compliancedemo-uat.aggrega8.com
sendria:
  ingress:
    enabled: true
    host: compliancedemo-sendria-uat.aggrega8.com
maetadata-reporting:
  ingress:
    enabled: false
```

#### root/tenants/lrr/values-uat.yaml (⚠️ SPECIAL - CORS required)

```yaml
farmlogix:
  ingress:
    host: aramark-uat.aggrega8.com
    corsEnabled: true
    corsAllowOrigin: "https://aramark-uat.aggrega8.com"
farmlogix-rating:
  ingress:
    host: aramark-surveys-uat.aggrega8.com
sendria:
  ingress:
    enabled: false
maetadata-reporting:
  ingress:
    enabled: false
```

#### root/tenants/maetadata/values-uat.yaml

```yaml
maetadata-reporting:
  ingress:
    enabled: true
    host: maetadata-reporting-uat.aggrega8.com
self-import-backend:
  ingress:
    host: self-import-uat-backend.aggrega8.com
farmlogix:
  enabled: false
sendria:
  ingress:
    enabled: false
```

#### root/tenants/maetadata/values-demo.yaml

```yaml
maetadata-reporting:
  ingress:
    enabled: true
    host: maetadata-reporting-demo.aggrega8.com
self-import-backend:
  enabled: false
farmlogix:
  enabled: false
sendria:
  ingress:
    enabled: false
```

#### root/tenants/nacufs/values-uat.yaml

```yaml
maetadata-reporting:
  ingress:
    enabled: true
    host: nacufs-reporting-backend-uat.aggrega8.com
farmlogix:
  enabled: false
sendria:
  ingress:
    enabled: false
```

#### root/tenants/ny30/values-uat.yaml

```yaml
farmlogix:
  ingress:
    host: ny30-uat.aggrega8.com
maetadata-reporting:
  ingress:
    enabled: true
    host: ny30-reporting-backend-uat.aggrega8.com
sendria:
  ingress:
    enabled: false
```

#### root/tenants/spa/values-uat.yaml

```yaml
farmlogix:
  ingress:
    host: spa-uat.aggrega8.com
sendria:
  ingress:
    enabled: true
    host: spa-sendria-uat.aggrega8.com
maetadata-reporting:
  ingress:
    enabled: false
```

#### root/tenants/supplier-diversity/values-uat.yaml

```yaml
farmlogix:
  ingress:
    host: supplier-diversity-uat.aggrega8.com
sendria:
  ingress:
    enabled: true
    host: supplier-diversity-sendria-uat.aggrega8.com
maetadata-reporting:
  ingress:
    enabled: false
```

#### root/tenants/sustainable-insights/values-uat.yaml

```yaml
farmlogix:
  ingress:
    host: sustainable-uat.aggrega8.com
maetadata-reporting:
  ingress:
    enabled: true
    host: sustainable-insights-reporting-backend-uat.aggrega8.com
self-import-backend:
  ingress:
    host: sustainable-self-import-backend-uat.aggrega8.com
sendria:
  ingress:
    enabled: false
```

#### root/tenants/sustainable-insights-vendor/values-uat.yaml

```yaml
farmlogix:
  ingress:
    host: sustainable-vendor-uat.aggrega8.com
maetadata-reporting:
  ingress:
    enabled: false
sendria:
  ingress:
    enabled: false
```

#### root/tenants/sysco/values-uat.yaml

```yaml
maetadata-reporting:
  ingress:
    enabled: true
    host: sysco-reporting-backend-uat.aggrega8.com
farmlogix:
  enabled: false
sendria:
  ingress:
    enabled: false
```

#### root/tenants/ucop/values-uat.yaml

```yaml
maetadata-reporting:
  ingress:
    enabled: true
    host: ucop-reporting-backend-uat.aggrega8.com
farmlogix:
  enabled: false
sendria:
  ingress:
    enabled: false
```

---

## 8. Phase 4 - Migration Execution

### Migration Order

| Order | Namespace | Tenant | ArgoCD App | Risk | Notes |
|-------|-----------|--------|-----------|------|-------|
| 1 | maetadata-demo | maetadata | maetadata-bundle-demo | LOW | No farmlogix, no nginx-reverse-proxy |
| 2 | nacufs-uat | nacufs | nacufs-bundle-uat | LOW | Reporting only |
| 3 | ucop-uat | ucop | ucop-bundle-uat | LOW | Reporting only |
| 4 | sysco-uat | sysco | sysco-bundle-uat | LOW | Reporting only |
| 5 | maetadata-uat | maetadata | maetadata-bundle-uat | LOW | Reporting + self-import |
| 6 | compliancedemo-uat | demo | compliancedemo-bundle-uat | MEDIUM | Standard farmlogix |
| 7 | ny30-uat | ny30 | ny30-bundle-uat | MEDIUM | Standard farmlogix |
| 8 | delta-uat | delta | delta-bundle-uat | MEDIUM | Standard farmlogix |
| 9 | sustainable-vendor-uat | sustainable-insights-vendor | sustainable-vendor-bundle-uat | MEDIUM | Farmlogix only |
| 10 | spa-uat | spa | spa-bundle-uat | MEDIUM | Farmlogix + sendria |
| 11 | supplier-diversity-uat | supplier-diversity | supplier-diversity-bundle-uat | MEDIUM | Farmlogix + sendria |
| 12 | cloudslot-uat | cloudslot | cloudslot-bundle-uat | MEDIUM | Farmlogix + reporting + sendria |
| 13 | sustainable-uat | sustainable-insights | sustainable-bundle-uat | MEDIUM | Farmlogix + reporting + self-import |
| 14 | carbon-labels-uat | carbon-labels | carbon-labels-bundle-uat | MEDIUM | Standard farmlogix |
| 15 | lrr-uat | lrr | lrr-bundle-uat | HIGH | CORS config - test extra carefully |
| 16 | branded-partnerships-uat | branded-partnerships | branded-partnerships-bundle-uat | HIGH | Highest traffic |

### Per-Namespace Migration Steps

For each namespace, execute in order:

#### Step 1: Set environment variables

```bash
export NEW_ALB=$(kubectl get ingress -n ingress-nginx nginx-ingress-alb \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
export ZONE_ID=$(aws route53 list-hosted-zones \
  --query 'HostedZones[?contains(Name,`aggrega8.com`)].Id' \
  --output text | sed 's|/hostedzone/||')
```

#### Step 2: Apply new Helm templates

```bash
helm template <APP_NAME> root \
  --namespace <NAMESPACE> \
  -f root/tenants/<TENANT>/tenant-values.yaml \
  -f root/tenants/<TENANT>/values-uat.yaml | \
  kubectl apply -n <NAMESPACE> -f -
```

#### Step 3: Test via new ALB (BEFORE DNS change)

```bash
# Test main page
curl -sk -H "Host: <hostname>" "https://$NEW_ALB/" -o /dev/null -w "%{http_code}"
# Expected: 200

# Test SPA rewrites (farmlogix only)
curl -sk -H "Host: <hostname>" "https://$NEW_ALB/login" -o /dev/null -w "%{http_code}"
curl -sk -H "Host: <hostname>" "https://$NEW_ALB/sso" -o /dev/null -w "%{http_code}"
curl -sk -H "Host: <hostname>" "https://$NEW_ALB/resetpassword/token123" -o /dev/null -w "%{http_code}"
# All Expected: 200
```

#### Step 4: Update Route53 DNS

```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "<hostname>",
        "Type": "CNAME",
        "TTL": 60,
        "ResourceRecords": [{"Value": "'$NEW_ALB'"}]
      }
    }]
  }'
```

#### Step 5: Wait and verify via real hostname

```bash
sleep 90
curl -sk "https://<hostname>/" -o /dev/null -w "%{http_code}"
# Expected: 200
```

#### Step 6: Delete old ALB ingress

```bash
kubectl delete ingress -n <NAMESPACE> <old-ingress-name>
# AWS removes old ALB automatically
```

#### Step 7: Remove nginx-reverse-proxy

```bash
kubectl delete deployment nginx-reverse-proxy -n <NAMESPACE>
kubectl delete svc nginx-reverse-proxy-service -n <NAMESPACE>
kubectl delete configmap nginx-reverse-proxy-config -n <NAMESPACE>
```

#### Step 8: Sync ArgoCD app

```bash
kubectl patch application <APP_NAME> -n argocd --type merge -p \
  '{"operation":{"sync":{"revision":"HEAD","syncStrategy":{"hook":{}}}}}'
```

### Per-Namespace Validation Checklist

After migrating each namespace, verify:

| Check | Expected |
|-------|----------|
| `kubectl get ingress -n NAMESPACE` | Only ingressClassName: nginx |
| `kubectl get svc -n NAMESPACE` | No LoadBalancer type |
| `kubectl get pods -n NAMESPACE (grep nginx)` | No nginx-reverse-proxy pod |
| `curl https://HOSTNAME/` | 200 OK |
| `curl https://HOSTNAME/login` | 200 OK |
| `curl https://HOSTNAME/sso` | 200 OK |
| ArgoCD app status | Synced + Healthy |

---

## 9. Phase 5 - Rollback Plan

### Rollback Decision Tree

```
Issue found?
│
├── BEFORE DNS updated
│   └── Level 1 Rollback (5 min, ZERO user impact)
│
├── AFTER DNS updated, single namespace broken
│   └── Level 2 Rollback (5 min + 60s DNS TTL)
│
├── Multiple namespaces broken
│   └── Level 3 Full Rollback (15-20 min + DNS TTL)
│
└── NGINX IC itself broken
    └── Level 3 + Remove NGINX IC (20 min + DNS TTL)
```

### Level 1 Rollback - Pre-DNS (Zero User Impact)

**When to use:** Test via new ALB DNS failed. DNS has NOT been updated. Users unaffected.  
**Time to execute:** ~5 minutes

```bash
#!/bin/bash
NAMESPACE=$1
BACKUP=$(ls -dt backup-* 2>/dev/null | head -1)

echo "Level 1 Rollback: $NAMESPACE"

# Remove new nginx ingresses
kubectl get ingress -n $NAMESPACE \
  -o jsonpath='{range .items[*]}{.spec.ingressClassName}{"\t"}{.metadata.name}{"\n"}{end}' | \
  grep "^nginx" | awk '{print $2}' | \
  xargs -r -I{} kubectl delete ingress -n $NAMESPACE {}

# Restore from backup
kubectl apply -f $BACKUP/$NAMESPACE/ingress.yaml
kubectl apply -f $BACKUP/$NAMESPACE/services.yaml
kubectl apply -f $BACKUP/$NAMESPACE/configmaps.yaml
kubectl apply -f $BACKUP/$NAMESPACE/deployments.yaml

kubectl rollout status deployment/nginx-reverse-proxy \
  -n $NAMESPACE --timeout=120s 2>/dev/null

echo "Level 1 rollback complete - ALBs recreating in ~2 minutes"
```

### Level 2 Rollback - Post-DNS

**When to use:** DNS was updated, site is broken.  
**Time to execute:** ~5 minutes + 60s DNS propagation

```bash
#!/bin/bash
NAMESPACE=$1
BACKUP=$(ls -dt backup-* 2>/dev/null | head -1)
ZONE_ID=$(cat $BACKUP/zone-id.txt | grep ZONE_ID | cut -d= -f2)

echo "Level 2 Rollback: $NAMESPACE"

# Step 1: Restore k8s resources (same as L1)
bash scripts/rollback-level1.sh $NAMESPACE

# Step 2: Wait for old ALBs to provision
echo "Waiting 90s for old ALBs..."
sleep 90

# Step 3: Revert Route53 DNS to old ALB
# Get old ALB DNS from backup records and update Route53
# (Use route53-all-records.json to find previous values)
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "<hostname>",
        "Type": "CNAME",
        "TTL": 60,
        "ResourceRecords": [{"Value": "<OLD_ALB_DNS>"}]
      }
    }]
  }'

echo "Waiting 60s for DNS propagation..."
sleep 60
echo "Level 2 rollback complete"
```

### Level 3 Full Emergency Rollback

**When to use:** Multiple namespaces broken, emergency situation.  
**Time to execute:** ~15-20 minutes + DNS propagation

```bash
#!/bin/bash
BACKUP=$(ls -dt backup-* 2>/dev/null | head -1)
ZONE_ID=$(cat $BACKUP/zone-id.txt | grep ZONE_ID | cut -d= -f2)

echo "FULL EMERGENCY ROLLBACK - $(date)"

# 1. Restore ALL k8s resources
kubectl apply -f $BACKUP/ingress-all.yaml
kubectl apply -f $BACKUP/services-all.yaml
kubectl apply -f $BACKUP/configmaps-all.yaml
kubectl apply -f $BACKUP/deployments-all.yaml

# 2. Delete ALL nginx-class ingresses
kubectl get ingress -A \
  -o jsonpath='{range .items[?(@.spec.ingressClassName=="nginx")]}{.metadata.namespace}{" "}{.metadata.name}{"\n"}{end}' | \
  while read ns name; do
    [ -n "$name" ] && kubectl delete ingress -n $ns $name 2>/dev/null
  done

# 3. Restore ALL Route53 records from backup
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch file://$BACKUP/route53-all-records-changeset.json

# 4. Reset ArgoCD to last known good commit
GOOD_REV="036cd159d74d63836786e488e0e1e27c3f7d2765"
for app in $(kubectl get applications -n argocd \
  -o jsonpath='{.items[*].metadata.name}'); do
  kubectl patch application $app -n argocd --type merge -p \
    "{\"spec\":{\"syncPolicy\":null,\"source\":{\"targetRevision\":\"$GOOD_REV\"}}}"
done

# 5. Re-enable auto-sync
for app in $(kubectl get applications -n argocd \
  -o jsonpath='{.items[*].metadata.name}'); do
  kubectl patch application $app -n argocd --type merge -p \
    '{"spec":{"syncPolicy":{"automated":{"prune":true,"selfHeal":true}}}}'
done

echo "FULL ROLLBACK COMPLETE - $(date)"
echo "AWS ALBs will recreate in ~5 minutes"
```

---

## 10. Appendix - Complete File Change List

### Files Changed in Repository

| File Path | Action | Description |
|-----------|--------|-------------|
| root/charts/farmlogix/templates/ingress.yaml | MODIFY | alb→nginx, add host routing, add rewrite annotations |
| root/charts/farmlogix/templates/service-loadbalancer.yaml | MODIFY | LoadBalancer→ClusterIP |
| root/charts/farmlogix/templates/nginx-reverse-proxy-config.yaml | DELETE | Logic moved to nginx IC |
| root/charts/farmlogix/templates/nginx-reverse-proxy-deployment.yaml | DELETE | Pod no longer needed |
| root/charts/farmlogix/templates/nginx-reverse-proxy-service.yaml | DELETE | Service no longer needed |
| root/charts/farmlogix/values.yaml | MODIFY | Add ingress.host, corsEnabled |
| root/charts/maetadata-reporting/templates/ingress.yaml | MODIFY | alb→nginx, add host, add enabled guard |
| root/charts/maetadata-reporting/templates/service-loadbalancer.yaml | MODIFY | LoadBalancer→ClusterIP |
| root/charts/maetadata-reporting/values.yaml | MODIFY | Add ingress.enabled, host |
| root/charts/sendria/templates/ingress.yaml | MODIFY | alb→nginx, remove port 1025, add host |
| root/charts/sendria/templates/service-loadbalancer.yaml | MODIFY | LoadBalancer→ClusterIP |
| root/charts/sendria/values.yaml | MODIFY | Add ingress.enabled, host |
| root/charts/self-import-backend/templates/ingress.yaml | MODIFY | alb→nginx, add host |
| root/charts/self-import-backend/templates/service-loadbalancer.yaml | MODIFY | LoadBalancer→ClusterIP |
| root/charts/self-import-backend/values.yaml | MODIFY | Add ingress.host |
| root/charts/farmlogix-rating/templates/ingress.yaml | MODIFY | alb→nginx, add host |
| root/charts/farmlogix-rating/templates/service-loadbalancer.yaml | MODIFY | LoadBalancer→ClusterIP |
| root/charts/farmlogix-rating/values.yaml | MODIFY | Add ingress.host |
| root/charts/stripe-integration/templates/ingress.yaml | MODIFY | alb→nginx, add host |
| root/charts/stripe-integration/templates/service-loadbalancer.yaml | MODIFY | LoadBalancer→ClusterIP |
| root/tenants/branded-partnerships/tenant-values.yaml | MODIFY | Remove wafv2AclArn, nginx.proxyPass |
| root/tenants/branded-partnerships/values-uat.yaml | MODIFY | Add ingress hosts |
| root/tenants/carbon-labels/tenant-values.yaml | CREATE NEW | New tenant folder |
| root/tenants/carbon-labels/values-uat.yaml | CREATE NEW | New tenant file |
| root/tenants/cloudslot/tenant-values.yaml | MODIFY | Remove ALB values |
| root/tenants/cloudslot/values-uat.yaml | MODIFY | Add ingress hosts |
| root/tenants/delta/tenant-values.yaml | MODIFY | Remove ALB values |
| root/tenants/delta/values-uat.yaml | MODIFY | Add ingress hosts |
| root/tenants/demo/tenant-values.yaml | MODIFY | Remove ALB values |
| root/tenants/demo/values-uat.yaml | MODIFY | Add ingress hosts |
| root/tenants/lrr/tenant-values.yaml | MODIFY | Remove ALB values |
| root/tenants/lrr/values-uat.yaml | MODIFY | Add CORS config + hosts |
| root/tenants/maetadata/tenant-values.yaml | MODIFY | Remove ALB values |
| root/tenants/maetadata/values-uat.yaml | MODIFY | Add ingress hosts |
| root/tenants/maetadata/values-demo.yaml | MODIFY | Add ingress hosts |
| root/tenants/nacufs/tenant-values.yaml | MODIFY | Remove ALB values |
| root/tenants/nacufs/values-uat.yaml | MODIFY | Add ingress hosts |
| root/tenants/ny30/tenant-values.yaml | MODIFY | Remove ALB values |
| root/tenants/ny30/values-uat.yaml | MODIFY | Add ingress hosts |
| root/tenants/spa/tenant-values.yaml | MODIFY | Remove ALB values |
| root/tenants/spa/values-uat.yaml | MODIFY | Add ingress hosts |
| root/tenants/supplier-diversity/tenant-values.yaml | MODIFY | Remove ALB values |
| root/tenants/supplier-diversity/values-uat.yaml | MODIFY | Add ingress hosts |
| root/tenants/sustainable-insights/tenant-values.yaml | MODIFY | Remove ALB values |
| root/tenants/sustainable-insights/values-uat.yaml | MODIFY | Add ingress hosts |
| root/tenants/sustainable-insights-vendor/tenant-values.yaml | MODIFY | Remove ALB values |
| root/tenants/sustainable-insights-vendor/values-uat.yaml | MODIFY | Add ingress hosts |
| root/tenants/sysco/tenant-values.yaml | MODIFY | Remove ALB values |
| root/tenants/sysco/values-uat.yaml | MODIFY | Add ingress hosts |
| root/tenants/ucop/tenant-values.yaml | MODIFY | Remove ALB values |
| root/tenants/ucop/values-uat.yaml | MODIFY | Add ingress hosts |
| root/infra/nginx-ingress-alb.yaml | CREATE NEW | Single ALB manifest |
| root/infra/custom-headers-configmap.yaml | CREATE NEW | Host header passthrough |
| scripts/00-backup.sh | CREATE NEW | Pre-migration backup |
| scripts/01-migrate-namespace.sh | CREATE NEW | Per-namespace migration |
| scripts/rollback-level1.sh | CREATE NEW | Pre-DNS rollback |
| scripts/rollback-level2.sh | CREATE NEW | Post-DNS rollback |
| scripts/rollback-level3-full.sh | CREATE NEW | Full emergency rollback |

**Total:** 57 files (3 deleted, 2 new folders/files, 52 modified/new)

### Items Requiring Verification Before Starting

| Item | Command | Status |
|------|---------|--------|
| cloudslot sendria hostname | `kubectl get ingress -n cloudslot-uat cloudslot-bundle-uat-sendria -o jsonpath='{.metadata.annotations.external-dns.alpha.kubernetes.io/hostname}'` | ⬜ Pending |
| sysco hostname | `kubectl get ingress -n sysco-uat -o jsonpath='{.items[0].metadata.annotations.external-dns.alpha.kubernetes.io/hostname}'` | ⬜ Pending |
| ucop hostname | `kubectl get ingress -n ucop-uat -o jsonpath='{.items[0].metadata.annotations.external-dns.alpha.kubernetes.io/hostname}'` | ⬜ Pending |
| Route53 record type (ALIAS vs CNAME) | `aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID --query 'ResourceRecordSets[?contains(Name,branded-partnerships-uat)]'` | ⬜ Pending |
| ACM certificate covers *.aggrega8.com | `aws acm describe-certificate --certificate-arn arn:aws:acm:us-east-1:740931732731:certificate/2802660b-e1fe-4a78-ba19-ab05511995cc --region us-east-1` | ⬜ Pending |
| carbon-labels app config values | `kubectl get configmap farmlogix-config -n carbon-labels-uat -o yaml` | ⬜ Pending |
