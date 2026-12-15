<div align="center">

<img src="assets/logo.png" width="96" alt="Logo NAMI">

<h1>NAMI</h1>
<p><strong>Network Administration &amp; Management Interface</strong></p>

<p>
  <img src="https://img.shields.io/badge/RELEASE-Disponible-2563EB?style=for-the-badge" alt="Release disponible">
  <img src="https://img.shields.io/badge/PLATEFORME-Windows%2010%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10 et 11">
</p>

<p>
  <img src="https://img.shields.io/badge/C%23-.NET%208-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="C# et .NET 8">
  <img src="https://img.shields.io/badge/NETWORK-Switchs%20%26%20Routeurs-2563EB?style=for-the-badge" alt="Switchs et routeurs">
  <img src="https://img.shields.io/badge/CONNEXION-S%C3%A9rie%20%7C%20Telnet%20%7C%20SSH-0D9488?style=for-the-badge" alt="Série, Telnet et SSH">
</p>

<p>
  <img src="https://img.shields.io/badge/VIRTUALISATION-QEMU-FF6600?style=for-the-badge&logo=qemu&logoColor=white" alt="QEMU">
  <img src="https://img.shields.io/badge/ASSISTANCE-Claude%20%28Anthropic%29-D97757?style=for-the-badge" alt="Assistance Claude (Anthropic)">
</p>

<p>
  <img src="https://img.shields.io/badge/LICENCE-Propri%C3%A9taire-DC2626?style=flat-square" alt="Licence propriétaire">
  <a href="https://github.com/ChasseurDeScriptKiddies/NAMI/releases/latest"><img src="https://img.shields.io/github/v/release/ChasseurDeScriptKiddies/NAMI?style=flat-square&label=derni%C3%A8re%20version" alt="Dernière version"></a>
  <a href="https://github.com/ChasseurDeScriptKiddies/NAMI/stargazers"><img src="https://img.shields.io/github/stars/ChasseurDeScriptKiddies/NAMI?style=flat-square&logo=github&label=Stars" alt="GitHub Stars"></a>
</p>

</div>

---

<div align="center">

**Navigation**

