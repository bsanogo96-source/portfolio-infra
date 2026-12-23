# Résilience Multi-Sites (EVE-NG) — Refonte SI ATP (`atp-multisite-resilience-lab`)

| Attribut | Détail |
| :--- | :--- |
| **Contexte** | PEP Mission 2 — IMIE Paris (Mastère 2 ERIS, RNCP39781) |
| **Périmètre** | 4 implantations fixes (~700 collaborateurs), 64 tournois mondiaux, Datacenter Cloud & site PRA |
| **Stack déployée** | EVE-NG, pfSense HA (CARP / pfsync), OpenVPN multi-remote, IPsec IKEv2, Samba AD (`atp.local`), Bastion VDI XRDP/XFCE, Nextcloud Docker + MariaDB, Zabbix, Wazuh SIEM |
| **Livrables associés** | Rapport technique (36 p.), scripts PCA/PRA (`demo-pca.sh`, `demo-pra.sh`), soutenance HTML |

## 1. Contexte & enjeux métier

La refonte du système d'information de l'Association of Tennis Professionals (ATP) visait à unifier des environnements régionaux hétérogènes (Londres ~300 salariés, Sydney ~200, Monaco ~150, Ponte-Vedra Beach ~50) et à sécuriser l'activité nomade des arbitres et équipes DSI. Les principaux verrous initiaux étaient l'absence d'annuaire unique, l'exposition potentielle du cœur de réseau aux postes prêtés en tournoi, le manque de réplication collaborative et l'existence de points de défaillance uniques (SPOF).

## 2. Architecture & segmentation réseau

[![Architecture réseau logique et physique multi-sites EVE-NG — ATP](../assets/img/architecture-atp.png)](../assets/img/architecture-atp.png){ target="_blank" }

## 3. Arbitrages techniques (pourquoi ces choix)

| Domaine | Choix retenu | Alternative écartée | Justification principale |
| :--- | :--- | :--- | :--- |
| **Pare-feu HA & VPN** | pfSense (CARP + OpenVPN multi-remote) | Linux `nftables` + Keepalived + WireGuard | Synchronisation d'états native (`pfsync`), gestion unifiée inter-VLAN et reconnexion client nomade |
| **Accès nomade** | Bastion Linux XRDP / XFCE (`VLAN_30`) | Windows Server RDS / Guacamole | Empreinte mémoire/CPU légère sous EVE-NG, pas de CAL, intégration `atp.local` via `realmd`/`sssd` |
| **PCA Nextcloud** | Réplication asynchrone 15 min (`rsync` + `mysqldump`) | Réplication synchrone (Galera / DRBD) | Prévention des dérives liées à la latence WAN et maîtrise du risque de Split-Brain |
| **Observabilité** | Zabbix + Wazuh SIEM | Supervision seule | Séparation nette entre métrologie/disponibilité (Zabbix) et corrélation Syslog/SOC (Wazuh) |

## 4. Résultats de recette (`REC-01` à `REC-04`) & KPI

| ID | Scénario testé | Preuves & comportements observés | KPI mesuré | Cible / Contrat | Statut |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **REC-01** | Accès nomade nominatif (VPN + VDI + Cloud) | Authentification LDAP `atp.local`, rebond unique `TCP/3389` vers XRDP, accès `cloud.atp.local`, blocage direct `VLAN_10` | **0 %** exposition directe | **0 %** | VALIDÉ |
| **REC-02** | Haute disponibilité locale (Cluster CARP) | Maintenance CARP sur `PFSENSE-LDN-PRI`, promotion immédiate de `PFSENSE-LDN-SEC` en `MASTER`, session XRDP maintenue | RTO **< 15 s**, RPO **0** (`pfsync`) | RTO **< 15 s** | VALIDÉ |
| **REC-03** | Continuité applicative (Cloud ↔ Londres) | Coupure `ens3`, `demo-pca.sh panne` (gel cron, dump SQL, 197 fichiers), bascule DNS `samba-tool`, puis failback | RTO **~1 min 30 s**, RPO **≤ 15 min** | RTO **< 15 min** (PRA 48 h), RPO **≤ 15 min** (PRA 36 h) | VALIDÉ |
| **REC-04** | Détection d'intrusion & SIEM | Simulation de 3 échecs d'auth suivis d'une connexion légitime, corrélation horodatée et IP source dans Wazuh | Détection **< 5 s** | **< 5 s** | VALIDÉ |

### Prévention du Split-Brain & chiffrage indicatif
- **Anti-Split-Brain :** verrouillage exclusif `flock`, validation Go/No-Go avant bascule et gel automatique de la tâche `cron` `pca-sync.sh` lors de `demo-pca.sh panne`.
- **Budget ROM (700 salariés, horizon d'étude) :** environ **45 000 €** de CAPEX et **68 000 € / an** d'OPEX (estimation d'ordre de grandeur).

## 5. Limites critiques & feuille de route (`P1`–`P7`)

Points de vigilance assumés dans le bilan critique : déclenchement manuel du PRA, absence de MFA natif sur le portail nomade, chiffrement au repos (LUKS) partiel, commutation cœur non redondée en couche 2 et absence d'IaC/ITSM automatisé.

| Priorité | Chantier | Objectif technique & sécuritaire | Horizon |
| :--- | :--- | :--- | :--- |
| **P1** | MFA nomade | FreeRADIUS + PrivacyIDEA (TOTP) sur OpenVPN et bastion XRDP | 0–3 mois |
| **P2** | HA commutateurs & L2 | Redondance stack/MLAG, Port-Security, DHCP Snooping, DAI, MGMT `VLAN_99` | 0–3 mois |
| **P3** | Hardening Linux & Docker | Référentiels ANSSI / CIS, privilèges minimaux, suivi Wazuh SCA / Lynis | 0–3 mois |
| **P4** | Sauvegardes industrialisées | Dépôt immuable WORM (ex. Proxmox Backup Server) + archivage configs (Oxidized) | 0–3 mois |
| **P5** | Chiffrement au repos & tests | LUKS AES-256 sur volumes sensibles, contrôle d'intégrité et exercices PRA semestriels | 0–3 mois |
| **P6** | ITSM & IaC | Webhooks Zabbix/Wazuh vers GLPI + playbooks Ansible versionnés | 3–6 mois |
| **P7** | Trajectoire hybride Cloud | Migration progressive Microsoft Azure, Teams UCaaS et fédération Entra ID / SSO | 6–24 mois |

## 6. Preuves & liens externes
- **Dépôt code & scripts :** `demo-pca.sh`, `demo-pra.sh` et procédure de crise.
- **Support de soutenance :** présentation HTML interactive (10 diapositives).
