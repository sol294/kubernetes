
## Volumes et persistance

- **Rôle d’un volume** : dans Kubernetes, un volume associe un répertoire monté dans un ou plusieurs conteneurs à un stockage durable. Ici, le volume `mysql-data` garantit que les fichiers InnoDB survivent aux redémarrages/destructions de Pod.
- **`storageClassName`** : il sélectionne une _StorageClass_ AKS (`managed-csi` par défaut) qui décrit le fournisseur CSI, le SKU de disque managé, la redondance, le chiffrement, etc. Changer la valeur peut impliquer l’usage d’un autre type de disque (Premium vs Standard, ZRS vs LRS) et donc des coûts/performances différents côté Azure.
- **Disparition du Pod MySQL** : le Pod est recréé par le `Deployment`. Kubernetes remonte le même `PersistentVolumeClaim`, donc les données restent intactes. Seul un effacement du PVC (ou du disque) supprimerait les données.
- **Lien PVC → volume physique** : le PVC référence une StorageClass ; le contrôleur CSI provisionne alors un `PersistentVolume` (PV) et associe son identifiant disque Azure au PVC via le champ `claimRef`.
- **Cycle de vie du stockage** : lorsque le PVC est créé, la StorageClass `managed-csi` déclenche automatiquement la création d’un disque managé (provisioning dynamique). Lorsque le PVC est supprimé, la politique `reclaimPolicy` de la StorageClass décide de détruire (`Delete`) ou de conserver (`Retain`) le disque. Les classes AKS par défaut suppriment le disque pour éviter les fuites de ressources.

## Ingress et health probes

- **Rôle d’un Ingress** : il fournit une passerelle L7 unique qui route les requêtes HTTP(S) publiques vers plusieurs Services internes, applique TLS/headers/réécritures et centralise l’exposition.
- **Ingress vs Ingress Controller** : l’objet Ingress est la ressource déclarative. L’Ingress Controller (ex. `ingress-nginx`) est le composant opérateur qui lit ces ressources et configure dynamiquement un proxy (NGINX) pour appliquer les règles.
- **Utilité d’un health probe** : les probes (`readiness`, `liveness`) vérifient que la logique applicative répond correctement (`/health`). Kubernetes ne route pas de trafic vers un Pod non “ready” et redémarre un conteneur qui échoue aux probes de vivacité.
- **Chemin du probe vs routes réelles** : le `readinessProbe` et le `livenessProbe` utilisent l’URL interne `/health` portée par le Service (`clients-api`). Ce chemin doit exister côté FastAPI sans le préfixe Ingress, car les probes sont exécutées directement par le kubelet sur le Pod et n’utilisent pas l’Ingress.
- **Préfixe `/votre_namespace`** : l’Ingress (`manifests/ingress.yaml`) route toute requête commençant par `/brief-clients`. L’application doit connaître ce préfixe pour générer les bonnes URLs ; c’est la raison de la variable `ROOT_PATH` dans `manifests/app-configmap.yaml`. En changeant le préfixe externe, il faut modifier à la fois l’annotation/header de l’Ingress et la valeur `ROOT_PATH`.
- **Décision de santé côté Ingress** : l’Ingress Controller délègue la santé métier aux Services. Il envoie le trafic uniquement vers les endpoints (Pods) que kube-proxy/endpointslices marquent comme “ready”, statut qui provient directement des `readinessProbes`. Si tous les Pods sont non prêts, l’Ingress renvoie des erreurs (ex. 502/503).

## Vérifications conseillées

1. `kubectl get pods -n brief-clients` : s’assurer que les Pods `mysql` et `clients-api` sont en statut `Running`.
2. `kubectl logs deploy/clients-api -n brief-clients` : vérifier les connexions SQL réussies.
3. `kubectl run mysql-client --rm -i --tty --image=mysql:8.4 --restart=Never -n brief-clients -- mysql -h mysql -u clients_api -pclients_api_pwd clients` : tester la base.
4. Exposer temporairement le Service (`kubectl port-forward svc/clients-api 8080:80 -n brief-clients`) pour valider `/health` et `/clients` avant de compter sur l’Ingress.
