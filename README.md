# Kubernetes — cheat sheet (`kubectl`)

Skrót: `k` zamiast `kubectl` — `alias k=kubectl`

Kontekst w promptcie: `kubectl config current-context`

---

## Kontekst i namespace

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context minikube
kubectl config set-context --current --namespace=prod

kubectl get ns
kubectl create ns demo
kubectl delete ns demo
```

Jednorazowo, bez zmieniania kontekstu:

```bash
kubectl get pods -n kube-system
kubectl get pods -A                    # wszystkie namespace'y
```

---

## Podgląd zasobów

```bash
kubectl get pods
kubectl get pods -o wide
kubectl get deploy,svc,ing
kubectl get all
kubectl get nodes
kubectl get events --sort-by=.lastTimestamp

kubectl describe pod nginx-xxx
kubectl describe node worker-1
```

Skróty: `po` pods · `deploy` deployments · `svc` services · `ing` ingress · `cm` configmaps · `sec` secrets · `ns` namespaces · `no` nodes · `rs` replicasets · `sts` statefulsets · `ds` daemonsets · `pvc` persistentvolumeclaims · `pv` persistentvolumes · `ep` endpoints · `job` jobs · `cj` cronjobs

```bash
kubectl get po,svc,deploy
kubectl api-resources                  # pełna lista kind + shortname
```

Output:

```bash
kubectl get pod nginx -o yaml
kubectl get pod nginx -o json
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
kubectl get pods --show-labels
kubectl get pods -l app=api
kubectl get pods -l 'env in (dev,staging)'
```

Watch:

```bash
kubectl get pods -w
kubectl get pods --watch --field-selector=status.phase=Running
```

---

## Logi i debug

```bash
kubectl logs my-pod
kubectl logs my-pod -c sidecar         # konkretny kontener
kubectl logs my-pod -f                 # follow
kubectl logs my-pod --tail=100
kubectl logs my-pod --since=10m
kubectl logs -l app=api --tail=50
kubectl logs deploy/api -f
kubectl logs job/migrate
kubectl logs --previous my-pod         # poprzedni crash
```

Wejście do poda:

```bash
kubectl exec -it my-pod -- /bin/sh
kubectl exec -it my-pod -c app -- bash
kubectl exec my-pod -- env
kubectl exec my-pod -- ls /etc
```

Port-forward:

```bash
kubectl port-forward pod/my-pod 8080:80
kubectl port-forward svc/api 8080:80
kubectl port-forward deploy/api 8080:8080
```

Debug:

```bash
kubectl attach -it my-pod
kubectl top pods
kubectl top nodes
kubectl debug -it my-pod --image=busybox --target=app
kubectl run tmp --rm -it --image=nicolaka/netshoot -- bash
```

---

## Apply / create / delete

```bash
kubectl apply -f app.yaml
kubectl apply -f ./manifests/
kubectl apply -k ./kustomize/          # kustomize
kubectl apply -f https://example.com/app.yaml

kubectl create -f app.yaml             # błąd, jeśli już istnieje
kubectl replace -f app.yaml
kubectl delete -f app.yaml
kubectl delete pod my-pod
kubectl delete pod my-pod --force --grace-period=0
kubectl delete deploy api --cascade=foreground
```

Dry-run i diff:

```bash
kubectl apply -f app.yaml --dry-run=client -o yaml
kubectl apply -f app.yaml --dry-run=server
kubectl diff -f app.yaml
kubectl get deploy api -o yaml | kubectl neat   # jeśli masz kubectl-neat
```

Generatory (szybki start, potem `apply`):

```bash
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > deploy.yaml
kubectl create service clusterip nginx --tcp=80:80 --dry-run=client -o yaml
kubectl create configmap app-config --from-file=config.yaml --dry-run=client -o yaml
kubectl create secret generic db --from-literal=password=secret --dry-run=client -o yaml
```

---

## Deployment, rollout, skala

```bash
kubectl rollout status deploy/api
kubectl rollout history deploy/api
kubectl rollout undo deploy/api
kubectl rollout undo deploy/api --to-revision=2
kubectl rollout restart deploy/api
kubectl rollout pause deploy/api
kubectl rollout resume deploy/api

kubectl scale deploy/api --replicas=3
kubectl autoscale deploy/api --min=2 --max=10 --cpu-percent=80

kubectl set image deploy/api api=ghcr.io/org/api:1.4.2
kubectl set env deploy/api LOG_LEVEL=debug
kubectl set resources deploy/api -c api --limits=cpu=500m,memory=512Mi
```

Edycja na żywo:

```bash
kubectl edit deploy/api
kubectl patch deploy/api -p '{"spec":{"replicas":3}}'
kubectl annotate pod my-pod owner=ja --overwrite
kubectl label pod my-pod env=prod
kubectl label pod my-pod env-          # usuń label
```

---

## Serwisy, Ingress, DNS

```bash
kubectl get svc
kubectl get endpoints
kubectl get ing
kubectl describe svc api
kubectl describe ing api

# DNS wewnątrz klastra
# <svc>.<ns>.svc.cluster.local
# api.default.svc.cluster.local
```

Typy Service: `ClusterIP` (domyślny) · `NodePort` · `LoadBalancer` · `ExternalName`

```bash
kubectl expose deploy/api --port=80 --target-port=8080 --type=ClusterIP
```

---

## ConfigMap i Secret

```bash
kubectl create configmap app-config --from-literal=FOO=bar
kubectl create configmap app-config --from-file=./config/
kubectl create configmap app-config --from-env-file=.env

