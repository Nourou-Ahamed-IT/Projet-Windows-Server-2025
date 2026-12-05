# Déploiement de Windows Server 2025 sous VirtualBox : NAT, redirection de port et accès distant RDP
Mise en place d'un laboratoire Windows Server 2025 Virtualisé, avec accès distant via le bureau à distance (RDP) .
## Contexte
Projet réalisé dans le cadre de ma formation TSSR (Studi).
Objectif : installer un Server Windows, le configurer en réseau NAT et l'administration à distance depuis Windows11.
## Environnement 
| Élément | Détail |
|---|---|
| Système hôte | Windows 11 Famille |
| Virtualisation | Oracle VirtualBox |
| Système invité | Windows Server 2025 |
| Réseau | NAT avec redirection de port |
| Accès RDP depuis l'hôte | 127.0.0.1:3390 |
| Port RDP du serveur | 3389 |
## Étapes réalisées
1. Création de la machine virtuelle dans VirtualBox
2. Installation de Windows Server 2025
3. Configuration du réseau NAT et redirection du port 3390 vers 3389
4. Activation du Bureau à distance (RDP)
5. Connexion depuis Windows 11 et vérification

## Captures d'écran

### 1. Machine virtuelle VirtualBox
<img width="1594" height="798" alt="AdobeExpressPhotos_c9a5e1fc565e413bba9fd8b995664026_CopyEdited" src="https://github.com/user-attachments/assets/7e1b3fed-89d0-422d-b7c4-01c085de37b5" />

### 2. Serveur installé
<img width="1366" height="781" alt="AdobeExpressPhotos_3ebab74c13134aa9af14ed5b853e21c1_CopyEdited" src="https://github.com/user-attachments/assets/209e7676-7da3-4e0c-9c90-5d292bb28cb4" />

### 3. Configuration réseau (ipconfig)
<img width="1314" height="682" alt="AdobeExpressPhotos_69fe82aba3d449a89512a6d5fad5eefd_CopyEdited" src="https://github.com/user-attachments/assets/83bd767d-3642-4b68-87c2-fc6e88ff4470" />

### 4. Bureau à distance activé
<img width="1316" height="697" alt="AdobeExpressPhotos_f5e695064341475db73193b868c9a247_CopyEdited" src="https://github.com/user-attachments/assets/0901491c-cde1-423b-8b97-acaf71b5d23f" />

### 5. Connexion distante réussie
<img width="873" height="835" alt="AdobeExpressPhotos_3e6df47c4f0c4124806cd1a7538be5e3_CopyEdited" src="https://github.com/user-attachments/assets/4e50b764-0188-4bf1-9495-632e8092491e" />

## Compétences mises en œuvre
- Virtualisation (VirtualBox)
- Installation et configuration de Windows Server
- Réseau : NAT et redirection de ports
- Administration à distance (RDP)

### Difficultés rencontrées

## 1. Difficulté de connexion à Windows Server 2025 depuis Windows 11

Au départ, je n'arrivais pas à établir une connexion Bureau à distance (RDP) entre mon ordinateur Windows 11 et ma machine virtuelle Windows Server 2025 hébergée sur VirtualBox.

## Problème identifié :

- Mauvaise adresse saisie lors de la tentative de connexion.

- Configuration réseau VirtualBox en mode NAT, ne permettant pas une connexion directe à la machine virtuelle depuis l'hôte.

## Solution apportée :

- Vérification de l'adresse IP réelle de la machine virtuelle.

- Configuration d'une règle de redirection de port dans VirtualBox.

- Utilisation du protocole TCP avec le port hôte 3390 redirigé vers le port invité 3389.

## 2. Activation et autorisation du Bureau à distance

La connexion nécessitait également une configuration du service RDP sur Windows Server 2025.

## Solution apportée :

- Activation du Bureau à distance.

- Autorisation des connexions entrantes dans le pare-feu Windows Defender.

- Vérification du fonctionnement du service Remote Desktop Services (TermService).

## 3. Vérification de la connectivité réseau

Pour vérifier que la communication entre Windows 11 et Windows Server fonctionnait, j'ai utilisé PowerShell et la commande :

Test-NetConnection 127.0.0.1 -Port 3390

Résultat : TcpTestSucceeded : True

Ce résultat a confirmé que le port de connexion était accessible.

## 4. Problème d'authentification

Lors de la connexion, Windows proposait automatiquement le compte Microsoft utilisé sur l'ordinateur Windows 11. L'authentification ne fonctionnait donc pas avec le compte attendu.

## Solution apportée :

- Sélection de « Autres choix ».

- Sélection de « Utiliser un autre compte ».

- Saisie du compte local administrateur du serveur : .\Administrateur.

- Utilisation du mot de passe défini sur Windows Server 2025.

## Résultat final

Connexion Bureau à distance réussie depuis Windows 11 vers Windows Server 2025 sous VirtualBox.

Cette expérience m'a permis de pratiquer la configuration réseau NAT, la redirection de ports, l'administration du pare-feu Windows et le dépannage d'une connexion RDP.

## Suite du projet
- Active Directory
- DNS
- Utilisateurs et groupes
- GPO
- Scripts PowerShell
