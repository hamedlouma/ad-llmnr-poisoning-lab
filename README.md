# Lab Active Directory : reconnaissance interne et capture de hash

![Windows Server 2022](https://img.shields.io/badge/Windows%20Server-2022-0078D6?logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-002D9C?logo=microsoft&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?logo=virtualbox&logoColor=white)

## 📌 Présentation du projet

Lab pédagogique autour d'**Active Directory** : monter un petit domaine, puis se mettre côté défense pour comprendre **comment un attaquant déjà présent sur le réseau interne reconnaît le domaine et récupère une empreinte de mot de passe** — et surtout quelles configurations l'en empêchent.

Le lab reproduit volontairement un domaine **mal durci** (Windows Defender désactivé, protocoles de résolution hérités actifs) pour observer ce que ces mauvaises pratiques exposent. Chaque étape offensive est suivie de sa **détection** et de sa **correction**.

Projet réalisé entre décembre 2025 et janvier 2026, pendant mon semestre Erasmus+ à l'Universidad de Castilla-La Mancha.

> Toutes les manipulations ont eu lieu dans un lab fermé, sur mes propres machines virtuelles. Les comptes (`hamed1`, `hamed2`) sont fictifs. Ces techniques ne s'emploient que sur un système dont on a la responsabilité ou l'autorisation écrite.

**Stack :** Windows Server 2022 · Active Directory · DNS · Windows 10 Pro · Kali Linux · VirtualBox · GPO

## 🎯 Objectifs

- Déployer un contrôleur de domaine `corp.local` (AD DS, DNS) et deux postes clients
- Organiser le domaine (OU, GPO) et ouvrir le réseau pour les tests
- Comprendre la reconnaissance interne : découverte des hôtes, énumération des comptes
- Observer une capture d'empreinte par empoisonnement LLMNR / NBT-NS
- Pour chaque étape, écrire la détection et la correction côté défense

## 🏗 Architecture

<p align="center">
  <img src="images/architecture.png" alt="Topologie : Kali, DC01, WS01, WS02 sur le réseau 10.69.20.0/24" width="750">
</p>

<p align="center"><i>Domaine corp.local : un contrôleur de domaine, deux postes clients et une machine Kali sur le même réseau interne (10.69.20.0/24).</i></p>

| Machine | Rôle | OS | IP |
| --- | --- | --- | --- |
| DC01.corp.local | Contrôleur de domaine (AD DS, DNS) | Windows Server 2022 | 10.69.20.3 |
| WS01.corp.local | Poste client | Windows 10 Pro | 10.69.20.5 |
| WS02.corp.local | Poste client | Windows 10 Pro | 10.69.20.6 |
| Kali | Poste d'analyse (sur le réseau interne) | Kali Linux | 10.69.20.4 |

**Réseau :** NAT VirtualBox `10.69.20.0/24` · passerelle `.1`. Pour cet exercice, le lab est volontairement peu durci : Defender désactivé sur les postes, LLMNR et NBT-NS laissés actifs.

## ⭐ Déroulé

```mermaid
flowchart LR
    A[1. Domaine AD<br/>corp.local] --> B[2. OU et GPO]
    B --> C[3. Reconnaissance<br/>decouverte + enumeration]
    C --> D[4. Capture d'empreinte<br/>LLMNR / NBT-NS]
    D --> E[5. Detection<br/>et durcissement]
```

---

## 🔧 Mise en œuvre

### Phase 1 — Monter le domaine

Installation des rôles **AD DS** et **DNS** sur DC01, création du domaine `corp.local`, puis jonction des deux postes Windows 10.

<img src="images/phase1-roles-ad-dns.png" alt="Rôles AD DS et DNS sur DC01" width="750">

*Rôles AD DS et DNS actifs sur DC01.*

Pour que les machines se répondent pendant les tests, le ping entrant (ICMPv4, règle « File and Printer Sharing — Echo Request ») est autorisé dans le pare-feu Windows.

<img src="images/phase1-regle-ping.png" alt="Activation de la règle Echo Request dans le pare-feu Windows" width="750">

*Activation du ping entrant dans le pare-feu Windows.*

### Phase 2 — Organiser le domaine

Création des unités d'organisation (`DomainUsers_OU`, `Workstations_OU`) et préparation des GPO.

<img src="images/phase2-unites-organisation.png" alt="Unités d'organisation dans Active Directory" width="650">

*Unités d'organisation du domaine.*

### Phase 3 — Reconnaissance interne

Depuis la machine Kali, placée sur le même réseau, on cherche d'abord les hôtes vivants. `nmap -sn` fait une simple découverte (sans scan de ports) :

```bash
┌──(kali㉿kali)-[~]
└─$ sudo nmap -sn 10.69.20.0/24
Starting Nmap 7.95 ( https://nmap.org ) at 2026-01-04 09:42 EST
Nmap scan report for 10.69.20.1
Host is up (0.0018s latency).
...
Nmap scan report for 10.69.20.3
Host is up (0.00061s latency).
...
Nmap done: 256 IP addresses (6 hosts up) scanned in 2.09 seconds
```

On cherche ensuite quels noms de comptes existent dans le domaine. `kerbrute` interroge le service Kerberos du contrôleur de domaine : la réponse diffère selon que le compte existe ou non, ce qui permet de valider une liste de noms **sans tenter de mot de passe**.

```txt
┌──(kali㉿kali)-[~]
└─$ ./kerbrute userenum -d corp.local --dc 10.69.20.3 users-dict.txt
...
2026/01/04 14:48:14 >  [+] VALID USERNAME:  hamed1@corp.local
2026/01/04 14:48:14 >  [+] VALID USERNAME:  Administrator@corp.local
2026/01/04 14:48:14 >  [+] VALID USERNAME:  hamed2@corp.local
2026/01/04 14:48:14 >  Done! Tested 19 usernames (3 valid) in 0.021 seconds
```

**Détection :** l'énumération Kerberos laisse une rafale d'événements `4768` (demandes de ticket) échoués sur le DC. La découverte `nmap` reste discrète, mais une segmentation réseau en réduit la portée.

### Phase 4 — Capture d'empreinte par empoisonnement LLMNR / NBT-NS

Quand un poste Windows cherche un nom que le DNS ne résout pas (faute de frappe, partage inexistant), il se rabat sur deux vieux protocoles, **LLMNR** et **NBT-NS**, qui demandent « à la cantonade » sur le réseau local : *« qui est ce nom ? »*. Un outil d'écoute répond « c'est moi », et le poste lui envoie alors son empreinte d'authentification **NetNTLMv2**.

Cette empreinte ne donne pas le mot de passe directement : c'est un condensat, qu'un attaquant tenterait ensuite de « casser » **hors ligne**. Un mot de passe long et complexe résiste ; un mot de passe faible tombe.

```txt
[*] [LLMNR]  Poisoned answer sent to 10.69.20.5 for name host-name
[SMB] NTLMv2-SSP Client   : 10.69.20.5
[SMB] NTLMv2-SSP Username : CORP\hamed1
[SMB] NTLMv2-SSP Hash     : hamed1::CORP:<empreinte NetNTLMv2 — non reproduite>
```

> L'empreinte capturée n'est volontairement pas reproduite ici. Il s'agissait d'un compte de lab, mais une empreinte d'authentification ne se publie pas.

Ce scénario n'a pu aboutir que parce que le lab était volontairement peu durci — c'est justement ce que la phase suivante corrige.

### Phase 5 — Pourquoi ça marche, et comment l'empêcher

Dans ce lab, **Windows Defender était désactivé** sur les postes, ce qui retire une couche de détection et de blocage.

<img src="images/phase3-defender-desactive.png" alt="Protection en temps réel de Windows Defender désactivée" width="750">

*État du lab : protection en temps réel désactivée (à ne pas faire en production).*

| Faiblesse exploitée | Correction |
| --- | --- |
| LLMNR actif | Désactiver LLMNR par GPO (*Turn off multicast name resolution*) |
| NBT-NS actif | Désactiver NetBIOS over TCP/IP sur les cartes réseau |
| Mots de passe faibles | Phrases de passe longues ; comptes à privilèges distincts |
| Énumération Kerberos possible | Surveiller les événements `4768`/`4625`, segmenter le réseau |
| Defender désactivé | Garder l'antivirus et la détection actifs |
| Pas de signature SMB | Imposer la signature SMB pour gêner le relais d'empreinte |

## 📊 Résultats

- Domaine `corp.local` opérationnel : AD DS, DNS, deux postes joints, OU et GPO
- Reconnaissance comprise : découverte des hôtes puis énumération des comptes sans mot de passe
- Mécanisme de l'empoisonnement LLMNR / NBT-NS compris de bout en bout
- Une détection et une correction associées à chaque étape

## 📘 Ce que j'ai appris

- Un attaquant interne n'a pas besoin de mot de passe pour commencer : il écoute et il énumère.
- Deux protocoles hérités (LLMNR, NBT-NS), actifs par défaut, suffisent à exposer une empreinte.
- La solidité du mot de passe décide de la suite : une empreinte capturée n'est utile que si le mot de passe est faible.
- Désactiver l'antivirus pour « que ça marche » en lab rappelle, à l'envers, à quoi il sert.

## 🧠 Compétences démontrées

Active Directory (AD DS, OU, GPO) · DNS · Sécurité des réseaux internes · Reconnaissance (nmap, énumération Kerberos) · Protocoles LLMNR / NBT-NS / NTLM · Détection (journaux Windows) · Durcissement AD

## 🚀 Feuille de route

- [x] Lab AD, reconnaissance et capture d'empreinte : terminé en janvier 2026
- [ ] Désactiver LLMNR et NBT-NS par GPO, puis refaire le test pour vérifier
- [ ] Imposer la signature SMB et mesurer l'effet
- [ ] Rejouer les étapes avec un SIEM à l'écoute (lien avec le projet SIEM Wazuh)

---

Projet lié : [HowlLab — Active Directory d'entreprise](https://github.com/hamedlouma/active-directory-lab), un domaine complet avec DNS, DHCP, GPO et partages cloisonnés.
