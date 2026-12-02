# 🖧 Installer et configurer Proxmox VE dans une VM

> Pas-à-pas complet, capture par capture : 22 étapes, chaque choix expliqué.

![BTS SIO](https://img.shields.io/badge/BTS%20SIO-SISR-15131f) ![Proxmox](https://img.shields.io/badge/Proxmox%20VE-9.3-ffc933) ![Hyperviseur](https://img.shields.io/badge/Hyperviseur-type%201-d9261f)

📄 **Fiche complète (PDF)** : [`docs/atelier-installation-proxmox.pdf`](docs/atelier-installation-proxmox.pdf)

## 🎯 Objectif
Installer **Proxmox VE**, un hyperviseur de type 1, dans une VM VMware Workstation, lui donner une **adresse IP fixe** et l'administrer depuis son **interface web**.

## 🛠️ Environnement
| | |
|---|---|
| Logiciel | Proxmox VE 9.3 (basé sur Debian, gratuit et open source) |
| Machine | VM VMware Workstation · 4 cœurs, 4 Go RAM, disque 100 Go SATA, NAT |
| Contexte | TP BTS SIO SISR, H3 Hitema, décembre 2026 |
| Compétences | 5.2 Déployer un service · 6.1 Mettre en place son environnement d'apprentissage |

## 🧭 Les 22 étapes en 5 temps
| Temps | Étapes | Choix principaux |
|---|---|---|
| 1. Télécharger Proxmox | 1 | ISO officielle 9.3-1 (vérif. SHA256) |
| 2. Créer la VM | 2 – 7 | Type « Autre 64 bits », 4 cœurs, 4 Go, NAT |
| 3. Créer le disque | 8 – 13 | LSI Logic, **SATA**, 100 Go non pré-alloué |
| 4. Installer Proxmox VE | 14 – 20 | Install graphique, ext4 sur `/dev/sda`, France/Paris/fr, IP fixe |
| 5. Interface web | 21 – 22 | `https://192.168.108.139:8006`, root · Linux PAM |

## 📋 Fiche technique
| | |
|---|---|
| Nom | `pve.localdomain` |
| Réseau | `192.168.108.139/24` · passerelle et DNS `192.168.108.2` (NAT VMware) |
| Disque | 100 Go SATA · ext4 · stockages `local` et `local-lvm` |
| Accès | `https://192.168.108.139:8006` · root, royaume Linux PAM |

## 💡 À retenir
- Proxmox VE est un hyperviseur de **type 1** : normalement installé directement sur le serveur (ici dans une VM pour le TP).
- Il s'administre à distance depuis un navigateur, sur le port **8006**.
- Un serveur a besoin d'une **IP fixe** pour être joignable.
- Dans une VM, il faut la **virtualisation imbriquée** (VT-x/AMD-V) pour lancer des VM dans Proxmox.

## ➡️ Suite
Passer au dépôt no-subscription, mettre à jour, activer la virtualisation imbriquée, puis créer une première VM.

## 👥 Équipe
| Membre | GitHub |
|---|---|
| Anis Marzouk | [@Anismk077](https://github.com/Anismk077) |
| Lugane Luciathe | [@Lugane14](https://github.com/Lugane14) |

---
Projet de l'organisation [pro-IT-SIO](https://github.com/pro-IT-SIO) · BTS SIO 2026-2027
