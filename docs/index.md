# Boubacar Danzié Sanogo

**Ingénieur Réseaux, Infrastructures & Cybersécurité**  
Mastère 2 Expert Réseaux, Infrastructures et Sécurité (RNCP39781 — IMIE Paris) · Certifié **ISC2 CC** · En préparation **AZ-104**

Bienvenue sur mon portfolio technique. Ce site regroupe mes **architectures de laboratoire**, mes **tests de résilience (PCA/PRA)**, mes **audits de conformité/sécurité** et mes **write-ups offensifs**, documentés de façon synthétique et auditable.

---

## Recherche actuelle

> **Stage de fin d'études — 6 mois (à partir de février / mars 2027)**  
> **Domaines visés :** Administration Systèmes & Réseaux, Sécurité des Infrastructures, Cloud Security ou SOC (Paris / Île-de-France, mobile).

---

## Domaines d'expertise

| Domaine | Technologies & Pratiques |
| :--- | :--- |
| **Réseaux & Haute Disponibilité** | pfSense (CARP / pfsync), IPsec IKEv2, OpenVPN (L2/L3), Cisco, VLAN 802.1Q, EVE-NG |
| **Systèmes, Identités & PCA/PRA** | Linux (Debian / Ubuntu), Samba AD / DNS, Bastion VDI (XRDP / SSSD), Docker, scripts Bash (`flock`, `mysqldump`) |
| **Observabilité & Cybersécurité** | Wazuh SIEM, Zabbix, Prometheus, Grafana, CISO Assistant (NIS 2 / ISO 27001), Lynis, OpenSCAP, Trivy |
| **Automatisation & ITSM** | Ansible, GLPI (ITIL v4), Git / GitHub Pages |

---

## Projets phares

- **[Résilience Multi-Sites (EVE-NG) — Refonte SI ATP](projets/atp-multisite-resilience.md)**  
  Architecture 5 sites avec cluster pfSense HA/CARP, réplication multi-maître Samba AD (`atp.local`), PCA/PRA Nextcloud Docker (`RTO ~1 min 30 s`, `RPO ≤ 15 min`), Zabbix et Wazuh SIEM (`< 5 s`).
- **[Automatisation & SRE — Scénova](projets/scenova-devops-sre.md)**  
  Durcissement de serveurs automatisé via Ansible, supervision Prometheus / Grafana / `node_exporter` et analyses post-mortem.
- **[Audit Sécurité & GRC — MedOra](projets/medora-grc-audit.md)**  
  Évaluation NIS 2 / ISO 27001 sous CISO Assistant, audits Linux (Lynis / OpenSCAP) et scan de conteneurs Trivy (priorisation CVSS, EPSS, CISA KEV).
- **[ITSM & ITIL v4 — NovaLog](projets/novalog-glpi-itil.md)**  
  Déploiement de GLPI via Docker Compose, gestion des incidents/problèmes/changements, matrices SLA et CMDB.

---

## Contact & liens

- **LinkedIn :** [linkedin.com/in/Boubacar-Sanogo](https://www.linkedin.com/in/Boubacar-Sanogo)
- **GitHub :** [github.com/bsanogo96-source](https://github.com/bsanogo96-source)
- **Email :** [bsanogo96@gmail.com](mailto:bsanogo96@gmail.com)
