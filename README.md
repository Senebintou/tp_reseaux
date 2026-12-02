# TP Réseau : configuration de base de deux switchs Cisco

Travaux pratiques réalisés avec **Cisco Packet Tracer**, dans le cadre du cours Cisco Networking Academy (CCNA, Introduction to Networks).

## Objectif
Construire un petit réseau local (2 switchs, 2 PC), sécuriser l'accès aux équipements et vérifier la connectivité.

## Topologie
| Appareil | Nom (hostname) | Adresse IP | Masque |
|---|---|---|---|
| Switch0 (2960) | S0 | 192.168.1.2 | 255.255.255.0 |
| Switch1 (2960) | S1 | 192.168.1.3 | 255.255.255.0 |
| PC0 | PC0 | 192.168.1.10 | 255.255.255.0 |
| PC1 | PC1 | 192.168.1.11 | 255.255.255.0 |

Liaisons : PC0 ↔ Switch0 (Fa0/2), PC1 ↔ Switch1 (Fa0/2), Switch0 ↔ Switch1 (Fa0/1).

## Ce qui a été configuré (CLI Cisco IOS)
- Nom des équipements (`hostname`)
- Mot de passe chiffré du mode privilégié (`enable secret`)
- Mots de passe sur la console et les lignes VTY (`line console 0`, `line vty 0 15`)
- Chiffrement des mots de passe (`service password-encryption`)
- Bannière d'avertissement (`banner motd`)
- Adresse de gestion sur l'interface VLAN 1 (SVI)
- Sauvegarde de la configuration (`copy running-config startup-config`)

## Vérifications
- `ping` PC0 vers PC1 : 4 réponses sur 4, 0 % de perte
- `ping` vers les deux switchs (192.168.1.2 et 192.168.1.3)
- `show running-config` et `show ip interface brief`

## Fichiers
- `tp_reseau_switch_initial.pkt` : fichier Packet Tracer
- `captures/` : topologie, ping, configuration, interfaces

## Compétences
Configuration d'équipements Cisco, adressage IPv4, sécurisation de base de l'accès (mots de passe chiffrés, bannière), tests de connectivité.

> Les mots de passe de ce dépôt sont des valeurs de TP, utilisées uniquement en laboratoire.
