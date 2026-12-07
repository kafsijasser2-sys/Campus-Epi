# Serveurs — EPI Digital School

## RADIUS-DS (192.168.50.10 /24, GW 192.168.50.1)
- Desktop → IP Configuration : IP statique ci-dessus.
- Services → AAA → **On**.
- Network Configuration (clients RADIUS, un par borne Enterprise) :

  | Client Name | Client IP | Secret | ServerType |
  |---|---|---|---|
  | AP-Staff-DS | (IP de la borne) | `<RADIUS_SECRET_DS>` | Radius |
  | AP-Etud-DS | (IP de la borne) | `<RADIUS_SECRET_DS>` | Radius |

- User Setup (comptes de test) :

  | Username | Password |
  |---|---|
  | prof1 | `<PASSWORD_PLACEHOLDER>` |
  | prof2 | `<PASSWORD_PLACEHOLDER>` |
  | etu1 | `<PASSWORD_PLACEHOLDER>` |
  | etu2 | `<PASSWORD_PLACEHOLDER>` |

> Le secret saisi ici doit être identique, caractère pour caractère, à celui saisi
> sur chaque borne (`bornes-wifi.md`). Toute différence fait échouer l'authentification
> sans message d'erreur explicite.

## Intranet-DS (192.168.50.20 /24, GW 192.168.50.1)
- Serveur web interne, accessible en lecture aux profils Staff et Étudiants (via ACL
  DS-STAFF-IN / DS-ETU-IN sur FW-DS).

## Syslog-DS (192.168.99.30 /24, GW 192.168.99.1)
- Câblé sur **f0/7 de SW-CORE-DS, port VLAN 99** (corrigé — écart E4 : l'IP du serveur
  appartient au VLAN de gestion, le port d'accès doit donc être VLAN 99 et non VLAN 50).
- Services → Syslog → **On**.
- Reçoit les logs de FW-DS (`logging host 192.168.99.30`, `logging trap informational`).
