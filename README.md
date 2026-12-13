# 🏠 TP Réseaux & IoT : Architecture Smart Home (Cisco Packet Tracer)


**Contexte :** M2 CYP HIS - Travaux Pratiques Architecture Réseau et Domotique IoT
**Simulateur :** Cisco Packet Tracer

## 📝 Présentation du Projet
Ce projet consiste en la conception, la configuration et l'automatisation complète d'une maison intelligente (Smart Home) connectée. L'objectif est de permettre la supervision et le contrôle à distance des équipements domotiques via un smartphone.

## 🎯 Fonctionnalités réalisées
- **Architecture Multi-Zones** : Segmentation de la maison en 5 zones (Façade, Salon, Chambre, Garage, Cuisine) avec des commutateurs L2 (Cisco Catalyst 2960).
- **Adressage & DHCP** : Attribution dynamique des adresses IPv4 aux capteurs, actionneurs et au smartphone via des pools DHCP configurés sur les routeurs Cisco IOS.
- **Routage Dynamique** : Configuration du protocole **EIGRP (AS 1)** pour assurer la connectivité de bout en bout entre le réseau distant (20.0.0.0/8) et le serveur IoE local (1.0.0.0/8).
- **Wi-Fi Sécurisé** : Configuration d'un point d'accès avec authentification WPA2-PSK pour le réseau distant.
- **Domotique (IoT)** : Déploiement d'un serveur IoE (Server0), enregistrement de 26 objets connectés, et programmation de 18 règles logiques d'automatisation (Conditions / Actions).
<img width="1717" height="763" alt="Capture d&#39;écran 2026-12-13 211528" src="https://github.com/user-attachments/assets/a6415c44-0f02-4176-bd66-208882868bde" />

## 🛠️ Détails Techniques
- **Plan d'adressage** :
  - Réseau interne (Maison) : `1.0.0.0/8` (Serveur IoE : `1.0.0.8`)
  - Réseau WAN (Lien série) : `10.0.0.0/8`
  - Réseau distant (Wi-Fi) : `20.0.0.0/8`
- **Scénarios d'automatisation clés** :
  - Allumage automatique de la webcam et de la lampe de rue à la détection de mouvement sur la façade.
  - Déverrouillage des portes (salon, chambre, cuisine) par détection de présence.
  - Mode "Économie d'énergie" dans la chambre : l'activation de la climatisation (AC) ferme automatiquement la fenêtre et coupe le ventilateur.

## 🚀 Résultats et Validation
- Le Smartphone distant (`20.0.0.2`) communique parfaitement avec le serveur local (`1.0.0.8`).
- Tous les objets sont enregistrés et visibles avec un indicateur vert sur le tableau de bord (home.html).
- Les tests fonctionnels (`Alt + Clic` sur les capteurs) valident le bon déclenchement des règles (portes qui s'ouvrent, lampes qui s'allument, etc.).


## 📂 Contenu du Dépôt
- `TP_SmartHome.pkt` : Fichier de simulation complet (à ouvrir avec Cisco Packet Tracer).
- `README.md` : Documentation du projet.
