# Scénova — Automatisation, observabilité et résilience

Sur le cas Scénova (plateforme de billetterie soumise à de forts pics de charge, SLA 99,9 %), j'ai travaillé sur la fiabilité en production : automatisation des serveurs, supervision et continuité d'activité.

* **Automatisation (Ansible) :** standardisation de deux nœuds Linux (`scenova-prod-app-01/02`) depuis WSL2 — durcissement SSH par clé ED25519, pare-feu UFW, `chrony` et Nginx. Idempotence validée (`changed=0`) et détection de dérive via `--check --diff`.
* **Déploiement sans coupure (v5.0) :** canari progressif, *feature flags*, migration PostgreSQL *Expand/Contract* et critères Go/No-Go.
* **Observabilité & charge :** pile Docker Compose (Prometheus, Node Exporter, Grafana) avec alertes (`TargetDown`, CPU, mémoire) et test **k6** (1,78 M requêtes, p95 à 13,08 ms, goulot CPU identifié).
* **PCA / PRA PostgreSQL :** restauration chronométrée à **0,417 s** (RTO), avec un écart RPO montrant l'intérêt de passer à WAL/PITR.

Dépôt : [scenova-tp2-ansible](https://github.com/bsanogo96-source/scenova-tp2-ansible)

![Architecture Ansible WSL2 et Docker](../assets/img/scenova/tp2-architecture.png)

![Tableau de bord Grafana 4 signaux d'or](../assets/img/scenova/tp3-grafana-4-signaux.png)

![Résultats du test de charge k6](../assets/img/scenova/tp5-k6-resultats.png)

![Test de restauration PostgreSQL](../assets/img/scenova/tp6-pra-restore.png)
