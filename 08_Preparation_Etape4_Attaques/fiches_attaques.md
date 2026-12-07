# Plan de tests de sécurité — Étape 4

Référence complète : `Analyse_Attaques_Campus_EPI.pdf` (annexe sécurité offensive).

## Matrice de sélection

| Attaque | Actif ciblé | Protection présente | Priorité |
|---|---|---|---|
| AT-01 — Reconnaissance et scan de ports depuis le VLAN invités | RADIUS/Intranet (VLAN 50/150), VLAN gestion | ACL DS-GUEST-IN / BS-GUEST-IN, segmentation VLAN | Moyenne |
| AT-02 — Tentatives répétées d'authentification 802.1X | RADIUS-DS / SSID EPI-DS-STAFF | WPA2-Enterprise + RADIUS (journal AAA), syslog | Haute |
| AT-03 — Accès non autorisé / droits excessifs | Réseaux staff, gestion, serveurs autre école | ACL *-IN, ACL INTER-ECOLES, VLAN 99/199 | Haute |
| AT-04 — Attaque Wi-Fi (désauthentification / Evil Twin) | SSID Staff/Étudiants | WPA2-Enterprise ; PMF et WPA3 absents (limite connue) | Moyenne |
| Attaque 5 (DoS/injection) | — | Non applicable dans Packet Tracer | Faible — non retenue |

## AT-01 — Reconnaissance et scan de ports (VLAN invités)
- **Objectif** : vérifier qu'un invité ne découvre/n'atteint aucun service interne.
- **Cible** : RADIUS-DS (192.168.50.10), Intranet-DS (192.168.50.20), gestion 192.168.99.0/24.
- **Méthode** : pings et tests de ports depuis un poste invité vers les VLAN internes,
  comparés à l'accès Internet (198.51.100.10).
- **Protection attendue** : ACL DS-GUEST-IN (Internet seul autorisé).
- **Preuve de blocage** : pings/connexions sans réponse, compteurs `show access-lists`
  incrémentés. Détection via syslog si `log` est ajouté aux lignes `deny`.

## AT-02 — Tentatives répétées d'authentification 802.1X
- **Objectif** : vérifier le refus des mots de passe erronés et la traçabilité.
- **Cible** : RADIUS-DS via SSID EPI-DS-STAFF.
- **Méthode** : plusieurs connexions avec mot de passe incorrect sur un compte de test
  (ex. prof1), puis consultation des journaux AAA et syslog.
- **Protection attendue** : refus RADIUS + journalisation de l'échec.
- **Preuve** : échecs visibles dans Services → AAA (RADIUS-DS) + entrée horodatée Syslog-DS.

## AT-03 — Accès non autorisé / droits excessifs
- **Objectif** : vérifier la séparation des profils (étudiant→staff, staff→gestion,
  cloisonnement inter-écoles).
- **Cible** : réseaux staff, VLAN gestion 99/199, serveurs de l'autre école.
- **Méthode** : pings ciblés (étudiant DS→étudiant BS ; staff DS→étudiant/RADIUS BS ;
  staff→192.168.99.1 ; staff DS→staff BS autorisé).
- **Protection attendue** : ACL *-STAFF-IN, *-ETU-IN, INTER-ECOLES.
- **Preuve** : échec des pings interdits (T4, T9, T2 second ping), compteurs d'ACL
  incrémentés sur FW-DS, FW-BS, Router-CORE.

## AT-04 — Attaque Wi-Fi (désauthentification / Evil Twin) — labo Kali réel
- **Objectif** : évaluer la résistance des SSID aux attaques de couche Wi-Fi, non
  reproductibles dans Packet Tracer.
- **Cible** : SSID EPI Staff/Étudiants (variante avancée), EPI-DS-GUEST (cas simple).
- **Environnement** : laboratoire Kali isolé, autorisation de l'encadrant obligatoire.
- **Protection attendue** : WPA2-Enterprise ; **PMF et WPA3 absents** (limite assumée —
  la désauthentification devrait réussir sans PMF).
- **Résultat à documenter honnêtement**, y compris une protection insuffisante, avec
  recommandation d'amélioration (PMF 802.11w, migration WPA3, WIDS/WIPS, validation
  obligatoire du certificat RADIUS côté client).

### Détail technique des 3 familles d'attaque (voir Analyse_Attaques_Campus_EPI.pdf)
1. **Capture de handshake WPA2-PSK + cassage hors-ligne** (T1110.002 / T1557) —
   cible AP-Guest-*/AP-IoT-* ; `airodump-ng` → `aircrack-ng` / `hashcat -m 22000`.
2. **Désauthentification 802.11** (T1498) — `aireplay-ng -0` ciblé ou en masse ;
   contre-mesure n°1 : PMF (802.11w).
3. **Evil Twin / Rogue AP + faux RADIUS** (T1557.004 / T1111) — `hostapd` /
   `hostapd-wpe` ; contre-mesure n°1 : validation du certificat RADIUS côté client.

## Distinguer blocage et détection
| Observation | Interprétation |
|---|---|
| Action échoue, aucune alerte | Bloqué, détection non démontrée |
| Action réussit, alerte générée | Détecté mais non bloqué |
| Action échoue, alerte générée | Bloqué et détecté |
| Action réussit, aucune alerte | Protection insuffisante / détection absente |
| Résultat ambigu, pas de journal | Conclusion impossible — améliorer la journalisation |

## Préparation de la collecte de preuves
- Synchroniser l'heure des machines avant les tests.
- Identifier à l'avance les journaux à consulter (Syslog-DS/BS, AAA RADIUS, show logging).
- Noter heure de début/fin de chaque test, masquer toute donnée sensible avant insertion
  dans le rapport, associer chaque preuve à un ID de scénario (AT-01…AT-04).

| ID preuve | Scénario | Type | Fichier |
|---|---|---|---|
| P-01 | AT-01 | Capture + Log | `06_Logs_et_Preuve_Validation/AT-01_scan_invite_ACL.png`, `AT-01_show_access-lists.txt` |
| P-02 | AT-02 | Capture + Log | `AT-02_echec_802.1X.png`, `AT-02_syslog_aaa.txt` |
| P-03 | AT-03 | Capture + Log | `AT-03_pings_inter_ecoles.png`, `AT-03_show_access-lists.txt` |
| P-04 | AT-04 | Capture + Rapport | `AT-04_labo_kali_rapport.pdf` |
