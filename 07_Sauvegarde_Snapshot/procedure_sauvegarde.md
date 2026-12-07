# Sauvegarde / Snapshot — Campus EPI

| Information | Valeur |
|---|---|
| Type de sauvegarde | Export de configuration + sauvegarde du projet `.pkt` |
| Éléments sauvegardés | `Campus_EPI_WiFi_v3.pkt` + `configs.zip` (ISP, Router-CORE, FW-DS, FW-BS, SW-CORE-DS, SW-CORE-BS, serveurs-DS.md, serveurs-BS.md, bornes-wifi.md, README.md) — secrets remplacés par des placeholders |
| Plateforme / outil | Cisco Packet Tracer (File → Save ; `copy running-config` / `show running-config` pour l'export) |
| Nom de la sauvegarde | `Campus_EPI_WiFi_v3.pkt` et `configs.zip` |
| Date et heure | 09/11/2026 16h |
| Test de restauration | Réussi |

## Procédure
1. Identifier les machines, services et fichiers à sauvegarder.
2. Vérifier l'état stable du système (aucune écriture en cours).
3. Choisir l'emplacement de stockage (ex. dépôt git + stockage externe du `.pkt`).
4. Effectuer la sauvegarde / créer l'archive avec un nom explicite et versionné.
5. Vérifier la présence et la taille du fichier résultant.
6. Vérifier l'intégrité (ouverture du `.pkt`, relecture des `.cfg`) ; faire un test
   de restauration sur une copie.
7. Protéger l'accès à la sauvegarde (pas de secret en clair, accès restreint au dépôt).

## Preuves à fournir
- Capture d'écran du snapshot/sauvegarde créé.
- Nom exact, date, heure, taille.
- Emplacement de stockage (sans exposer d'identifiants).
- Résultat du contrôle d'intégrité et du test de restauration.