[Présentation](#présentation) · [Fonctionnalités](#fonctionnalités) · [Compatibilité](#compatibilité)

[Téléchargement](#téléchargement--disponibilité) · [Laboratoire réseau](#laboratoire-réseau-virtuel) · [Mises à jour](#mises-à-jour) · [Licences](#transparence-licences--mentions-légales)

</div>

---

> [!NOTE]
> Ce dépôt distribue **uniquement** les exécutables publiés de NAMI (voir [Releases](https://github.com/ChasseurDeScriptKiddies/NAMI/releases)).
> Le code source n'est pas hébergé ici.

## Présentation

**NAMI (Network Administration & Management Interface)** est une application Windows conçue pour simplifier l'administration et la configuration des équipements réseau.

L'objectif est de proposer une interface graphique centralisée permettant de gérer des switchs et des routeurs, sans devoir effectuer chaque opération manuellement depuis un terminal.

Le projet s'inspire notamment de l'ergonomie de certains outils professionnels d'administration réseau, tout en proposant sa propre interface et ses fonctionnalités.

NAMI est actuellement orienté vers les équipements fonctionnant sous **Cisco IOS**.

## Fonctionnalités

| Fonctionnalité | Description |
|---|---|
| Détection des équipements | Identification automatique du type d'équipement (switch couche 2, switch couche 3, routeur) : seuls les onglets pertinents s'affichent. |
| Connexion série | Connexion aux équipements via un port COM (câble console). |
| Connexion Telnet | Administration à distance des équipements compatibles. |
| Connexion SSH | Administration à distance chiffrée — utile pour une VM de laboratoire ou un équipement n'exposant que SSH. |
| Configuration réseau | Gestion des principales configurations des switchs et routeurs (identité, VLAN, routage, DHCP…). |
| Supervision réseau | Serveur syslog, communauté SNMP en lecture seule, CDP/LLDP. |
| Interface des ports | Visualisation et gestion des interfaces réseau. |
| Gestion des VLAN | Consultation et configuration des VLAN. |
| Routage | Gestion des paramètres de routage pris en charge. |
| Lecture de configuration | Récupération et consultation du `running-config`. |
| Comparaison de configuration | Comparaison des configurations avant application des changements. |
| Validation des modifications | Vérification des modifications avant leur envoi à l'équipement. |
| Terminal intégré | Accès aux commandes CLI directement depuis NAMI, avec police et couleurs personnalisables. |
| Accès web | Ouverture de l'interface web d'un équipement (pare-feu, point d'accès…) dans le navigateur ou un aperçu intégré. |
| Personnalisation | Thème clair/sombre, couleur d'accent, réorganisation libre des onglets, animations activables. |
| Mises à jour intégrées | Vérification et installation en un clic, avec vérification d'intégrité (SHA-256). |
| Laboratoire virtuel | Expérimentation sur des équipements virtuels grâce à QEMU. |

## Compatibilité

### Systèmes d'exploitation

NAMI est actuellement conçu exclusivement pour :

- Windows 10 (64 bits)
- Windows 11 (64 bits)

La compatibilité avec Linux et macOS n'a pas été étudiée à ce stade.

### Équipements réseau

La compatibilité actuellement testée concerne des images génériques **Cisco IOS** : commutateurs Catalyst (y compris 1000/1200/1300),
routeurs ISR (y compris la série 4000 et les modèles compacts de la série 800), ainsi que du matériel industriel (IE, CGS, ME).

NAMI reconnaît également certains équipements Cisco qu'il ne configure pas (NX-OS, IOS-XR, ASA, Small Business) et l'indique
clairement plutôt que d'échouer sans explication.

Aucune compatibilité générale avec l'ensemble des versions de Cisco IOS ou avec d'autres constructeurs n'est garantie pour le moment.

L'objectif à terme est d'étendre progressivement la compatibilité à une plus grande variété de systèmes et d'équipements réseau.

## Téléchargement & Disponibilité

NAMI est distribué exclusivement sous forme d'exécutable portable ou d'installateur Windows, publiés dans la section
**[Releases](https://github.com/ChasseurDeScriptKiddies/NAMI/releases)** de ce dépôt :

- **`NAMI-Setup.exe`** — installateur recommandé pour la première installation (raccourcis, désinstallation propre).
- **`NAMI.exe`** — exécutable portable, à exécuter directement sans installation.

Une somme de contrôle SHA-256 accompagne chaque fichier pour en vérifier l'intégrité.

> [!TIP]
> Première installation → **`NAMI-Setup.exe`**. Déjà installé → inutile de retélécharger quoi que ce soit : l'onglet
> **Apparence → Mises à jour** de l'application s'en charge en un clic.

Le code source de NAMI n'est pas public. Le projet est distribué sous licence propriétaire.

## Laboratoire réseau virtuel

NAMI propose un laboratoire réseau virtuel destiné aux étudiants, développeurs, administrateurs réseau et à toute personne souhaitant expérimenter sans disposer d'équipements physiques.

Ce laboratoire repose sur **QEMU**, un émulateur et virtualiseur open source.

### Fonctionnement

- QEMU doit être installé séparément par l'utilisateur.
- NAMI détecte automatiquement la présence de QEMU sur le système.
- Lorsque QEMU est détecté, l'onglet **« Labo réseau »** devient disponible dans l'application.
- En l'absence de QEMU, cette fonctionnalité n'est pas accessible.
- L'utilisateur doit importer ses propres images de systèmes réseau compatibles.
- NAMI permet ensuite de créer et de gérer des équipements virtuels pour réaliser des expérimentations réseau.

### Important

**QEMU et les images de systèmes réseau ne sont pas fournis avec NAMI.**

L'installation de QEMU ainsi que l'obtention et l'importation des images compatibles restent à la charge de l'utilisateur.

### À propos de QEMU

QEMU est un projet open source indépendant utilisé par NAMI pour son laboratoire virtuel.

- Site officiel : [qemu.org](https://www.qemu.org/)
- Dépôt du code source : [GitLab – QEMU](https://gitlab.com/qemu-project/qemu)
- Miroir GitHub : [github.com/qemu/qemu](https://github.com/qemu/qemu)
- Licence : [GNU General Public License](https://www.qemu.org/license-gpl-2/)

QEMU n'est ni développé ni maintenu par l'équipe de NAMI.

## Mises à jour

NAMI dispose d'un mécanisme de vérification des mises à jour intégré, qui interroge anonymement **ce dépôt public**
(ses *Releases*, qui ne contiennent aucun code source) pour savoir si une nouvelle version est disponible.

Lorsqu'une mise à jour est détectée :

1. L'utilisateur est informé de la disponibilité d'une nouvelle version.
2. Les informations de la mise à jour peuvent être affichées.
3. L'utilisateur choisit s'il souhaite lancer son installation (téléchargement et vérification SHA-256 automatiques).

**Aucune mise à jour n'est installée sans intervention de l'utilisateur.** Une fois NAMI installé, ces mises à jour
remplacent uniquement l'exécutable applicatif : il n'est pas nécessaire de retélécharger l'installateur à chaque version.

## Transparence, licences & mentions légales

### Propriété du projet

> [!IMPORTANT]
> NAMI est un logiciel indépendant et **propriétaire**. Son code source, son interface et ses éléments propres ne
> sont pas distribués sous licence open source. Toute reproduction, redistribution ou modification non autorisée
> du logiciel est interdite.

### Logiciels et technologies tiers

NAMI utilise ou peut s'appuyer sur différents logiciels et composants tiers, notamment [SSH.NET](https://github.com/sshnet/SSH.NET)
(connexion SSH) et [System.IO.Ports](https://www.nuget.org/packages/System.IO.Ports) (connexion série), tous deux sous licence MIT.

Les licences et droits associés à ces composants restent la propriété de leurs auteurs respectifs.

Concernant QEMU, le projet et sa licence open source sont consultables depuis les liens indiqués dans la section consacrée au laboratoire virtuel.

### Assistance au développement

Une partie du développement de NAMI a été réalisée avec l'assistance de **Claude**, un modèle d'intelligence artificielle développé par Anthropic.

### Marques et affiliations

NAMI est un projet indépendant.

Il n'est ni affilié, ni sponsorisé, ni approuvé par Cisco, Hirschmann ou tout autre fabricant d'équipements réseau.

Les noms, marques, logos et produits cités appartiennent à leurs propriétaires respectifs.

---

<div align="center">

**NAMI — Network Administration & Management Interface**

*Simplifier l'administration réseau, une interface à la fois.*

</div>
