# K8s Manager

[English](README.md) | **Français**

Une plateforme auto-hébergée qui transforme un VPS Ubuntu/Debian en hôte Kubernetes
géré, avec un tableau de bord web pour le cluster, le serveur lui-même, les applications,
les domaines, les certificats SSL, les identifiants de registres et les images de conteneurs.

Elle s'installe en une seule commande, **sans Node.js sur le serveur** :

```bash
curl -fsSL https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh | sudo bash
```

Ce dépôt contient les **fichiers de release signés** (voir *Releases*) et la
documentation utilisateur ; le code source est privé. Questions et bugs : ouvrez une issue ici.

(Si Node.js est déjà installé, `npm install -g @zarouati/k8s-manager && sudo env "PATH=$PATH" k8s-manager init` fonctionne aussi.)

---

## Sommaire

1. [Ce que vous obtenez](#1-ce-que-vous-obtenez)
2. [Fonctionnement](#2-fonctionnement)
3. [Prérequis](#3-prérequis)
5. [Installation sur un VPS](#5-installation-sur-un-vps)
6. [Première connexion](#6-première-connexion)
7. [Utiliser le tableau de bord](#7-utiliser-le-tableau-de-bord)
8. [Procédures courantes (pas à pas)](#8-procédures-courantes-pas-à-pas)
9. [Référence de la CLI](#9-référence-de-la-cli)
10. [Exploitation au quotidien](#10-exploitation-au-quotidien)
11. [Mise à jour](#11-mise-à-jour)
12. [Utilisateurs, rôles et sécurité](#12-utilisateurs-rôles-et-sécurité)
13. [Fichiers et services sur le serveur](#13-fichiers-et-services-sur-le-serveur)
14. [Dépannage](#14-dépannage)
15. [Désinstallation](#15-désinstallation)
19. [Limites connues](#19-limites-connues)

---

## 1. Ce que vous obtenez

| Domaine | Fonctionnalités |
|---|---|
| **Kubernetes** | Installation de K3s (ou réutilisation d'un cluster existant), namespace `devops`, vue Cluster, Workloads (Deployments, Pods, ReplicaSets, StatefulSets, DaemonSets, Jobs, CronJobs), Réseau (Services, Ingresses), Configuration (ConfigMaps, Secrets, variables d'environnement, application de YAML), Stockage (PV, PVC, StorageClasses), Monitoring (CPU/RAM par nœud/pod/namespace, événements), logs en direct, gestionnaire de fichiers, éditeur YAML |
| **Workers (multi-VPS)** | Enregistrez autant de serveurs que nécessaire via SSH (clés d'hôte épinglées), avec un agent léger ou comme nœuds Kubernetes existants ; inventaire, historique CPU/RAM/disque/réseau, services, logs, audit de sécurité, maintenance (cordon/drain), ajout au cluster K3s approuvé |
| **API de déploiement CI/CD** | `POST /api/v1/deploy/{namespace}/{deployment}` pour GitHub Actions, GitLab CI, Jenkins… : clés API restreintes, rolling update d'un conteneur, état, historique, rollback, redémarrage, logs, documentation OpenAPI |
| **Serveur (VPS)** | Infos OS/CPU/RAM/disque, état et redémarrage des services (dashboard, nginx, K3s…), logs de l'hôte, sauvegardes, journal d'audit, mise à jour de l'application |
| **Applications** | Assistant de déploiement en 8 étapes vers **Kubernetes**, **Docker autonome** ou un **service existant du VPS** ; état, URL, pods, logs, redémarrage, rollback, suppression |
| **Registry & Images** | Recherche Docker Hub, registres privés (GHCR, GitLab, Harbor, tout registre OCI), tags, métadonnées d'image (digest, architecture, taille, ports, volumes, health check, env) sans pull |
| **Variables d'environnement** | Découvertes depuis l'image (ENV, labels, documentation Docker Hub), éditeur avec indicateurs obligatoire/secret, import/export `.env`, modèles ; les secrets vont dans des Secrets Kubernetes / des fichiers env lisibles par root uniquement |
| **Domain Manager** | Domaines, alias, sous-domaines, redirections, reverse proxy vers n'importe quelle application ; vérifications DNS et HTTP/HTTPS ; protection contre la prise de contrôle de domaine |
| **SSL Manager** | Let's Encrypt (HTTP-01, DNS-01, wildcards), certificats importés, renouvellement automatique, renouveler/révoquer/supprimer/inspecter, états Valide / Expire bientôt / Expiré / Échec du renouvellement / Non configuré |
| **Credentials Manager** | Coffre chiffré (AES-256-GCM) pour tokens Docker Hub, identifiants de registres, tokens GitHub/GitLab, clés SSH, clés cloud, tokens de fournisseurs DNS, mots de passe de bases de données, secrets applicatifs |
| **Utilisateurs** | Authentification JWT intégrée avec MongoDB : utilisateurs, rôles (ADMIN / DEVOPS / DEVELOPER), groupes, profil, changement de mot de passe |
| **Sécurité** | Authentification à deux facteurs (applications TOTP, codes de secours, obligatoire par rôle), limitation par namespace pour un utilisateur ou un groupe (`shop-*`, `team-a`…) |
| **Multi-cluster** | Profils de clusters enregistrés (SSH ou kubeconfig du coffre-fort) ; chaque utilisateur choisit son propre cluster |
| **Alertes** | 11 règles (serveur hors ligne / CPU / mémoire / disque, certificats, déploiements en échec, nœuds, pods en boucle, approbations, sauvegardes) envoyées par e-mail, Slack, Teams, Discord ou webhook signé — au déclenchement et à la résolution |
| **Sauvegarde des données** | Volumes Kubernetes (PVC) et volumes Docker, planification, rétention, arrêt facultatif de l'application, SHA-256, restauration (remplacer / fusionner) |
| **Déploiements sûrs** | Approbation avant les déploiements en production (pas d'auto-approbation), déploiements planifiés, analyse de vulnérabilités Trivy qui bloque les images vulnérables (refus par défaut) |
| **Politiques, GitOps, coûts** | Formulaires pour quotas, limites par défaut, autoscaling (HPA) et modèles de politiques réseau avec aperçu YAML ; état Argo CD / Flux en lecture seule ; coût mensuel par namespace |
| **Langues** | Interface en anglais et en français (sélecteur dans la barre du haut, mémorisé par utilisateur) |

## 2. Fonctionnement

```
                    Internet
                       │  80 / 443
                ┌──────▼──────┐
                │    nginx    │  TLS du dashboard et de vos domaines (SSL Manager)
                └──┬───────┬──┘  autres noms d'hôte → Traefik (ingress K3s, ports 8081/8444)
                   │       │
  dashboard        │       └──────────────▶ apps Kubernetes / conteneurs Docker / services du VPS
  127.0.0.1:3000   │
        ┌──────────▼───────────┐
        │  Backend K8s Manager │  utilisateur k8s-manager (non privilégié, isolé par systemd)
        │  (Express + UI React)│──▶ MongoDB (Docker, 127.0.0.1:27017) : utilisateurs, sessions, coffre
        └──────────┬───────────┘──▶ kubectl (kubeconfig de ServiceAccount, jamais envoyé au navigateur)
                   │ requêtes signées sur un socket unix
        ┌──────────▼───────────┐
        │      host agent      │  root, uniquement des opérations autorisées (certbot, nginx, docker,
        └──────────────────────┘  systemd, sauvegardes) ; chaque action privilégiée est auditée
```

Trois services systemd sont installés et activés au démarrage :

| Service | Exécuté en tant que | Rôle |
|---|---|---|
| `k8s-manager-mongo` | root (conteneur Docker `mongo:8.0`) | Base de données, écoute sur 127.0.0.1 |
| `k8s-manager-agent` | root | Opérations sur l'hôte, socket `/run/k8s-manager/agent.sock` |
| `k8s-manager` | `k8s-manager` | Dashboard + API sur 127.0.0.1:3000 |

La CLI (installeur + host agent) et le dashboard sont des **fichiers de release signés**
distincts sur GitHub Releases ; leur signature Ed25519 est vérifiée avant toute
installation. K8s Manager embarque son propre Node.js dans `/opt/k8s-manager/runtime` :
il n'est pas ajouté au PATH et n'interfère avec aucun Node.js que vous installez vous-même.

Chaque release contient :

| Fichier | Contenu |
|---|---|
| `install.sh` | Installeur bootstrap (fixe la version de Node.js et son SHA-256, contient la clé publique de release) |
| `k8s-manager-cli-<v>.tar.gz` | CLI + installeur + host agent, avec leurs dépendances |
| `k8s-manager-app-<v>.tar.gz` | Dashboard (backend + frontend compilé) |
| `SHA256SUMS` / `SHA256SUMS.sig` | Sommes de contrôle des trois fichiers et leur signature Ed25519 |

## 3. Prérequis

| | |
|---|---|
| OS | Ubuntu 20.04 / 22.04 / 24.04 ou Debian 11 / 12, avec systemd |
| CPU | amd64 **avec AVX** (requis par MongoDB 5+) ou arm64 (ARMv8.2-A) |
| RAM | 2 Gio minimum, 4 Gio recommandés |
| Disque | 10 Gio libres |
| Outils | `curl` (ou `wget`), `tar`, `gzip` — présents sur les images Ubuntu/Debian standard |
| Node.js | **non requis** (installé de façon privée par `install.sh`) ; seule la méthode npm exige Node.js 20.17+ |
| Accès | root / sudo |
| Réseau | HTTPS sortant (github.com, nodejs.org, get.k3s.io, Docker Hub) ; ports 80 et 443 entrants |
| Domaine (optionnel) | un enregistrement A/AAAA pointant vers le serveur, pour le HTTPS |

Vérifier le CPU (amd64 uniquement) :

```bash
grep -q avx /proc/cpuinfo && echo "AVX OK" || echo "Pas d'AVX : MongoDB 5+ ne fonctionnera pas"
```

## 5. Installation sur un VPS

### 5.1 Installation en une commande (recommandé, sans Node.js)

```bash
curl -fsSL https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh | sudo bash
```

`install.sh` affiche d'abord ce qu'il va faire et demande `Continue? [y/N]`, puis :

1. télécharge Node.js (version fixée) depuis nodejs.org, vérifie son SHA-256 par rapport
   à la valeur écrite dans le script et l'installe dans `/opt/k8s-manager/runtime` (hors PATH) ;
2. télécharge la CLI, vérifie la **signature Ed25519** de `SHA256SUMS` et la somme de
   contrôle de la CLI, et l'installe dans `/opt/k8s-manager/cli-bundle` ;
3. crée la commande `/usr/local/bin/k8s-manager` ;
4. lance `k8s-manager init` (l'assistant ci-dessous), qui affiche son propre plan et redemande confirmation.

Passez des options à `init` après `bash -s --` :

```bash
curl -fsSL https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh \
  | sudo bash -s -- --domain manager.example.com --email admin@example.com --firewall
```

Options propres à `install.sh` :

| Option | Signification |
|---|---|
| `--yes` | Aucune confirmation (transmis aussi à `init`) — nécessaire sans terminal (cloud-init, CI) |
| `--no-init` | Installe seulement la commande `k8s-manager` ; lancez `sudo k8s-manager init` plus tard |
| `--from-dir <dossier>` | Utilise une copie locale de la release (`gh release download vX.Y.Z -R ayoubzarouati/k8s-manager-releases -D <dossier>`) |
| `K8SM_RELEASE_BASE_URL=…` (variable d'env.) | Télécharge depuis un miroir au lieu de GitHub |

Vous préférez lire le script d'abord ?

```bash
curl -fsSLO https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh
less install.sh
sudo bash install.sh
```

### 5.1b Alternative : npm (si Node.js 20.17+ est déjà installé)

```bash
npm install -g @zarouati/k8s-manager      # installe uniquement la CLI, n'exécute aucun script d'installation
sudo env "PATH=$PATH" k8s-manager init    # env "PATH=$PATH" permet à sudo de trouver la commande
```

### 5.2 L'assistant de configuration

L'assistant demande :

1. **Domaine principal** (laisser vide pour utiliser l'IP du serveur en HTTP)
2. **Domaines supplémentaires** (par ex. `www.manager.example.com`)
3. **Email** pour Let's Encrypt
4. **HTTPS** oui/non
5. **Port du backend** (3000 par défaut, local uniquement)
6. **Namespace** (`devops` par défaut)
7. **Administrateur** : nom d'utilisateur et mot de passe (un mot de passe fort est généré si vide)
8. **Pare-feu** (ufw : SSH, 80, 443)

Il affiche ensuite le plan complet et demande confirmation avant de modifier quoi que ce soit.

### 5.3 Ce que fait l'installeur

1. Vérifie l'OS, l'architecture, la RAM, le disque, les ports libres, le pare-feu, un Kubernetes existant.
2. Installe `nginx`, `certbot`, `python3`, Docker (s'ils manquent).
3. Installe **K3s** (ou réutilise celui présent), déplace Traefik sur 8081/8444.
4. Crée le namespace et un ServiceAccount `k8s-manager` + kubeconfig.
5. Installe cert-manager et les ClusterIssuers `letsencrypt-prod`/`letsencrypt-staging` (si un email est fourni).
6. Démarre MongoDB dans Docker sur 127.0.0.1 avec des identifiants générés.
7. Télécharge et vérifie la release signée de l'application.
8. Installe et démarre les trois services systemd.
9. Configure nginx ; avec un domaine, vérifie le DNS **avant** de demander le certificat,
   l'obtient auprès de Let's Encrypt, redirige HTTP → HTTPS et active le renouvellement automatique.
10. Vérifie la santé et affiche le récapitulatif :

```
Installation completed successfully.

Dashboard:   https://manager.example.com
HTTP:        redirects to HTTPS
SSL:         active (expires 2027-02-10)
Kubernetes:  installed (K3s v1.31.x)
Namespace:   devops
Version:     1.0.2
Admin:       admin / <mot de passe généré — affiché une seule fois>
```

**Conservez le mot de passe administrateur** ; il n'est affiché qu'une fois (récupération avec `k8s-manager admin reset-password`).

Chaque étape est idempotente : relancer `init` ou `install` reprend une installation
interrompue et saute ce qui est déjà fait.

### 5.4 Exemples non interactifs

```bash
URL=https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh

# IP seule, HTTP, mot de passe admin généré, aucune question
curl -fsSL $URL | sudo bash -s -- --yes

# Domaine + HTTPS + pare-feu, mot de passe admin choisi
curl -fsSL $URL | sudo K8SM_ADMIN_PASSWORD='Choisir-Un-M0t-De-Passe-Fort' bash -s -- --yes \
  --domain manager.example.com --extra-domain www.manager.example.com \
  --email admin@example.com --firewall

# Une fois installée, la commande est disponible directement :
sudo k8s-manager init --domain manager.example.com --email admin@example.com --staging   # certificats de test
sudo k8s-manager init --existing-cluster --kubeconfig /root/.kube/config                # cluster existant
sudo k8s-manager init --skip-kubernetes                                                 # dashboard seul
k8s-manager init --dry-run --domain manager.example.com --email admin@example.com       # plan uniquement
```

(Avec la méthode npm, préfixez par `sudo env "PATH=$PATH"` au lieu de `sudo`.)

### 5.5 DNS pour le HTTPS

Avant de lancer `init` avec `--domain`, créez chez votre fournisseur DNS :

| Type | Nom | Valeur |
|---|---|---|
| A | `manager.example.com` | IPv4 publique du serveur |
| AAAA (optionnel) | `manager.example.com` | IPv6 publique du serveur |

Vérification : `dig +short manager.example.com` doit renvoyer l'IP du serveur. Les ports
80 et 443 doivent aussi être ouverts dans le pare-feu de l'hébergeur (security group).

### 5.6 Installer sur un serveur qui exécute déjà Kubernetes

L'installeur détecte un cluster existant et le réutilise : il n'installe jamais K3s à côté
d'une autre distribution.

**1. Vérifier le serveur** (prérequis du §3 ; sur amd64, MongoDB exige AVX) :

```bash
grep -q avx /proc/cpuinfo && echo "AVX OK" || echo "Pas d'AVX : MongoDB ne démarrera pas"
```

**2. Installer**

* **Le cluster est K3s** : lancez l'installation habituelle en une commande. K3s est
  réutilisé, rien n'est réinstallé. Si son Traefik occupe les ports 80/443, l'installeur
  demande avant de le déplacer sur 8081/8444 ; le trafic Ingress continue de passer par nginx.

  ```bash
  curl -fsSL https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh | sudo bash
  ```

* **Autre distribution (kubeadm, RKE2, MicroK8s, cluster managé…)** : installez seulement
  la commande, puis lancez l'assistant avec un kubeconfig administrateur. Le tableau de bord
  crée son propre ServiceAccount et ne conserve pas ce kubeconfig. Les kubeconfigs qui
  exécutent des programmes externes (plugins `exec`, p. ex. l'authentification EKS/GKE)
  sont refusés.

  ```bash
  curl -fsSL https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh | sudo bash -s -- --no-init
  sudo k8s-manager init --existing-cluster --kubeconfig /root/.kube/config
  ```

  Avec un domaine et HTTPS :

  ```bash
  sudo k8s-manager init --existing-cluster --kubeconfig /root/.kube/config \
    --domain manager.example.com --email admin@example.com --firewall
  ```

**3. Points à vérifier sur un serveur déjà en service**

| Sujet | Que faire |
|---|---|
| Ports 80/443 | Le nginx de l'hôte les prend. Si un autre contrôleur Ingress (p. ex. ingress-nginx en `hostPort`) ou un serveur web (Apache, Caddy…) les utilise, libérez-les ou utilisez `--http-port` / `--https-port`. |
| cert-manager | Installé quand `--email` est fourni. S'il est déjà dans le cluster, ajoutez `--no-cert-manager`. |
| Pare-feu | `--firewall` active ufw (SSH, 80, 443 uniquement). Ne l'utilisez pas si le serveur a déjà des règles nécessaires au cluster (6443, NodePorts…). |
| Aperçu | `--dry-run` affiche le plan sans rien modifier ; l'assistant demande aussi confirmation avant de l'appliquer. |

À la fin, l'administrateur et un mot de passe généré (affiché une seule fois) sont
indiqués : connectez-vous sur `http://<ip-du-serveur>` ou votre domaine et changez le mot
de passe dans **Profil**.

## 6. Première connexion

1. Ouvrez l'URL affichée à la fin (`https://manager.example.com` ou `http://IP_DU_SERVEUR`).
2. Connectez-vous avec le compte administrateur.
3. Allez dans **Profile** et changez le mot de passe s'il a été généré.
4. Allez dans **Users** pour créer les comptes de votre équipe (voir [§12](#12-utilisateurs-rôles-et-sécurité)).

Sessions : le jeton d'accès dure 15 minutes et se renouvelle automatiquement ; vous restez
connecté 7 jours sauf si vous vous déconnectez.

## 7. Utiliser le tableau de bord

| Page | Ce qu'on y fait |
|---|---|
| **Dashboard** | Vue d'ensemble du cluster et de l'activité récente |
| **Cluster** | Version Kubernetes/K3s, nœuds, santé des composants |
| **Workloads** | Deployments, Pods, StatefulSets, DaemonSets, Jobs, CronJobs : voir/éditer le YAML, scaler, supprimer |
| **Deployments / Pods** | Gestion classique des déploiements, détails des pods, redémarrage, logs |
| **Networking** | Services, Ingresses, ports exposés |
| **Configuration** | ConfigMaps, Secrets (valeurs masquées sauf pour ADMIN), variables d'env. des déploiements, appliquer du YAML |
| **Storage** | PersistentVolumes, PVCs, StorageClasses |
| **Monitoring** | CPU / mémoire par nœud, pod et namespace, état des pods, événements |
| **Logs** | Logs en direct de n'importe quel pod |
| **Namespaces** | Créer/supprimer des namespaces, consommation par namespace |
| **Files** | Espace de travail pour les manifestes (`/var/lib/k8s-manager/workspace`), générer et déployer des fichiers |
| **Host** | Infos du VPS, services (redémarrage), logs de l'hôte, sauvegardes, journal d'audit, mise à jour de l'application |
| **Workers** | Tous les serveurs VPS : état, consommation, rôle Kubernetes, détail par worker (monitoring, services, logs, sécurité, ajout au cluster) |
| **CI/CD Deployments** | Cibles de déploiement, clés API, historique des opérations, exemples de pipelines par cible, lien vers la documentation OpenAPI |
| **Applications** | Toutes les apps déployées via K8s Manager : état, URL, image, pods, SSL, logs, redémarrage, rollback, suppression |
| **Deploy** | L'assistant de déploiement |
| **Registry & Images** | Rechercher des images, lister les tags, inspecter les métadonnées, pull sur l'hôte |
| **SSL Manager** | Tous les certificats et leur état ; émettre, importer, renouveler, révoquer, supprimer, tester le HTTPS |
| **Domain Manager** | Tous les domaines ; ajouter, modifier, supprimer, vérifier DNS/HTTP/HTTPS |
| **Credentials** | Le coffre chiffré |
| **Users / Roles / Groups** | Administration des comptes (ADMIN) |
| **Settings** | Connexion au cluster (local ou distant via SSH) |

## 8. Procédures courantes (pas à pas)

### 8.1 Ajouter un compte Docker Hub

1. Sur Docker Hub : *Account settings → Personal access tokens → Generate* (la lecture seule suffit pour le pull).
2. Dans K8s Manager : **Credentials → Add → Docker Hub** : nom d'utilisateur + le **token d'accès**
   (les mots de passe de compte ne sont pas acceptés).
3. Cliquez sur **Test**. Le token est chiffré et n'est plus jamais affiché ; pour le changer,
   modifiez l'identifiant et saisissez-en un nouveau.

### 8.2 Ajouter un registre privé (GHCR, GitLab, Harbor…)

**Credentials → Add → Container registry** :

| Registre | URL | Utilisateur | Token |
|---|---|---|---|
| GitHub (GHCR) | `ghcr.io` | nom d'utilisateur GitHub | PAT avec `read:packages` |
| GitLab | `registry.gitlab.com` | nom d'utilisateur GitLab | deploy token / PAT avec `read_registry` |
| Harbor / Quay / autre | hôte du registre, ex. `registry.example.com` | robot/utilisateur | token ou mot de passe |

Puis **Test**.

### 8.3 Inspecter une image

**Registry & Images** → recherche (Docker Hub) ou saisie d'une référence complète
(`nginx:1.27`, `ghcr.io/org/app:2.1`) → choisissez l'identifiant pour les images privées →
**Inspect**. Vous voyez le digest, les plateformes, la taille, les couches, les ports, les
volumes, le health check, l'utilisateur, l'entrypoint, les labels et les variables
d'environnement. Aucun pull n'est nécessaire.

### 8.4 Déployer une application (assistant)

**Deploy** → suivez les 8 étapes :

1. **Application** : nom, cible (*Kubernetes*, *Docker* ou *service existant du VPS*), namespace.
2. **Image** : image + tag, identifiant de registre si privée. L'image est inspectée.
3. **Environnement** : les variables découvertes sont pré-remplies avec leur source
   (image / label / documentation). Remplissez les obligatoires, marquez les secrets comme
   *sensibles*, importez un `.env` ou prenez une valeur dans un identifiant du coffre.
4. **Réseau** : port du conteneur, réplicas, domaine optionnel.
5. **SSL** : aucun, un nouveau certificat Let's Encrypt, ou un certificat existant.
6. **Stockage** : volumes / PVCs (taille, point de montage).
7. **Ressources** : requests et limits CPU/mémoire, sondes de santé.
8. **Vérification & déploiement** : manifestes générés (secrets masqués) → **Deploy**.

Après le déploiement, le résultat affiche l'état, l'URL, l'image, le namespace, les pods,
le SSL et des boutons pour les logs, le redémarrage et le rollback. Tout se retrouve aussi
dans **Applications**.

Ce qui est créé :

* **Kubernetes :** Deployment, Service, Ingress (avec un domaine), ConfigMap (variables
  normales), Secret (variables sensibles), imagePullSecret (registre privé), PVCs.
* **Docker :** conteneur `k8sm-<nom>` avec politique de redémarrage et limites ; variables
  dans un fichier env lisible par root uniquement. Si la nouvelle version n'est pas saine,
  la précédente est restaurée.
* **Service du VPS :** uniquement une route nginx (+ HTTPS) vers par ex. `http://127.0.0.1:8080`.

**Redéployer** avec le même nom conserve les valeurs sensibles que vous ne ressaisissez
pas (*keep stored value*). **Rollback** revient à la révision précédente.

### 8.5 Déclarer les variables dans votre propre image

L'assistant n'invente jamais de variables. Documentez les vôtres avec des labels :

```dockerfile
LABEL io.k8s-manager.env.DATABASE_URL='{"required":true,"description":"URL PostgreSQL"}'
LABEL io.k8s-manager.env.JWT_SECRET='{"required":true,"secret":true}'
LABEL io.k8s-manager.env.LOG_LEVEL='{"default":"info","pattern":"^(debug|info|warn|error)$"}'
```

### 8.6 Mettre une application sur un domaine en HTTPS

1. Créez l'enregistrement DNS (`A app.example.com → IP du serveur`).
2. **Domain Manager → Add domain** : domaine, alias (`www.app.example.com`), cible
   (app Kubernetes, conteneur Docker, adresse locale ou redirection), *HTTPS activé*,
   *Forcer HTTPS*.
3. K8s Manager vérifie le DNS, crée la route HTTP, demande le certificat, active le HTTPS
   et vérifie le tout. Si une étape échoue, la configuration précédente est restaurée.

### 8.7 Certificat wildcard (`*.example.com`)

Les wildcards exigent DNS-01 :

1. **Credentials → Add → DNS provider** (Cloudflare, DigitalOcean, Linode, OVH ou RFC 2136)
   avec un token API autorisé à modifier la zone. Exemple pour Cloudflare : token avec
   *Zone → DNS → Edit* sur la zone.
2. **SSL Manager → Issue certificate** : domaines `example.com, *.example.com`,
   challenge **DNS-01**, choisissez l'identifiant DNS.

### 8.8 Importer votre propre certificat

**SSL Manager → Import** : collez le certificat (avec la chaîne) et la clé privée. La
correspondance clé/certificat et l'expiration sont vérifiées ; un remplacement n'est activé
qu'une fois accepté par nginx. La clé privée n'est plus jamais affichée.

### 8.9 Renouvellement

Le renouvellement est automatique (`certbot.timer`, deux fois par jour ; renouvelle 30 jours
avant l'expiration). Après chaque renouvellement, nginx est rechargé et les secrets TLS
Kubernetes sont resynchronisés. Dans **SSL Manager**, vous pouvez renouveler manuellement,
désactiver le renouvellement automatique par certificat, lire les logs de renouvellement et
tester le HTTPS. État *Expire bientôt* = 21 jours restants ou moins.

### 8.10 Ajouter un VPS comme worker

1. **Credentials → Add → SSH key** : collez la clé privée (elle reste chiffrée).
2. **Workers → Add worker → SSH** : hôte, port, utilisateur, clé → **Test connection**.
3. Comparez l'empreinte de la clé d'hôte affichée avec celle du serveur
   (`for f in /etc/ssh/ssh_host_*_key.pub; do ssh-keygen -lf $f; done`), cochez la confirmation, testez à nouveau, **Register**.
4. Optionnel : **Join cluster** (approbation tapée) pour en faire un nœud worker K3s.

Pas d'accès SSH ? Utilisez **Add worker → Agent** et lancez la commande d'une ligne sur le serveur.
Détails (en anglais) : [`docs/WORKERS.md`](docs/WORKERS.md).

### 8.11 Déployer depuis la CI/CD (GitHub Actions, GitLab, Jenkins)

1. **CI/CD Deployments → New target** : Deployment, conteneur, dépôts d'images autorisés, opérations.
2. **API keys → New API key** : limitez-la à la ou aux cibles ; copiez la clé (affichée une seule fois).
3. Ajoutez `K8S_MANAGER_URL` et `K8S_MANAGER_API_KEY` aux secrets de la CI et appelez :

```bash
curl --fail-with-body -X POST "$K8S_MANAGER_URL/api/v1/deploy/production/spotlight-backend"   -H "Authorization: Bearer $K8S_MANAGER_API_KEY" -H "Content-Type: application/json"   -d '{"image": "ayoubzarouati/spotlight-backend:v2.4.0", "wait": true, "timeout": 180, "autoRollback": true}'
```

L'appel ne renvoie 200 que si le rolling update s'est réellement terminé (sinon 422/504 avec un
code d'erreur). L'onglet **Documentation** génère des pipelines complets par cible ; la référence
interactive est sur `/api/v1/docs/`. Détails (en anglais) : [`docs/CICD_API.md`](docs/CICD_API.md).

### 8.12 Changer la clé maîtresse du coffre

```bash
sudo k8s-manager vault rotate-key
sudo k8s-manager restart          # les identifiants sont rechiffrés avec la nouvelle clé au démarrage
```

### 8.13 Activer l'authentification à deux facteurs

1. **Profil → Authentification à deux facteurs → Configurer** : scannez le QR code avec Google
   Authenticator, Microsoft Authenticator, Authy, 1Password… et saisissez le code à 6 chiffres.
2. Enregistrez les 10 codes de secours (chacun fonctionne une fois si vous perdez votre téléphone).
3. Les administrateurs peuvent l'imposer à des rôles entiers dans **Utilisateurs → Politique de
   sécurité** ; les utilisateurs concernés devront la configurer à leur prochaine connexion.
   Téléphone perdu : **Utilisateurs → Réinitialiser la 2FA**, ou sur le serveur
   `sudo k8s-manager admin reset-password <utilisateur>` (supprime aussi la 2FA).

### 8.14 Limiter un utilisateur ou une équipe à certains namespaces

**Utilisateurs → Namespaces** (ou **Groupes → Namespaces** pour toute une équipe) : saisissez des
motifs comme `shop-*, team-a, *-staging`. Le compte ne voit et ne modifie plus que ces namespaces
(listes, application de YAML, journaux, déploiements, CI/CD, sauvegardes, coûts). Les comptes limités
n'ont pas accès aux fonctions globales : kubectl brut, nœuds, serveurs, hôte, gestionnaire de fichiers,
SSL/domaines, autres clusters. Les administrateurs ne sont jamais limités.

### 8.15 Travailler avec plusieurs clusters

1. Enregistrez un kubeconfig (**Identifiants → Kubeconfig**) ou une clé SSH vers un serveur qui a kubectl.
2. **Clusters → Ajouter un cluster**, puis **Utiliser**. Toutes les pages affichent ce cluster — pour
   vous uniquement ; les autres utilisateurs gardent le leur. Le nom du cluster s'affiche dans la barre
   du haut (cliquez pour changer). Les kubeconfigs qui lancent des programmes externes (plugins `exec`)
   sont refusés. Les pages d'infrastructure (Serveurs, CI/CD, Sauvegardes, Alertes, SSL, Domaines,
   Applications) utilisent toujours le cluster local.

### 8.16 Alertes

1. **Identifiants** : ajoutez un *Serveur SMTP* (e-mail) ou une *URL de chat / webhook* (Slack, Teams,
   Discord ou webhook générique avec un secret de signature facultatif).
2. **Alertes → Canaux → Nouveau canal**, puis **Tester**.
3. **Alertes → Règles → Ajouter les règles recommandées**, puis modifiez chaque règle pour choisir ses
   canaux et seuils. Les alertes en cours apparaissent aussi dans la cloche ; prenez-les en compte ou
   mettez-les en sourdine une heure. Les webhooks génériques sont signés :
   `x-k8smanager-signature: sha256=HMAC(secret, "<timestamp>.<corps>")`.

### 8.17 Sauvegarder et restaurer les données des applications

**Sauvegardes → Nouvelle politique** : choisissez un PVC (et le déploiement qui l'utilise, pour
l'arrêter pendant la sauvegarde et obtenir des fichiers de base de données cohérents) ou un volume
Docker (administrateurs), une fréquence (manuelle, horaire, toutes les 6/12 h, quotidienne ou
hebdomadaire à une heure UTC) et le nombre d'archives à garder. **Restaurer** demande de taper le nom du
volume ; *Remplacer* supprime d'abord les données actuelles, *Fusionner* écrase seulement les fichiers.
Les archives sont dans `/var/lib/k8s-manager/app-backups` — copiez les plus importantes hors du serveur.

### 8.18 Approbations, déploiements planifiés et analyse des images

Modifiez une cible CI/CD : **Exiger une approbation** (qui peut approuver, expiration) et/ou **Analyser
l'image (Trivy)** (bloquer à partir de CRITICAL / HIGH / MEDIUM / LOW). Les déploiements protégés
attendent dans le panneau **En attente** de CI/CD (`202` avec `status: pending_approval` pour l'API) ;
le demandeur ne peut jamais approuver sa propre demande. **Planifier pour plus tard** (ou `"scheduleAt"`
dans l'API, jusqu'à 30 jours) lance le déploiement à l'heure choisie. Si l'analyseur est indisponible,
le déploiement est refusé. Dans **Registre & images**, **Analyser les vulnérabilités** affiche les
résultats pour n'importe quelle image.

### 8.19 Politiques, GitOps et coûts

* **Politiques** : quotas, limites par défaut, autoscaling et modèles de politiques réseau ;
  **Aperçu** montre le YAML, **Appliquer** le crée ou le met à jour.
* **GitOps** : synchronisation et santé, en lecture seule, des Applications Argo CD et des
  Kustomizations / HelmReleases Flux.
* **Coûts** : indiquez le **Coût mensuel** de chaque serveur dans Serveurs (ou un prix par défaut dans
  Coûts). Le prix mensuel de chaque nœud est réparti entre les namespaces selon le CPU et la mémoire
  demandés par leurs pods — une estimation, pas une facture.

### 8.20 Langue

Cliquez sur **EN / FR** dans la barre du haut (ou **Profil → Langue**). Le choix est enregistré sur votre compte.

## 9. Référence de la CLI

Lancez `k8s-manager <commande> --help` pour toutes les options. Les commandes qui modifient le système nécessitent `sudo`.

| Commande | Rôle |
|---|---|
| `init` | Configuration initiale interactive |
| `install` | Installation / réparation / reprise non interactive avec la configuration enregistrée |
| `configure` | Changer domaine, email, ports, pare-feu… et réappliquer |
| `start` / `stop` / `restart` | Piloter MongoDB, l'agent et le dashboard |
| `status [--json]` | Services, santé, version et URL |
| `doctor [--json]` | Diagnostic complet avec corrections suggérées (code de sortie 1 en cas de problème) |
| `update [version]` | Installer une autre release du dashboard (sauvegarde d'abord, rollback automatique si non sain) |
| `upgrade [version] [--from-dir <dossier>]` | Mettre à jour la CLI (et son runtime Node.js) vers une nouvelle release, puis réappliquer. Utilise le `install.sh` signé pour une installation bootstrap, npm pour une installation npm |
| `backup [--list]` | Sauvegarder configuration, secrets, certificats et base de données |
| `restore <id> [--skip-database]` | Restaurer une sauvegarde |
| `admin reset-password <utilisateur>` | Récupération de compte (donne ADMIN, crée l'utilisateur s'il manque) |
| `vault rotate-key` | Nouvelle clé maîtresse du coffre |
| `uninstall [--purge] [--remove-backups] [--remove-kubernetes]` | Supprimer K8s Manager |

Options de `init` / `install` / `configure` :

| Option | Signification |
|---|---|
| `--domain <d>` | Domaine du dashboard (HTTPS avec `--email`) |
| `--extra-domain <d>` | Domaine supplémentaire du dashboard (répétable ou séparé par des virgules) |
| `--email <e>` | Email Let's Encrypt / cert-manager |
| `--namespace <n>` | Namespace Kubernetes (`devops` par défaut) |
| `--port <p>` | Port du backend sur 127.0.0.1 (3000 par défaut) |
| `--http-port` / `--https-port` | Ports publics (80 / 443 par défaut) |
| `--skip-kubernetes` | Ne pas installer ni gérer Kubernetes |
| `--existing-cluster --kubeconfig <fichier>` | Gérer un cluster existant |
| `--k3s-version <v>` | Fixer la version de K3s (ex. `v1.31.4+k3s1`) |
| `--app-version <v>` | Release du dashboard à installer |
| `--artifact <chemin\|url>` | Installer depuis un artefact local/distant (toujours vérifié par signature) |
| `--release-url <url>` | URL de base des téléchargements de release |
| `--admin-user`, `--admin-email`, `--admin-password-file` | Premier administrateur (ou `K8SM_ADMIN_PASSWORD`) |
| `--no-tls` | Domaine en HTTP uniquement |
| `--no-cert-manager` | Ne pas installer cert-manager |
| `--firewall` / `--no-firewall` | Activer ufw (SSH reste ouvert) / ne pas toucher au pare-feu |
| `--skip-dns-check` | Demander les certificats sans vérifier le DNS |
| `--staging` | Certificats Let's Encrypt de test (staging) |
| `--mongo-image <img>` | Image MongoDB (`mongo:8.0` par défaut) |
| `--only <étapes>` | N'exécuter que certaines étapes |
| `--allow-unsupported` | Continuer sur une version d'OS non supportée |
| `--dry-run` | Montrer ce qui serait fait |
| `-y, --yes` | Aucune confirmation |
| `--force` | Refaire les étapes même si elles semblent terminées |
| `-v, --verbose` | Afficher la sortie des commandes |

## 10. Exploitation au quotidien

```bash
k8s-manager status                         # tout fonctionne ?
sudo k8s-manager doctor                    # diagnostiquer les problèmes
sudo k8s-manager restart

# Changer le domaine ou ajouter le HTTPS plus tard
sudo k8s-manager configure --domain nouveau.example.com --email admin@example.com

# Mettre à jour le dashboard (sauvegarde d'abord, rollback si non sain)
sudo k8s-manager update                    # dernière version
sudo k8s-manager update 1.1.0              # version précise

# Mettre à jour la CLI elle-même
sudo k8s-manager upgrade                   # dernière version (CLI + runtime Node.js + dashboard correspondant)
sudo k8s-manager upgrade 1.1.0

# Sauvegardes
sudo k8s-manager backup
sudo k8s-manager backup --list
sudo k8s-manager restore <id>

# Mot de passe oublié
sudo k8s-manager admin reset-password admin

# Logs
journalctl -u k8s-manager -f               # dashboard
journalctl -u k8s-manager-agent -f         # host agent
journalctl -u k8s-manager-mongo -f         # base de données
sudo tail -f /var/log/k8s-manager-agent/audit.log
```

kubectl sur le serveur : `sudo k3s kubectl get pods -n devops`.

Passer à une nouvelle version (depuis GitHub, une release privée ou un build local) : voir [§11](#11-mise-à-jour).

## 11. Mise à jour

Il existe deux types de mise à jour :

| Commande | Ce qui est mis à jour | Quand l'utiliser |
|---|---|---|
| `sudo k8s-manager upgrade [version]` | **Tout** : CLI + host agent + runtime Node.js privé + dashboard, puis réapplication des services et de la configuration | Méthode normale pour passer à une nouvelle version |
| `sudo k8s-manager update [version]` | **Dashboard seul** (backend + interface web) | Mise à jour rapide du dashboard, ou retour à une version précédente du dashboard |

**Ce qui est conservé :** utilisateurs, rôles, groupes, sessions, coffre d'identifiants,
configuration (`/etc/k8s-manager`), certificats, domaines, applications déployées et
workloads Kubernetes. La base de données et `/etc/k8s-manager` ne sont jamais remplacées.

**Chaque téléchargement est vérifié** : signature Ed25519 de `SHA256SUMS` et SHA-256 de
chaque fichier. Un fichier modifié ou corrompu est refusé et rien n'est changé.

### 11.1 Avant la mise à jour

```bash
sudo k8s-manager status          # tout est sain ?
sudo k8s-manager backup          # copie de sécurité (config, secrets, certificats, base de données)
```

`update` fait une sauvegarde automatiquement ; pour `upgrade`, faites-en une vous-même.

### 11.2 Mise à jour depuis GitHub (dépôt public)

```bash
sudo k8s-manager upgrade           # dernière release
sudo k8s-manager upgrade 1.0.3     # une version précise
```

### 11.3 Serveurs installés avant la 1.3.1 (ancienne URL de release)

Jusqu'à la 1.3.0, les releases étaient téléchargées depuis le dépôt source, désormais privé. Les
serveurs installés avec ces versions ont encore l'ancienne URL dans
`/etc/k8s-manager/config.json` : `update` / `upgrade` y échouent. Basculez-les une fois
vers le dépôt public des releases :

```bash
curl -fsSL https://github.com/ayoubzarouati/k8s-manager-releases/releases/latest/download/install.sh \
  | sudo bash -s -- --yes --no-init       # installe seulement la nouvelle CLI
sudo k8s-manager upgrade --force          # réapplique l'installation et le dashboard correspondant
```

À partir de la 1.3.1, la CLI remplace automatiquement l'ancienne URL par la nouvelle ;
les serveurs qui utilisent un miroir (`--release-url`) le conservent.

### 11.5 Installation faite avec npm au lieu d'install.sh

```bash
sudo env "PATH=$PATH" k8s-manager upgrade          # npm install -g, puis réapplication
```

### 11.6 Ce que fait `upgrade`

1. Vérifie la signature du `install.sh` de la nouvelle release.
2. L'exécute avec `--no-init` : installe le nouveau runtime Node.js et la nouvelle CLI (signature et sommes de contrôle vérifiées).
3. Lance `k8s-manager install --yes --app-version <nouvelle>` : met à jour le host agent, les
   services systemd et nginx, installe la nouvelle release du dashboard et redémarre les services.
4. Vérifie la santé.

### 11.7 Après la mise à jour

```bash
k8s-manager --version        # nouvelle version
k8s-manager status           # Application : <nouvelle version>, Health : healthy
```

Dans le navigateur, faites **Ctrl+F5** (Cmd+Maj+R sur macOS) pour charger la nouvelle
interface. Vous restez connecté.

### 11.8 Revenir en arrière

* `update` revient **automatiquement** en arrière si le nouveau dashboard n'est pas sain.
* Les 3 dernières releases du dashboard restent dans `/opt/k8s-manager/releases/` ; revenez à
  l'une d'elles avec `sudo k8s-manager update <version précédente>` (ajoutez `--artifact <fichier>` pour une release privée ou locale).
* Retour complet à l'état d'avant la mise à jour :

  ```bash
  sudo k8s-manager backup --list
  sudo k8s-manager restore <id de sauvegarde>
  ```

### 11.9 Problèmes de mise à jour

| Problème | Solution |
|---|---|
| "already installed" | Vous êtes déjà sur cette version ; ajoutez `--force` pour la réinstaller |
| `404` / "not found" au téléchargement | Release non publiée, ou dépôt privé → voir §11.3 |
| "checksum mismatch" / "signature verification FAILED" | Fichier corrompu ou modifié ; rien n'a été changé. Retéléchargez-le |
| Dashboard non sain après la mise à jour | `sudo k8s-manager doctor`, `journalctl -u k8s-manager -n 100` ; revenez en arrière avec §11.8 |
| L'ancienne interface s'affiche encore | Videz le cache du navigateur (Ctrl+F5) |

## 12. Utilisateurs, rôles et sécurité

| Rôle | Droits |
|---|---|
| **ADMIN** | Tout : utilisateurs/rôles/groupes, identifiants, domaines, SSL, opérations sur l'hôte, mises à jour |
| **DEVOPS** | Cluster, workloads, déploiements, images, lecture des infos de l'hôte, utiliser (sans gérer) les identifiants |
| **DEVELOPER** | Dashboard, logs, son propre profil |

Les groupes peuvent porter des rôles ; les rôles effectifs d'un utilisateur = ses rôles + ceux de ses groupes.
Utilisateurs et groupes peuvent aussi être limités à des motifs de namespaces (accès effectif = union des
motifs de l'utilisateur et de ses groupes) ; ADMIN n'est jamais limité.

Mesures de sécurité :

* Mots de passe hachés avec argon2id (12 caractères minimum, majuscule/minuscule et chiffre) ;
  5 échecs de connexion verrouillent le compte 15 minutes ; limitation du débit de connexion
  dans l'application et dans nginx.
* Authentification à deux facteurs facultative (TOTP, RFC 6238) : le secret est chiffré avec la clé du
  coffre-fort, les codes ne peuvent pas être rejoués, les codes de secours sont stockés hachés ; les
  administrateurs peuvent l'imposer par rôle.
* Jetons d'accès JWT (15 min) gardés en mémoire ; jeton de rafraîchissement dans un cookie
  HttpOnly, SameSite=Strict, renouvelé à chaque utilisation ; la détection de réutilisation révoque la session.
* Le dashboard tourne sans privilèges et isolé ; les opérations root passent uniquement par le
  host agent (requêtes signées à usage unique, opérations autorisées, RBAC, audit). Aucun shell
  n'est jamais exposé au navigateur.
* Identifiants chiffrés en AES-256-GCM ; la clé maîtresse est hors de la base de données
  (`/etc/k8s-manager/vault.key`) ; les secrets ne sont jamais renvoyés au navigateur ni écrits dans les logs.
* Les clés privées des certificats restent dans des fichiers accessibles à root uniquement.
* Secrets générés à l'installation ; rien n'est codé en dur. Artefacts de release vérifiés par signature.
* Le port de l'API Kubernetes n'est pas ouvert dans le pare-feu.

## 13. Fichiers et services sur le serveur

| Chemin | Contenu |
|---|---|
| `/etc/k8s-manager/` | `config.json`, `app.env`, `mongo.env`, `agent.key`, `vault.key`, `kubeconfig`, `domains.json`, certificats importés, état d'installation |
| `/opt/k8s-manager/` | `runtime/` (Node.js privé), `cli-bundle/` (CLI installée par install.sh), `cli/` (host agent), `releases/<v>` + lien `current` |
| `/usr/local/bin/k8s-manager` | Commande créée par install.sh |
| `/var/lib/k8s-manager/` | Données du dashboard, espace de travail des fichiers |
| `/var/lib/k8s-manager-mongo/` | Données MongoDB |
| `/var/lib/k8s-manager-agent/` | Révisions des applications Docker |
| `/etc/letsencrypt/` | Certificats Let's Encrypt (certbot) |
| `/var/backups/k8s-manager/` | Sauvegardes |
| `/var/log/k8s-manager*/` | Log de l'installeur, journaux d'audit, événements SSL |
| `/etc/nginx/sites-available/k8s-manager*` | Configuration nginx générée |

## 14. Dépannage

Commencez par `sudo k8s-manager doctor` — il vérifie chaque composant et propose des corrections.

| Problème | Solution |
|---|---|
| `k8s-manager: command not found` | Installation bootstrap : relancez `install.sh --no-init` pour recréer `/usr/local/bin/k8s-manager`. Installation npm avec sudo : utilisez `sudo env "PATH=$PATH" k8s-manager …` |
| `install.sh` : "No terminal to confirm on" | Ajoutez `--yes` : `curl … \| sudo bash -s -- --yes` |
| `install.sh` : erreur de checksum ou de signature | Le téléchargement est corrompu ou a été altéré ; rien n'a été installé. Réessayez et signalez-le si cela persiste |
| Installation interrompue | Relancez `sudo k8s-manager install` — elle reprend |
| "DNS does not point to this server" | Corrigez l'enregistrement A, attendez la propagation (`dig +short domaine`), réessayez. `--skip-dns-check` seulement si vous savez que le DNS est correct (ex. derrière un proxy) |
| Échec Let's Encrypt | Le port 80 doit être joignable depuis internet (pare-feu de l'hébergeur). Testez d'abord avec `--staging` pour éviter les limites de débit |
| Proxy Cloudflare (nuage orange) | Utilisez DNS-01 avec un identifiant Cloudflare, ou passez l'enregistrement en *DNS only* pendant l'émission |
| MongoDB ne démarre pas | `journalctl -u k8s-manager-mongo` ; sur amd64 vérifiez l'AVX (voir §3) |
| Port 80/443 déjà utilisé | Arrêtez l'autre serveur web (Apache, Caddy…) ou utilisez `--http-port/--https-port` |
| Le dashboard affiche 502 | `sudo k8s-manager restart`, puis `journalctl -u k8s-manager -n 100` |
| Compte verrouillé | `sudo k8s-manager admin reset-password admin` |
| Échec du pull d'une image privée | **Credentials → Test** ; pour Docker Hub, utilisez un token d'accès ; vérifiez le chemin de l'image |
| Application bloquée en Pending | **Monitoring → Events** ou `sudo k3s kubectl describe pod <pod> -n <ns>` (souvent ressources ou PVC) |
| Une mise à jour a cassé quelque chose | `update` fait un rollback automatique ; ou `sudo k8s-manager update <version précédente>` |

## 15. Désinstallation

```bash
sudo k8s-manager uninstall                       # supprime les services, garde les données et K3s
sudo k8s-manager uninstall --purge               # aussi configuration, secrets, base de données, logs
sudo k8s-manager uninstall --purge --remove-backups
sudo k8s-manager uninstall --remove-kubernetes   # aussi K3s (seulement si K8s Manager l'a installé) — détruit tous les workloads
npm uninstall -g @zarouati/k8s-manager           # uniquement pour la méthode npm (uninstall supprime déjà les fichiers d'install.sh)
```

## 19. Limites connues

Testé de bout en bout sur une Ubuntu 24.04 neuve avec un serveur ACME de test (Pebble) et
un registre privé de test, y compris l'installation sans Node.js via `install.sh`,
`upgrade` et `uninstall`. **Pas encore testé** avec :

* le vrai Let's Encrypt (nécessite un domaine public — essayez d'abord `--staging`),
* DNS-01 avec un vrai compte de fournisseur DNS,
* des dépôts Docker Hub privés, GHCR et GitLab avec de vrais tokens,
* le mode cert-manager pour les applications,
* l'ajout d'un second vrai VPS au cluster K3s (le parcours est vérifié jusqu'à l'installation de l'agent K3s).

Depuis la 1.1.0, le choix du cluster est propre à chaque utilisateur (il était partagé auparavant).
L'analyse d'images nécessite l'agent hôte et un accès internet la première fois (Trivy télécharge sa
base de vulnérabilités, ~60 Mo, dans le volume Docker `k8sm-trivy-cache`).
Alertes : l'envoi d'e-mails dépend de votre serveur SMTP ; Slack/Teams/Discord n'ont pas été testés avec
les vrais services (le webhook générique signé l'a été). Prometheus / Grafana sont prévus dans une
version ultérieure ; les métriques viennent pour l'instant de metrics-server et des agents des serveurs.

Les applications Docker autonomes utilisent le `HEALTHCHECK` de l'image (ou « toujours en
cours d'exécution après 10 s ») pour décider si une nouvelle révision est saine.
