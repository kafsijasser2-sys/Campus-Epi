# Campus EPI — Infrastructure Wi-Fi Segmentée

**Projet d'intégration en cybersécurité — EPI Digital School & EPI Business School**

Simulation Cisco Packet Tracer d'un campus à deux écoles (DS et BS) reliées par un backbone,
avec authentification Wi-Fi différenciée par profil (Staff/Étudiants en WPA2-Enterprise/RADIUS,
Invités/IoT en WPA2-PSK), segmentation VLAN, filtrage ACL et supervision syslog.

## Équipe
Baha Sandid, Jasser Gafsi, Yosra Toumi

## Fichier principal
- `Campus_EPI_WiFi_v3.pkt` — projet Packet Tracer (à placer à la racine ; non inclus ici,
  ajoutez le vôtre et committez-le tel quel, c'est un binaire donc sans diff lisible).

## Organisation du dépôt

```
01_Architecture/              Schéma(s) de l'architecture finale
02_Inventaire_et_Adressage/   Inventaire des composants + plan d'adressage VLAN/IP
03_Configurations/            Fichiers de config réellement utilisés (.cfg), secrets masqués
04_Procedures_Installation/   Guide d'installation Packet Tracer pas à pas
05_Exploitation_et_Maintenance/  Démarrage, vérification, administration
06_Logs_et_Preuve_Validation/ Captures et résultats des tests T1–T10
07_Sauvegarde_Snapshot/       Procédure et preuves de sauvegarde
08_Preparation_Etape4_Attaques/  Scénarios d'attaque AT-01 à AT-04 (étape 4)
```

## État du déploiement (résumé)
- 2 sites autonomes (DS, BS), chacun : 1 pare-feu, 1 switch, 4 bornes Wi-Fi, 3 serveurs
  (RADIUS, Intranet, Syslog), 1 imprimante IoT, 6 laptops + 3 smartphones Wi-Fi.
- 6 VLAN par site, filtrage ACL par profil + ACL INTER-ECOLES (seul staff↔staff autorisé
  entre les deux écoles).
- 6 anomalies corrigées depuis l'étape 2 (E1 à E6 — voir `Etape_3_Documentation_technique`).
- Tests T1 à T10 définis ; T8 (redondance RADIUS) non réalisé (optionnel).

## ⚠️ Secrets
Aucun mot de passe, clé PSK ou secret RADIUS réel ne doit être commité. Tous les fichiers
dans `03_Configurations/` utilisent des **placeholders** (`<GUEST_PSK_DS>`,
`<RADIUS_SECRET_DS>`, `<ENABLE_SECRET>`, etc.). Avant tout commit, vérifiez avec :

```bash
grep -riE "secret|password|psk|passphrase" --exclude-dir=.git . | grep -v "<.*>"
```

## Documents de référence
- `Guide_Installation_PacketTracer_Campus_EPI.pdf` — procédure de déploiement complète
- `Analyse_Attaques_Campus_EPI.pdf` — analyse des 3 scénarios d'attaque Wi-Fi (étape 4)
- `Etape_3_Documentation_technique_Campus_EPI.docx` — livrable étape 3 (inventaire, tests, anomalies)
