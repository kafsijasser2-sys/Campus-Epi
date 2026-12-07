# 04_Procedures_Installation

Placez ici `Guide_Installation_PacketTracer_Campus_EPI.pdf`.

Résumé de l'ordre de configuration recommandé :
1. Router-ISP et serveur INTERNET (connectivité de base).
2. Router-CORE : interfaces, routes, ACL INTER-ECOLES.
3. FW-DS : sous-interfaces, DHCP, ACL par VLAN.
4. SW-CORE-DS : VLAN, trunk, ports access.
5. Serveurs DS : IP statiques, AAA sur RADIUS-DS.
6. Bornes Wi-Fi DS : SSID et sécurité (GUI).
7. Test complet du site DS (section 11 du guide) avant de continuer.
8. Répéter 3–7 pour EPI Business School.
9. Test de la communication inter-écoles (staff ↔ staff autorisé, le reste bloqué).

Voir aussi la section 13 du guide ("Limites de Packet Tracer à mentionner dans le rapport")
et la section 12 ("Dépannage — erreurs courantes").
