# Serveurs — EPI Business School

## RADIUS-BS (192.168.150.10 /24, GW 192.168.150.1)
- Services → AAA → **On**.
- Network Configuration :

  | Client Name | Client IP | Secret | ServerType |
  |---|---|---|---|
  | AP-Staff-BS | (IP de la borne) | `<RADIUS_SECRET_BS>` | Radius |
  | AP-Etud-BS | (IP de la borne) | `<RADIUS_SECRET_BS>` | Radius |

- User Setup : comptes de test indépendants de ceux de RADIUS-DS (aucun compte
  partagé entre les deux écoles dans ce modèle).

## Intranet-BS (192.168.150.20 /24, GW 192.168.150.1)
- Serveur web interne du site BS.

## Syslog-BS (192.168.199.30 /24, GW 192.168.199.1)
- Câblé sur **f0/7 de SW-CORE-BS, port VLAN 199**.
- Reçoit les logs de FW-BS (`logging host 192.168.199.30`).
