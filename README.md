# Funkytown-projet-Reseaux-CESI

## Présentation générale

Ce dépôt contient la conception et la mise en œuvre d’une infrastructure réseau complète pour la ville fictive de **FunkyTown**, réalisée dans le cadre d’un projet pédagogique (CESI). L’objectif n’est pas seulement d’obtenir une maquette fonctionnelle sous **Cisco Packet Tracer**, mais de proposer une architecture **cohérente, justifiée et proche d’un contexte professionnel réel**.

Le projet couvre plusieurs sites (entreprises et services publics) interconnectés via un FAI simulé, avec une attention particulière portée au **plan d’adressage IPv4**, à la **segmentation par VLAN**, à l’utilisation du **DHCP**, ainsi qu’à une **interconnexion IPv6** vers un Datacenter.

---

## Objectifs du projet

* Concevoir un **plan d’adressage IP clair et structuré**
* Adapter les masques aux besoins réels (VLSM lorsque nécessaire)
* Mettre en œuvre des **VLAN** pour séparer les usages
* Assurer la **connectivité Internet** de chaque site via le FAI
* Implémenter une **interconnexion IPv6** avec un Datacenter distant
* Fournir une base propre et compréhensible pour la configuration Packet Tracer et la soutenance

---

## Architecture globale

Le réseau de FunkyTown est composé des éléments suivants :

* Plusieurs sites clients (ESN eXia, Bibliothèque municipale, Engie, Digiplex)
* Un **FAI simulé** assurant l’accès Internet
* Un **serveur Web Google** dans le réseau FAI
* Un **Datacenter en IPv6** hébergeant un serveur Meraki

Chaque site dispose de sa propre architecture interne (réseau plat ou segmenté), puis est relié au FAI via une liaison point-à-point.

---

## Description des sites

### ESN eXia

* Réseau imposé : **192.168.1.0/24**
* Routeur : 192.168.1.254
* Serveur DNS & FTP local : 192.168.1.200
* Postes clients en adressage statique
* Point de départ de l’interconnexion IPv6 vers le Datacenter

### Bibliothèque municipale

* Réseau : **192.168.0.0/24**
* Adressage dynamique via DHCP
* Wi‑Fi ouvert pour le public
* Architecture volontairement simple et orientée utilisateur

### Engie

* Réseau global : **192.168.2.0/24**
* Segmentation par VLAN avec VLSM :

  * VLAN 10 – Technique (~100 hôtes)
  * VLAN 11 – Commercial (~60 hôtes)
  * VLAN 12 – Wi‑Fi Invités (~20 hôtes)
  * Réseau serveur en /30
* Routage inter‑VLAN assuré par le routeur

### Digiplex

* Architecture multi‑services avec forte segmentation
* VLAN imposés avec réseaux en /24 :

  * VLAN 10 à 80 (Conception, Commercial, RH, Hotline, Wi‑Fi, Serveurs, Management…)
* Routage inter‑VLAN via un switch de niveau 3
* VLAN management dédié à l’administration des équipements

---

## Plan d’adressage – Liaisons FAI

Les interconnexions entre les sites et le FAI sont réalisées en **point‑à‑point** avec des réseaux en **/30**, afin d’éviter tout gaspillage d’adresses IPv4.

| Site         | Routeur Site | Routeur FAI |
| ------------ | ------------ | ----------- |
| eXia         | 10.10.10.1   | 10.10.10.2  |
| Bibliothèque | 10.10.10.5   | 10.10.10.6  |
| Engie        | 10.10.10.9   | 10.10.10.10 |
| Digiplex     | 10.10.10.13  | 10.10.10.14 |

---

## Réseau FAI et serveur Web

* Réseau Internet simulé : **108.177.127.0/24**
* Routeur FAI : 108.177.127.1
* Serveur Web (Google) : 108.177.127.139
* Entrée DNS configurée pour : **[www.google.com](http://www.google.com)**

---

## Interconnexion IPv6 avec le Datacenter

* Réseau IPv6 eXia : `2001:DB8:2000::/64`
* Réseau Datacenter : `2001:DB8:1000::/64`
* Réseau du tunnel IPv6 : `2001:DB8:3000::/64`
* Serveur Meraki : `2001:DB8:1000::1`

Cette interconnexion permet de démontrer la coexistence IPv4 / IPv6 et l’accès à un service cloud moderne depuis un réseau d’entreprise.

---

## Outils utilisés

* Cisco Packet Tracer
* Routage IPv4 et IPv6
* VLAN / VLSM
* DHCP / DNS
* Tunnel IPv6

---

## Conclusion

Ce projet met en évidence l’importance d’une **phase de conception solide** avant toute configuration technique. Le plan d’adressage, la segmentation logique et les choix d’architecture réalisés permettent d’obtenir un réseau **lisible, évolutif et réaliste**, conforme aux attentes d’un contexte professionnel.

Ce dépôt constitue une base complète pour la configuration Packet Tracer et la présentation orale du projet.
