# NovaLog — Exploitation et ITSM (GLPI)

Sur le cas NovaLog (WMS logistique, couverture 05h–23h du lundi au samedi), j'ai posé le diagnostic de maturité ITIL v4, défini les SLA/OLA (cible 99,5 %, RTO 2 h, RPO 15 min) et déployé GLPI en Docker Compose.

* **Structuration :** entité multi-sites, groupes de support (N1, Système, Réseau, Applications), catalogue de services et 10 niveaux de service (P1–P5).
* **Automatisation & parc :** règle d'affectation automatique WMS, inventaire des actifs/CI et liaison complète du cycle incident → problème → changement avec article de base de connaissances.
