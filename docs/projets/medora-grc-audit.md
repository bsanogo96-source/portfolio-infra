# MedOra — Audit sécurité et conformité

Sur le cas MedOra (4 cliniques, 620 lits), j'ai cadré une mission d'audit sur 4 semaines et évalué la conformité NIS 2 (article 21) et ISO 27001 avec CISO Assistant, en croisant les preuves documentaires avec des contrôles techniques.

* **Gouvernance & écarts :** paramétrage du périmètre sous CISO Assistant (76,92 % partiel, 23,08 % non conforme), avec mise en avant de l'absence de MFA sur les accès privilégiés et de tests de restauration isolés.
* **Durcissement Linux :** audit initial Lynis (62/100) puis remédiation SSH (clé, `PermitRootLogin no`, `MaxAuthTries 3`, bannière `/etc/issue`) portée à **68/100**, complété par un contrôle OpenSCAP / CIS (63,42 %).
* **Exposition & vulnérabilités :** scan Nmap limitant l'exposition à `22/tcp` et `8443/tcp`, analyse Trivy sur les images Docker puis priorisation par CVSS, EPSS et CISA KEV (urgence P1 sur `CVE-2026-111497` / Caddy, cloisonnement des failles internes sans correctif).


![Tableau de bord CISO Assistant (NIS 2 / périmètre MedOra)](../assets/img//medora/ciso-nis2-dashboard.png)
![Résultat Lynis (62 → 68) et directives SSH durcies](../assets/img//medora/lynis-ssh-hardening.png)
![Synthèse Trivy / priorisation CVSS, EPSS et KEV](../assets/img//medora/trivy-priorisation.png)