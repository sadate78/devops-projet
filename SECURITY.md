# Politique de sécurité

## Versions maintenues

Seule la dernière release publiée sur ce dépôt reçoit des correctifs de sécurité.

## Signaler une faille

Ne décrivez jamais une faille dans une issue publique.
Utilisez l'onglet **Security** → **Report a vulnerability** de ce dépôt.
Nous répondons sous 72 heures.

## Contrôles automatiques

| Contrôle | Outil | Quand | Bloquant |
| --- | --- | --- | --- |
| Secrets | Gitleaks et GitHub Push Protection | Push et pull request | Oui |
| Dépendances | npm audit, Dependency Review et Dependabot | CI, pull request et surveillance continue | Oui pour les vulnérabilités High et Critical détectées par les contrôles CI |
| Analyse du code | CodeQL - security-extended | Pull request et push sur main | Oui à partir du niveau High |
| Durcissement | Helmet, Express Rate Limit, limite JSON et tests de sécurité | CI et déploiements | Oui en cas d'échec des tests |
| Provenance | SBOM CycloneDX et GitHub Artifact Attestations | Build sur main | Oui, génération et vérification avant les déploiements staging et production |
| Scan complémentaire | Trivy (vulnérabilités et secrets) | Pull request et push sur main | Non |

## Protection du dépôt

La branche main est protégée par un ruleset actif.

Les contrôles CI Node.js 22 et 24, Gitleaks et Dependency Review
sont obligatoires avant la fusion d'une pull request.

Les résultats CodeQL sont également exigés.

Les workflows GitHub Actions utilisent des permissions minimales.
L'action Gitleaks est épinglée sur une empreinte de commit.

## Sécurité de l'application

- En-têtes HTTP de sécurité avec Helmet.
- Limitation à 100 requêtes par minute et par adresse IP.
- Exemption de la route /health pour la supervision.
- Limitation des corps JSON à 10 Ko.
- Vérification des en-têtes de sécurité lors des déploiements.
- Génération d'une nomenclature logicielle SBOM.
- Attestation cryptographique de provenance des paquets.
