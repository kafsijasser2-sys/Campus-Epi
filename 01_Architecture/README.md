# 01_Architecture

Placez ici :
- `schema_architecture.png` (ou `.pdf`) — Figure 1 du livrable étape 3 : cœur de réseau
  (ISP, Router-CORE), deux sites autonomes (FW + SW + 4 bornes + 3 serveurs), accès Internet
  simulé. Doit représenter composants, rôles, IP/VLAN, flux annotés (protocole/port), zones
  de confiance, et une légende.

## Résumé textuel de l'architecture (en attendant le schéma)

```
                         [ISP] --203.0.113.0/30-- [Router-CORE]
                                                    |        |
                                      10.0.0.0/30   |        |  10.0.0.4/30
                                                [FW-DS]   [FW-BS]
                                                    |          |
                                              [SW-CORE-DS] [SW-CORE-BS]
                                               /  |  |  \      /  |  |  \
                                        AP-Staff AP-Etud AP-Guest AP-IoT  (x BS idem)
                                     + RADIUS/Intranet/Syslog servers + imprimante IoT
```

- ACL INTER-ECOLES sur Router-CORE : seul staff DS ↔ staff BS autorisé, tout le reste
  (étudiants, invités, IoT, gestion) explicitement bloqué entre les deux écoles.
- Réseau de gestion (VLAN 99/199) isolé, interdit au staff.
