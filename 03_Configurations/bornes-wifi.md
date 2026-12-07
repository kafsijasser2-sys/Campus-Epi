# Configuration des bornes Wi-Fi (interface graphique, Port 1 de chaque AP-PT)

> ⚠️ Les valeurs de PSK et de secret RADIUS ci-dessous sont des **placeholders**.
> Ne jamais committer les valeurs réelles utilisées en TP.

| Borne | SSID | Sécurité | RADIUS IP : Port | Secret RADIUS | PSK |
|-------|------|----------|-------------------|----------------|-----|
| AP-Staff-DS | EPI-DS-STAFF | WPA2-Enterprise | 192.168.50.10 : 1812 | `<RADIUS_SECRET_DS>` | — |
| AP-Etud-DS | EPI-DS-ETUDIANTS | WPA2-Enterprise | 192.168.50.10 : 1812 | `<RADIUS_SECRET_DS>` | — |
| AP-Guest-DS | EPI-DS-GUEST | WPA2-PSK | — | — | `<GUEST_PSK_DS>` |
| AP-IoT-DS | EPI-DS-IOT | WPA2-PSK | — | — | `<IOT_PSK_DS>` |
| AP-Staff-BS | EPI-BS-STAFF | WPA2-Enterprise | 192.168.150.10 : 1812 | `<RADIUS_SECRET_BS>` | — |
| AP-Etud-BS | EPI-BS-ETUDIANTS | WPA2-Enterprise | 192.168.150.10 : 1812 | `<RADIUS_SECRET_BS>` | — |
| AP-Guest-BS | EPI-BS-GUEST | WPA2-PSK | — | — | `<GUEST_PSK_BS>` |
| AP-IoT-BS | EPI-BS-IOT | WPA2-PSK | — | — | `<IOT_PSK_BS>` |

## Procédure (par borne)
1. Cliquer sur la borne → onglet **GUI** (pas de CLI complète sur AP-PT) → **Port 1**.
2. Renseigner le SSID indiqué ci-dessus.
3. Authentication : `WPA2-Enterprise` (Staff/Étudiants) ou `WPA2-PSK` (Invités/IoT).
   — Packet Tracer ne propose pas WPA3 : limite à mentionner dans le rapport.
4. Enterprise : RADIUS Server IP, port 1812, Shared Secret identique à celui déclaré
   sur le serveur RADIUS correspondant (voir `serveurs-DS.md` / `serveurs-BS.md`).
5. PSK : Pass Phrase (8 caractères minimum — en production, 20+ caractères aléatoires,
   voir recommandations durcissement dans `08_Preparation_Etape4_Attaques/`).
6. Fermer la fenêtre : application immédiate, pas de redémarrage requis.

## Limites connues (Packet Tracer)
- WPA3-Enterprise / SAE non disponibles.
- Portail captif non simulable nativement.
- PMF (802.11w) non configurable depuis l'interface de l'AP.
