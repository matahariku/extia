# ☸️ Plateforme Kubernetes de Production sur Azure

[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.31-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Terraform](https://img.shields.io/badge/Terraform-≥1.5-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Ansible](https://img.shields.io/badge/Ansible-≥2.15-EE0000?style=for-the-badge&logo=ansible&logoColor=white)](https://www.ansible.com/)
[![Helm](https://img.shields.io/badge/Helm-v3.15-0F1689?style=for-the-badge&logo=helm&logoColor=white)](https://helm.sh/)
[![ArgoCD](https://img.shields.io/badge/ArgoCD-GitOps-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)](https://argoproj.github.io/cd/)
[![Cilium](https://img.shields.io/badge/Cilium-eBPF_CNI-F8C517?style=for-the-badge&logo=cilium&logoColor=black)](https://cilium.io/)
[![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?style=for-the-badge&logo=grafana&logoColor=white)](https://grafana.com/)
[![Azure](https://img.shields.io/badge/Microsoft_Azure-Cloud-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![License](https://img.shields.io/badge/Licence-MIT-green?style=for-the-badge)](LICENSE)

---

**Infrastructure as Code complète pour déployer, configurer et exploiter
un cluster Kubernetes de production sur Microsoft Azure,
avec pile SRE intégrée et workflow GitOps.**

[Démarrage Rapide](#-démarrage-rapide) •
[Architecture](#-architecture) •
[Prérequis](#-prérequis) •
[Installation](#-installation-étape-par-étape) •
[SRE Stack](#-pile-sre) •
[Sécurité](#-sécurité) •
[Contribution](#-contribution)

</div>

---

## 📋 Table des Matières

- [Présentation du Projet](#-présentation-du-projet)
- [Architecture](#-architecture)
  - [Vue d'Ensemble](#vue-densemble)
  - [Architecture Réseau](#architecture-réseau)
  - [Architecture du Cluster](#architecture-du-cluster)
  - [Espaces de Noms](#espaces-de-noms-namespaces)
- [Prérequis](#-prérequis)
- [Démarrage Rapide](#-démarrage-rapide)
- [Installation Étape par Étape](#-installation-étape-par-étape)
  - [Étape 1 : Infrastructure (Terraform)](#étape-1--infrastructure-terraform)
  - [Étape 2 : Cluster K8s (Ansible)](#étape-2--cluster-kubernetes-ansible)
  - [Étape 3 : Pile SRE](#étape-3--pile-sre)
  - [Étape 4 : Applications (Helm)](#étape-4--déploiement-des-applications-helm)
- [Pile SRE](#-pile-sre)
- [Flux GitOps](#-flux-gitops-argocd)
- [Sécurité](#-sécurité)
- [Exploitation](#-exploitation--commandes-utiles)
- [Dépannage](#-dépannage)
- [Feuille de Route](#-feuille-de-route)
- [Contribution](#-contribution)
- [Auteur](#-auteur)

---

## 🎯 Présentation du Projet

### Contexte

Ce projet fournit une solution **clé en main** pour déployer un cluster
Kubernetes de production sur Microsoft Azure. Il couvre l'ensemble du
cycle de vie : du provisionnement de l'infrastructure jusqu'à
l'observabilité en passant par le déploiement continu.

### Principes de Conception

| Principe | Description |
|----------|-------------|
| 🏗️ **Infrastructure as Code** | Toute l'infrastructure est décrite en code (Terraform + Ansible) |
| 🔄 **GitOps** | Git comme source unique de vérité (ArgoCD) |
| 🔭 **Observabilité dès le Jour 1** | Métriques, logs et traces intégrés |
| 🔒 **Sécurité par Défaut** | RBAC, Network Policy, Pod Security Standards |
| 🏠 **Infrastructure Immuable** | Remplacer plutôt que modifier |
| ♻️ **Reproductibilité** | Un `make all` reconstruit tout de zéro |

### Décisions d'Architecture (ADR)

| Choix | Alternative | Justification |
|-------|-------------|---------------|
| **kubeadm** | AKS (managé) | Contrôle total, portabilité multi-cloud, apprentissage |
| **containerd** | Docker | Runtime par défaut K8s, Docker shim déprécié |
| **Cilium** | Calico / Flannel | eBPF (moderne), observabilité réseau (Hubble) intégrée |
| **ArgoCD** | FluxCD | Interface web, multi-cluster, communauté active |
| **Prometheus** | Datadog | Open-source, CNCF Graduated, standard de l'industrie |
| **Loki** | ELK Stack | Léger, même requêtage que Prometheus (LogQL) |

---

## 🏛️ Architecture

### Vue d'Ensemble