kubectl create secret generic db-creds \
  --from-literal=username=app \
  --from-literal=password='p@ss'

kubectl create secret tls api-tls --cert=tls.crt --key=tls.key
kubectl create secret docker-registry ghcr \
  --docker-server=ghcr.io \
  --docker-username=USER \
  --docker-password=TOKEN

kubectl get cm,secret
kubectl get secret db-creds -o jsonpath='{.data.password}' | base64 -d; echo
kubectl edit cm app-config
```

Po zmianie ConfigMap/Secret **zrestartuj pody** (`rollout restart`), same się nie przeładują (chyba że używasz relloada w appce).

---

## Job / CronJob

```bash
kubectl create job migrate --from=cronjob/nightly-migrate
kubectl get jobs
kubectl get cronjobs
kubectl logs job/migrate
kubectl delete job migrate
```

---

## Storage

```bash
kubectl get pv,pvc,sc
kubectl describe pvc data
kubectl get storageclass
```

---

## RBAC i kto może co

```bash
kubectl get sa,role,rolebinding,clusterrole,clusterrolebinding
kubectl auth can-i get pods
kubectl auth can-i delete deploy --as=system:serviceaccount:prod:ci
kubectl create token default
```

---

## Nodes i drain

```bash
kubectl get nodes -o wide
kubectl describe node worker-1
kubectl cordon worker-1
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data
kubectl uncordon worker-1
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule-
```

---

## Kopiowanie plików

```bash
kubectl cp ./local.txt my-pod:/tmp/local.txt
kubectl cp my-pod:/var/log/app.log ./app.log
kubectl cp my-pod:/var/log/app.log ./app.log -c sidecar
```

---

## Wait i warunki

```bash
kubectl wait --for=condition=Ready pod/my-pod --timeout=60s
kubectl wait --for=condition=available deploy/api --timeout=120s
kubectl wait --for=delete pod/my-pod --timeout=30s
```

---

## Kustomize

```bash
kubectl kustomize ./overlays/prod
kubectl apply -k ./overlays/prod
kubectl diff -k ./overlays/prod
```

---

## Helm (najczęściej)

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo nginx
helm install api bitnami/nginx -n prod --create-namespace
helm upgrade --install api ./chart -f values-prod.yaml
helm rollback api 1
helm uninstall api -n prod
helm list -A
helm get values api
helm template api ./chart -f values.yaml
helm diff upgrade api ./chart -f values.yaml   # plugin helm-diff
```

---

## Szybki troubleshooting

| Objaw | Komenda |
|---|---|
| Pod nie wstaje | `kubectl describe pod NAME` → Events na dole |
| CrashLoopBackOff | `kubectl logs NAME --previous` |
| ImagePullBackOff | sekret docker-registry / zła nazwa image |
| Pending | `kubectl describe pod` — brak CPU/RAM albo PVC/node selector |
| Nie łączy się z svc | `kubectl get ep SVC` — puste endpoints = zły selector |
| 503 na Ingress | backend nie Ready albo zły Service port |
| Zmiana configu nic nie dała | `kubectl rollout restart deploy/NAME` |

```bash
# dlaczego pending
kubectl describe pod NAME | sed -n '/Events/,$p'

# które pody nie są Ready
kubectl get pods --field-selector=status.phase!=Running
kubectl get pods | grep -v Running

# resource usage
kubectl top pods --sort-by=memory
kubectl top pods --sort-by=cpu

# kto trzyma PVC
kubectl describe pvc NAME
```

---

## Przydatne one-linery

```bash
# wszystkie obrazy w klastrze
kubectl get pods -A -o jsonpath='{range .items[*]}{.spec.containers[*].image}{"\n"}{end}' | sort -u

# pody per node
kubectl get pods -A -o wide --field-selector spec.nodeName=worker-1

# restart wszystkich deploy w ns
kubectl rollout restart deploy -n prod

# force recreate poda (nowe UID)
kubectl delete pod NAME --force --grace-period=0

# YAML aktualnego deploy bez status/managedFields
kubectl get deploy api -o yaml | yq 'del(.status,.metadata.uid,.metadata.resourceVersion,.metadata.generation,.metadata.creationTimestamp,.metadata.managedFields,.metadata.annotations)'
```

---

## Plugin `krew` (opcjonalnie)

```bash
kubectl krew install ctx ns neat sniff tree
kubectl ctx prod
kubectl ns kube-system
kubectl tree deploy/api
kubectl sniff my-pod -n prod
```

---

## Mini ściąga flag

| Flaga | Co robi |
|---|---|
| `-n` / `--namespace` | namespace |
| `-A` / `--all-namespaces` | wszystkie ns |
| `-l` / `--selector` | label selector |
| `-o yaml\|json\|wide\|name` | format |
| `-f` | plik / katalog manifestów |
| `-k` | kustomize dir |
| `-w` / `--watch` | odświeżaj |
| `--dry-run=client\|server` | nic nie zapisuj |
| `--force --grace-period=0` | zabij poda natychmiast |
| `--tail=N` / `--since=10m` | obcinanie logów |
| `-c` | konkretny kontener |
| `--rm` | usuń poda po `run`/`exec` |
