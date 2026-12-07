# Inventaire des composants — Campus EPI

| ID | Composant | Rôle | OS / logiciel | Adresse / réseau | État |
|----|-----------|------|----------------|-------------------|------|
| C1 | ISP + serveur INTERNET | FAI simulé + serveur de test | Packet Tracer (IOS simulé) | ISP .1 / 203.0.113.1 ; serveur 198.51.100.10/24 (GW .1) ; lien 203.0.113.0/30 | ☐ OK ☐ À corriger |
| C2 | Router-CORE | Interconnexion ISP/FW-DS/FW-BS, ACL INTER-ECOLES | IOS Packet Tracer | 10.0.0.1 (FW-DS), 10.0.0.5 (FW-BS), 203.0.113.2 (ISP) ; routes 192.168.0.0/18, 192.168.64.0/18, 192.168.128.0/17 | ☐ OK ☐ À corriger |
| C3 | FW-DS / FW-BS | Pare-feu de site : sous-interfaces 802.1Q, DHCP, ACL, syslog | IOS Packet Tracer | FW-DS 10.0.0.2/30 ; FW-BS 10.0.0.6/30 ; g0/1.x par VLAN | ☐ OK ☐ À corriger |
| C4 | SW-CORE-DS / SW-CORE-BS | VLAN, trunk 802.1Q, ports access | IOS Packet Tracer | VLAN 10-99 (DS) / 110-199 (BS) ; trunk g0/1 | ☐ OK ☐ À corriger |
| C5 | 8 bornes Wi-Fi (4/site) | SSID Staff, Étudiants, Invités, IoT | Borne Packet Tracer | f0/1-4 de chaque switch | ☐ OK ☐ À corriger |
| C6 | RADIUS-DS / RADIUS-BS | AAA 802.1X (staff/étudiants) | Server-PT, service AAA | 192.168.50.10 (DS) / 192.168.150.10 (BS) ; f0/5 | ☐ OK ☐ À corriger |
| C7 | Intranet-DS / Intranet-BS | Serveur web interne | Server-PT | 192.168.50.20 / 192.168.150.20 ; f0/6 | ☐ OK ☐ À corriger |
| C8 | Syslog-DS / Syslog-BS | Collecte des journaux pare-feu | Server-PT, service Syslog | 192.168.99.30 (VLAN 99) / 192.168.199.30 (VLAN 199) ; f0/7 | ☐ OK ☐ À corriger |
| C9 | Imprimante IoT (par site) | Équipement IoT | Printer-PT | VLAN 40 (DS) / 140 (BS) ; f0/8 | ☐ OK ☐ À corriger |
| C10 | Laptop-PT / Smartphone-PT | Postes clients Wi-Fi | Packet Tracer, Wi-Fi natif | DHCP dans le VLAN du SSID | ☐ OK ☐ À corriger |

---

# Plan d'adressage de référence

## EPI Digital School

| VLAN | Nom | Sous-réseau | Usage |
|------|-----|-------------|-------|
| 10 | DS-STAFF | 192.168.10.0/24 | Personnel, enseignants (802.1X) |
| 20 | DS-ETUDIANTS | 192.168.20.0/24 | Étudiants (802.1X) |
| 30 | DS-INVITES | 192.168.30.0/24 | Visiteurs, Internet uniquement |
| 40 | DS-IOT | 192.168.40.0/24 | Imprimantes, capteurs |
| 50 | DS-SERVEURS | 192.168.50.0/24 | RADIUS-DS .10, Intranet-DS .20, Syslog-DS .30 |
| 99 | DS-GESTION | 192.168.99.0/24 | Administration bornes/switches |

## EPI Business School

| VLAN | Nom | Sous-réseau | Usage |
|------|-----|-------------|-------|
| 110 | BS-STAFF | 192.168.110.0/24 | Personnel, enseignants (802.1X) |
| 120 | BS-ETUDIANTS | 192.168.120.0/24 | Étudiants (802.1X) |
| 130 | BS-INVITES | 192.168.130.0/24 | Visiteurs, Internet uniquement |
| 140 | BS-IOT | 192.168.140.0/24 | Imprimantes, capteurs |
| 150 | BS-SERVEURS | 192.168.150.0/24 | RADIUS-BS .10, Intranet-BS .20, Syslog-BS .30 |
| 199 | BS-GESTION | 192.168.199.0/24 | Administration bornes/switches |

## Liaisons backbone (/30)

| Lien | Réseau |
|------|--------|
| Router-CORE ↔ FW-DS | 10.0.0.0/30 (CORE=.1, FW-DS=.2) |
| Router-CORE ↔ FW-BS | 10.0.0.4/30 (CORE=.5, FW-BS=.6) |
| Router-CORE ↔ ISP | 203.0.113.0/30 |

> Note (écart E1 corrigé) : `192.168.64.0/18` ne couvre que les VLAN 110/120 ; une route
> complémentaire `192.168.128.0/17` a été ajoutée sur Router-CORE pour router aussi les
> VLAN 130, 140, 150, 199 vers FW-BS.
