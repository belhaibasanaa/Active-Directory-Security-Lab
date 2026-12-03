# Active Directory Security Lab

## Présentation du projet

Ce projet consiste à construire un laboratoire Active Directory afin de comprendre concrètement comment une infrastructure d'entreprise peut être attaquée et, surtout, comment la sécuriser.

L'objectif est de mettre en place un environnement Windows Server et Windows 11, d'appliquer des mesures de durcissement, puis de simuler des attaques Kerberos depuis Kali Linux afin d'analyser les résultats et de vérifier l'efficacité des contre-mesures.

## 1. Environnement du laboratoire

| Machine | Rôle | Adresse IP |
|---|---|---|
| DC01 | Contrôleur de domaine | 192.168.70.130 |
| Windows 11 | Machine cliente | 192.168.70.131 |
| Kali Linux | Machine de test de sécurité | 192.168.70.133 |

- Domaine Active Directory : `corp.lab`
- Environnement virtualisé avec VMware.

## 2. Mise en place et sécurisation d'Active Directory

La première étape consiste à déployer le domaine Active Directory et à organiser les comptes et les ordinateurs dans une structure adaptée.

Les mesures de sécurité appliquées comprennent :

- Organisation de la structure Active Directory.
- Désactivation du protocole SMBv1.
- Configuration et application d'une stratégie de groupe dédiée à Windows LAPS.
- Configuration de la sauvegarde des mots de passe administrateur locaux dans Active Directory.
- Vérification du schéma Active Directory et des autorisations nécessaires.
- Mise en place de politiques de sécurité et de mécanismes d'audit.

### Captures d'écran

![Structure Active Directory](Screenshots-AD/01-structure-active-directory.PNG)

![Désactivation de SMBv1](Screenshots-AD/02-smbv1-disabled.PNG)

**Configuration de la stratégie Windows LAPS**

![Liaison de la GPO LAPS](Screenshots-AD/03-1-gpo-laps-link.PNG)

![Configuration de la GPO LAPS](Screenshots-AD/03-2-gpo-laps-link.PNG)

![Paramètres du mot de passe LAPS](Screenshots-AD/03-3-gpo-laps-password-settings.PNG)

![Schéma LAPS et permissions](Screenshots-AD/04-laps-schema-et-permissions.PNG)

![Sauvegarde du mot de passe LAPS](Screenshots-AD/05-laps-password-backup.PNG)

## 3. Simulation de l'attaque Kerberoasting

Kerberoasting est une technique qui consiste à demander des tickets de service Kerberos (TGS) associés à des comptes possédant un Service Principal Name (SPN), puis à tenter de retrouver leur mot de passe hors ligne.

Les étapes réalisées :

1. Identification des comptes associés à des SPN.
2. Extraction d'un ticket de service Kerberos depuis Kali Linux.
3. Utilisation de Hashcat pour tenter de retrouver le mot de passe.
4. Analyse du résultat de l'attaque.

### Résultats

L'extraction du ticket TGS a réussi. Cependant, le test de cassage hors ligne avec Hashcat et la liste RockYou n'a pas permis de retrouver le mot de passe.

![Détection du SPN](Screenshots-AD/06-kerberoasting-spn-detection.PNG)

![Extraction du ticket TGS](Screenshots-AD/07-kerberoasting-tgs-extraction.PNG)

![Résultat Hashcat Kerberoasting](Screenshots-AD/08-hashcat-kerberoasting-result.PNG)

## 4. Simulation de l'attaque AS-REP Roasting

AS-REP Roasting cible les comptes Active Directory pour lesquels la pré-authentification Kerberos n'est pas exigée.

Dans le laboratoire, un compte de test a été temporairement configuré avec cette option afin de comprendre le fonctionnement de cette attaque.

Les étapes réalisées :

1. Vérification de la configuration de la pré-authentification Kerberos.
2. Activation temporaire de la vulnérabilité sur un compte de test.
3. Extraction d'une réponse AS-REP depuis Kali Linux.
4. Tentative de cassage hors ligne avec Hashcat.
5. Réactivation de la pré-authentification.
6. Vérification du blocage de l'attaque.

### Résultats

L'extraction AS-REP a réussi lorsque la pré-authentification était désactivée sur le compte de test.

Le test Hashcat avec la liste RockYou n'a pas permis de retrouver le mot de passe.

Après réactivation de la pré-authentification, une nouvelle tentative depuis Kali Linux a confirmé que le compte n'était plus vulnérable à cette technique.

![Extraction AS-REP](Screenshots-AD/09-asrep-roasting-hash.PNG)

![Vérification de la vulnérabilité AS-REP](Screenshots-AD/10-Vulnérabilité%20AS-REP.PNG)

![Résultat Hashcat AS-REP](Screenshots-AD/11-hashcat-asrep-result.PNG)

## 5. Mise en place de la contre-mesure

La principale contre-mesure appliquée consiste à réactiver la pré-authentification Kerberos pour le compte de test.

Cette configuration empêche l'extraction d'une réponse AS-REP exploitable par la technique testée.

La vérification depuis Kali Linux confirme que le compte ne possède plus l'indicateur `UF_DONT_REQUIRE_PREAUTH`.

![Réactivation de la pré-authentification](Screenshots-AD/12-1-Réactivation%20Pre-Authentication.PNG)

![Vérification du blocage AS-REP](Screenshots-AD/12-2-verification-blocage-asrep.PNG)

## 6. Analyse des événements de sécurité

Les journaux Windows ont également été examinés afin d'identifier les événements liés à l'authentification Kerberos.

Une attention particulière a été portée aux événements suivants :

- **4768** : demande d'un ticket d'authentification Kerberos (TGT).
- **4771** : échec de la pré-authentification Kerberos.

Cette analyse permet de mieux comprendre l'importance de la surveillance des événements de sécurité dans un environnement Active Directory.

![Journaux Event Viewer](Screenshots-AD/13-event-viewer-logs.PNG)

## 7. Bilan du projet

Ce laboratoire m'a permis de mettre en pratique plusieurs notions essentielles de la cybersécurité des environnements Windows :

- Déploiement et administration d'un domaine Active Directory.
- Durcissement de la configuration avec Windows LAPS.
- Désactivation d'un protocole ancien et non sécurisé : SMBv1.
- Compréhension du fonctionnement de Kerberos.
- Simulation des attaques Kerberoasting et AS-REP Roasting.
- Utilisation de Kali Linux et Hashcat pour les tests de sécurité.
- Analyse des journaux Windows et vérification des contre-mesures.

Les tests ont montré que l'extraction de tickets ou de réponses Kerberos peut être possible lorsque certaines configurations sont faibles. En revanche, les tentatives de cassage effectuées avec RockYou n'ont pas permis de retrouver les mots de passe testés.

**Conclusion :** ce projet m'a permis de comprendre l'importance du durcissement d'Active Directory, de la gestion des comptes de service, de la pré-authentification Kerberos et de la surveillance des événements de sécurité.

---

*Projet réalisé dans un environnement de laboratoire à des fins pédagogiques et de formation en cybersécurité.*
