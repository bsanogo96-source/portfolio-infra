# Automatisation, SRE & Résilience — Scénova (BC01)

Dossier d'exploitation consolidé (TP1 à TP6) pour la plateforme de billetterie **Scénova** (1 200 organisateurs, 6 millions de billets/an, SLA contractuel **99,9 % / mois** soit 43,2 min de tolérance, pics de charge ×40 lors des ouvertures de ventes).

- **Dépôt de référence (TP2) :** [github.com/bsanogo96-source/scenova-tp2-ansible](https://github.com/bsanogo96-source/scenova-tp2-ansible)
- **Périmètre couvert :** Plan de MEP v5.0, configuration Ansible idempotente, supervision 4 signaux d'or, gestion de crise/SLA, tests de charge k6 (méthode USE) et PCA/PRA PostgreSQL.

---

## Synthèse des 6 volets (TP1 → TP6)

| Volet | Objet | Décisions & résultats clés |
| :--- | :--- | :--- |
| **TP1 — MEP v5.0** | Livraison sans coupure | Canari progressif (5 % → 25 % → 100 %), feature flags (< 10 s), migration PostgreSQL *Expand/Contract*, matrice Go/No-Go (seuil 1 % erreurs / 5 min). |
| **TP2 — Ansible** | Standardisation & idempotence | Pilotage depuis WSL2 Ubuntu vers `scenova-prod-app-01/02` (SSH ED25519, durcissement `sshd`, UFW 22/443, `chrony`, Nginx) ; preuve d'idempotence (`changed=0`) et détection de dérive (`--check --diff`). |
| **TP3 — Observabilité** | 4 signaux d'or & alertes | Pile Docker Compose épinglée (`prometheus:v2.53.0`, `node-exporter:v1.8.1`, `grafana:11.1.0`, `demo-app:v0.5.0`) ; alertes `TargetDown` (`for: 30s`), `HighCpuUsage`, `HighMemoryUsage`. |
| **TP4 — Crise & SLA** | Post-mortem sans blâme | Incident 38 min (88 % du budget mensuel, 99,912 % résultant) ; désactivation du feature flag en cause, refus d'un changement risqué à chaud, plan d'actions A1–A5. |
| **TP5 — Charge & USE** | Dimensionnement k6 | 1 788 278 requêtes (~17 882,6 req/s, pic ~22 000 req/s), 0 % erreur, `p95 = 13,08 ms` ; goulot CPU identifié (193,19 % sur `demo-app`), cible **18 pods** pré-provisionnés à 9h30. |
| **TP6 — PCA / PRA** | Continuité & sauvegarde | Règle `3-2-1 + 1 immuable + 0 erreur` ; test `pg_restore` chronométré à **0,417 s** (RTO OK vs 1 h) mais écart RPO de **25 min** vs 5 min → passage à WAL/PITR. |

---

## Points forts à valoriser en entretien

- **Sécurité opérationnelle dans l'automatisation :** déploiement de la clé ED25519 avant de désactiver `PermitRootLogin` et l'authentification par mot de passe afin d'éviter tout verrouillage.
- **Culture SRE & gouvernance :** refus de modifier l'architecture à chaud en pleine crise, suivi DORA (cible < 5 % de taux d'échec vs 33 % avant) et décision d'un gel de MEP 48 h avant les grandes ventes.
- **Lecture critique des mesures :** distinction entre un RTO technique de restauration de table (0,417 s) et la réalité d'un sinistre complet (redéploiement, contrôles d'intégrité, perte RPO sur un dump unique).

---

## Captures & preuves à ajouter (optionnel)


- `tp2-architecture.png` (écosystème WSL2 + Docker)
- `tp3-grafana-4-signaux.png` (dashboard 4 signaux d'or)
- `tp5-k6-resultats.png` (résultats k6 et `docker stats`)
- `tp6-pra-restore.png` (test de restauration PostgreSQL)
