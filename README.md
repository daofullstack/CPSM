# Cloud Security Posture Management (CSPM) – Guide Pratique

> Documentation complète pour la mise en œuvre CSPM dans AWS, Azure et GCP, à usage professionnel et personnel.  
> Cette feuille de route peut servir de **boîte à outils** pour audits de sécurité, conformité et automatisation cloud.

---

## Table des matières

1. [Introduction](#introduction)
2. [Pourquoi CSPM ?](#pourquoi-cspm)
3. [Principes clés](#principes-clés)
4. [CSPM dans les clouds populaires](#cspm-dans-les-clouds-populaires)
    - [AWS](#aws)
    - [Azure](#azure)
    - [GCP](#gcp)
5. [Points communs et bonnes pratiques](#points-communs-et-bonnes-pratiques)
6. [Mise en œuvre professionnelle](#mise-en-œuvre-professionnelle)
7. [CSPM tiers recommandés](#cspm-tiers-recommandés)
8. [Ressources et références](#ressources-et-références)

---

## Introduction

Le **Cloud Security Posture Management (CSPM)** est une approche proactive pour gérer la sécurité et la conformité des environnements cloud.  
Il permet de :

- Identifier et corriger les mauvaises configurations.
- Automatiser les corrections.
- Assurer la conformité avec des standards comme ISO 27001, SOC 2, PCI-DSS, NIST.
- Centraliser la visibilité multi-comptes et multi-cloud.

> **Statistique clé** : 80 % des incidents cloud proviennent de mauvaises configurations.

---

## Pourquoi CSPM ?

- Réduire le risque de fuite de données ou de compromission.
- Maintenir une **posture sécuritaire cohérente** à travers plusieurs comptes et clouds.
- Faciliter les audits et la conformité réglementaire.
- Intégrer la sécurité **dans le cycle de vie du développement** (shift-left security).

---

## Principes clés

1. **Découverte automatique** des ressources cloud et de leur configuration.
2. **Évaluation de la conformité** selon des benchmarks et standards (CIS, ISO, NIST…).
3. **Alertes et reporting** pour les déviations.
4. **Remédiation automatisée** ou semi-automatisée.
5. **Intégration CI/CD** pour vérifier les infrastructures-as-code avant déploiement.

---

## CSPM dans les clouds populaires

### AWS

| Outil natif | Fonction principale | Exemple d’usage |
|------------|------------------|----------------|
| **AWS Config** | Inventaire des ressources + règles de conformité | Vérifier que tous les S3 sont chiffrés |
| **AWS Security Hub** | Agrégation des findings + score de posture | Visualiser les écarts de conformité CIS |
| **IAM Access Analyzer** | Détecter permissions excessives | Identifier rôles Owner trop permissifs |
| **CloudTrail / CloudWatch** | Journalisation et alertes | Détecter et alerter sur accès non autorisé |

**Exemple pratique :**

1. Définir un **baseline de sécurité** avec CIS AWS Foundations Benchmark.  
2. Créer des règles AWS Config pour :
   - EC2 non publics  
   - EBS chiffrés  
   - MFA activé  
3. Activer Security Hub pour centraliser les alertes.  
4. Automatiser la correction via Lambda ou CloudFormation Guard.

---

### Azure

| Outil natif | Fonction principale | Exemple d’usage |
|------------|------------------|----------------|
| **Microsoft Defender for Cloud** | Secure Score + recommandations | Détecter VMs exposées ou clés non chiffrées |
| **Azure Policy** | Contrôle et enforcement | Bloquer création de ressources non conformes |
| **Azure Blueprints** | Packs de conformité | Appliquer ISO 27001, NIST, PCI-DSS |
| **Azure Monitor / Sentinel** | Logging et corrélation | Détection avancée et alerting |

**Exemple pratique :**

1. Déployer un **Blueprint ISO 27001** sur un abonnement.  
2. Activer Defender for Cloud → score et recommandations.  
3. Créer des Azure Policy avec effet **“deny”** pour ressources non conformes.  
4. Intégrer avec Sentinel pour corrélation des logs et détection de menaces.

---

### GCP

| Outil natif | Fonction principale | Exemple d’usage |
|------------|------------------|----------------|
| **Security Command Center (SCC)** | CSPM + vulnérabilités | Scanner projets et détecter ressources publiques |
| **Organization Policy Service** | Imposer des contraintes | Bloquer buckets publics ou VM sans chiffrement |
| **Forseti Security (open-source)** | Audits et reporting | Historique de configuration et alertes |
| **Cloud Logging / Monitoring** | Suivi activité | Alertes sur IAM ou firewall mal configurés |

**Exemple pratique :**

1. Activer SCC Premium → scan continu.  
2. Créer **constraints Org Policy** → interdire VM non chiffrées.  
3. Alertes Cloud Monitoring sur permissions IAM trop larges.  
4. Automatiser corrections via Cloud Functions ou Terraform Validator.

---

## Points communs et bonnes pratiques

- Score de sécurité global pour chaque compte/projet.  
- Règles de conformité prédéfinies (CIS, ISO, NIST).  
- Automatisation pour réduire l’intervention humaine.  
- Intégration CSPM + CI/CD pour IaC.  
- Rapports pour audits et conformité SOC 2 / ISO 27001 / PCI-DSS.

---

## Mise en œuvre professionnelle

1. **Découverte** : connecter CSPM natif ou tiers sur tous les comptes/projets.  
2. **Baseline** : appliquer un standard CIS / ISO / NIST.  
3. **Monitoring** : alertes sur configurations non conformes (IAM, stockage, réseau).  
4. **Remédiation** : automatiser via Lambda / Functions / Logic Apps / Terraform.  
5. **CI/CD** : scanner IaC (Terraform, ARM, CloudFormation) avant déploiement.  
6. **Reporting** : générer rapports réguliers pour audits et compliance.

---

## CSPM tiers recommandés

| Solution | Points forts |
|----------|--------------|
| **Prisma Cloud** | Multi-cloud, IaC scanning, remédiation automatique |
| **Wiz** | Visibilité complète, vulnérabilités et secrets |
| **Lacework** | Détection de menaces et CSPM combiné |
| **Orca Security** | Scanning agentless, couverture totale cloud |

---

## Ressources et références

- CIS Benchmarks : [https://www.cisecurity.org/cis-benchmarks](https://www.cisecurity.org/cis-benchmarks)  
- AWS Security Hub : [https://aws.amazon.com/security-hub/](https://aws.amazon.com/security-hub/)  
- Microsoft Defender for Cloud : [https://learn.microsoft.com/en-us/azure/defender-for-cloud/](https://learn.microsoft.com/en-us/azure/defender-for-cloud/)  
- GCP Security Command Center : [https://cloud.google.com/security-command-center](https://cloud.google.com/security-command-center)  
- OWASP Cloud Security Guidelines : [https://owasp.org/www-project-cloud-security/](https://owasp.org/www-project-cloud-security/)

---

> Cette documentation est conçue comme une **feuille de route complète CSPM**, actionnable immédiatement pour les environnements professionnels AWS, Azure et GCP, et peut être étendue avec des outils tiers pour une couverture multi-cloud.
