# Labs Web — PortSwigger Web Security Academy

Synthèse de mes labs orientés **impact infrastructure** (surface d'exposition applicative vers système et réseau).

## Format de chaque fiche

1. **Contexte & vulnérabilité** (catégorie, point d'entrée)
2. **Preuve de concept (synthétique)** (ce qui a été vérifié)
3. **Impact SI** (pivot, fuite de données, exécution de code)
4. **Remédiation & détection** (correctif code/config, WAF, logs)

## Thématiques en cours de documentation

* **Server-Side Request Forgery (SSRF)** — *Statut : en cours* — Risque d'accès aux services internes / métadonnées ; remédiation par liste d'autorisation stricte et segmentation réseau.
* **OS Command Injection** — *Statut : en cours* — Risque d'exécution système ; remédiation par suppression des appels shell et validation stricte.
* **File Upload & Path Traversal** — *Statut : en cours* — Risque d'écriture arbitraire ; remédiation par stockage hors webroot, renommage et contrôle de chemin canonique.
* **Authentication & Access Control** — *Statut : en cours* — Risque d'élévation de privilèges ; remédiation par contrôles côté serveur (RBAC/ABAC) et journalisation des échecs.
