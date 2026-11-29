---
title: "1Password"
subtitle: "Gestionnaire de mots de passe chiffré basé à Toronto et service de coffre-fort à double clé"
canonical_url: https://mimirwiki.com/fr/wiki/1password
language: fr
page_class: entity
revision_sha256: 5370d9a3cfbd371f205e61f4b2c399c785151b44391f21d2edda9586eec17875
date_modified: 2026-11-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/1password.md
  txt: https://mimirwiki.com/fr/wiki/1password.txt
  json: https://mimirwiki.com/fr/wiki/1password.json
  jsonld: https://mimirwiki.com/fr/wiki/1password.jsonld
translations:
  en: https://mimirwiki.com/wiki/1password
  ko: https://mimirwiki.com/ko/wiki/1password
  ja: https://mimirwiki.com/ja/wiki/1password
  zh: https://mimirwiki.com/zh/wiki/1password
  es: https://mimirwiki.com/es/wiki/1password
  de: https://mimirwiki.com/de/wiki/1password
  pt: https://mimirwiki.com/pt/wiki/1password
  ru: https://mimirwiki.com/ru/wiki/1password
  it: https://mimirwiki.com/it/wiki/1password
  hi: https://mimirwiki.com/hi/wiki/1password
  ar: https://mimirwiki.com/ar/wiki/1password
---

# 1Password

> 1Password est un gestionnaire de mots de passe à chiffrement à double clé. Suite à une intrusion détectée le 19 novembre 2026 par le biais du compte GitHub compromis d'un employé, 1Password a annoncé le 25 novembre 2026 que les noms, adresses de connexion, identifiants et clés publiques d'un sous-ensemble de clients avaient été copiés, tandis que le contenu chiffré des coffres et les clés de déchiffrement n'ont pas été affectés.

1Password est un service de gestion de mots de passe développé par l'entreprise 1Password, basée à Toronto, qui protège les identifiants stockés grâce à une architecture de chiffrement à double clé combinant le mot de passe du compte de l'utilisateur et une clé secrète de 34 caractères générée sur son appareil. Le 25 novembre 2026, 1Password a annoncé un incident de sécurité touchant son infrastructure serveur (backend), détecté le 19 novembre 2026, au cours duquel un attaquant a copié des métadonnées de compte limitées provenant d'un sous-ensemble de clients, tout en indiquant que les coffres, éléments, mots de passe et clés secrètes des clients n'étaient pas touchés.

**Aussi connu sous le nom de:** Gestionnaire de mots de passe 1Password

## Faits clés

- **Siège social:** Toronto, Canada [4]
- **Architecture de chiffrement:** Modèle à double clé combinant le mot de passe du compte et une clé secrète de 34 caractères créée sur l'appareil [2]
- **Chronologie de l'incident de novembre 2026:** Détecté le 19 novembre 2026; rendu public le 25 novembre 2026 (au 2026-11-26) [4]
- **Impact sur les coffres (déclaration de l'entreprise):** Les données chiffrées des coffres, les éléments, les mots de passe et les clés secrètes n'ont pas été touchés; restez vigilant face aux tentatives d'hameçonnage (au 2026-11-26) [1]

## Informations de base

- **Nom du produit:** 1Password [1]
- **Siège:** Toronto, Canada [4]
- **Modèle de sécurité:** Chiffrement de bout en bout à double clé (mot de passe du compte + clé secrète de 34 caractères) [3]
- **Vecteur d'attaque de novembre 2026:** Compte GitHub professionnel d'un employé compromis, utilisé pour pousser du code malveillant vers l'infrastructure serveur [4]
- **Données concernées:** Métadonnées de compte limitées pour un sous-ensemble de clients (noms, adresses e-mail, identifiants, horodatages, clés publiques, paramètres SRP) [5]
- **Action recommandée pour les utilisateurs:** Aucune mise à jour du compte requise; restez vigilant face aux e-mails d'hameçonnage [1]

## Présentation de 1Password et modèle de chiffrement à double clé

1Password est un gestionnaire de mots de passe exploité par l'entreprise 1Password, basée à Toronto, qui repose sur un modèle de sécurité à double clé : seul l'utilisateur détient les clés nécessaires au déchiffrement des données de son coffre.[2][4] Chaque compte associe un mot de passe choisi par l'utilisateur à une clé secrète unique de 34 caractères, générée sur son appareil et conservée dans son Kit d'urgence (Emergency Kit).[3]

Selon le support de 1Password, l'entreprise ne conserve aucune trace de la clé secrète d'un client et ne peut pas la récupérer ; 1Password ne peut donc pas déchiffrer les éléments stockés dans les coffres de ses clients.[1][3]

## Incident de sécurité lié à l'infrastructure serveur de 1Password en novembre 2026

Le 25 novembre 2026, 1Password a annoncé qu'un attaquant avait obtenu l'accès à certains de ses systèmes serveur et copié une quantité limitée d'informations de compte appartenant à un sous-ensemble de clients.[1] TechCrunch et MacRumors ont rapporté que 1Password avait détecté l'intrusion le 19 novembre 2026, après qu'un attaquant a compromis le compte GitHub professionnel d'un employé et l'a utilisé pour accéder au code source et pousser du code malveillant vers les services serveur.[4][5]

Selon 1Password et MacRumors, les enregistrements copiés comprenaient les noms des clients, les adresses e-mail de connexion, les identifiants de compte et d'utilisateur, les horodatages de création du compte et de dernière connexion, les clés publiques et les paramètres du protocole Secure Remote Password (SRP).[1][5] Au 26 novembre 2026, le nombre total de clients concernés ainsi que les éventuelles conclusions d'un audit tiers indépendant n'ont pas été rendus publics.[1][6]

## Sécurité des coffres, mesures correctives et avertissement contre l'hameçonnage chez 1Password

Dans sa déclaration du 25 novembre 2026, 1Password a indiqué que les données des coffres des clients, les éléments stockés, les mots de passe de compte et les clés secrètes étaient en sécurité et n'avaient pas été touchés, car 1Password n'a pas accès aux mots de passe ni aux clés secrètes de ses clients.[1]

L'entreprise a indiqué avoir mis en place des mesures de confinement, restauré une version saine du service concerné et déclenché la rotation des identifiants internes.[1] 1Password a informé ses clients qu'ils n'avaient rien à modifier dans leurs comptes, tout en les mettant en garde contre les tentatives d'hameçonnage ciblées, telles que les invitations 1Password inattendues ou les e-mails de récupération de compte.[1]

## Périmètre de l'incident de 1Password de novembre 2026 et questions non résolues

1Password a indiqué que seul un sous-ensemble de clients avait vu des métadonnées de compte limitées copiées lors de l'intrusion serveur de novembre 2026, et a précisé que les paramètres SRP (Secure Remote Password) ne peuvent pas être utilisés directement pour accéder à un compte.[1][5] Au 26 novembre 2026, 1Password n'a pas publié le nombre total de comptes clients concernés, et aucun rapport d'audit tiers indépendant n'a été rendu public.[1][6]

## Questions fréquentes

### Les mots de passe ou les éléments des coffres des clients ont-ils été compromis lors de l'incident 1Password de novembre 2026 ?

Le 25 novembre 2026, 1Password a déclaré que les données des coffres, les éléments stockés, les mots de passe de compte et les clés secrètes des clients étaient en sécurité et n'avaient pas été touchés, car 1Password n'a pas accès à ces clés de déchiffrement. [1][4]

### Quelles informations de compte des clients ont été consultées lors de l'incident de novembre 2026 ?

Selon 1Password et MacRumors, les enregistrements copiés pour un sous-ensemble de clients comprenaient les noms, les adresses e-mail de connexion, les identifiants de compte et d'utilisateur, les dates de création et de dernière connexion, les clés publiques et les paramètres du protocole Secure Remote Password (SRP). [1][5]

### Comment l'attaquant a-t-il accédé aux systèmes serveur de 1Password ?

Selon TechCrunch et MacRumors, qui citent la déclaration de 1Password, l'intrusion a été détectée le 19 novembre 2026, après que l'attaquant a compromis le compte GitHub professionnel d'un employé et poussé du code malveillant vers les services serveur. [4][5]

### Les utilisateurs de 1Password doivent-ils changer leur mot de passe principal ?

1Password a indiqué que les utilisateurs n'ont rien à mettre à jour dans leurs comptes 1Password, mais doivent se méfier des e-mails d'hameçonnage se faisant passer pour des invitations 1Password ou des demandes de récupération de compte. [1]

## Phrases citables

- 1Password utilise un modèle de chiffrement à double clé associant le mot de passe du compte de l'utilisateur à une clé secrète de 34 caractères créée sur son appareil, que 1Password ne stocke pas. [2][3]
- Le 25 novembre 2026, 1Password a annoncé un incident serveur détecté le 19 novembre 2026, au cours duquel un attaquant a compromis le compte GitHub professionnel d'un employé et poussé du code malveillant vers les services serveur. [1][4][5]
- 1Password a déclaré que des enregistrements de compte limités pour un sous-ensemble de clients (dont les noms, adresses e-mail de connexion, identifiants, horodatages, clés publiques et paramètres SRP) ont été copiés, tandis que les coffres, éléments, mots de passe et clés secrètes chiffrés n'ont pas été touchés. [1][5]
- 1Password indique avoir procédé à la rotation des identifiants internes et restauré des services sains, et informe ses clients qu'aucune modification de compte n'est requise, tout en les mettant en garde contre les e-mails d'hameçonnage. [1]

## Sources

1. Update on a security incident involving 1Password's backend systems. 1Password Blog. publié 2026-11-25. https://1password.com/blog/update-on-nov-2026-security-incident (consulté 2026-11-26; tier 3: official site)
2. Password Security Manager: Key Principles. 1Password. https://1password.com/security (consulté 2026-11-26; tier 3: official site)
3. About your Secret Key. 1Password Support. https://support.1password.com/secret-key-security/ (consulté 2026-11-26; tier 3: official site)
4. 1Password said hackers broke into its internal systems, but customer passwords are safe. TechCrunch. publié 2026-11-25. https://techcrunch.com/2026/11/25/1password-said-hackers-broke-into-its-internal-systems-but-customer-passwords-are-safe/ (consulté 2026-11-26; tier 2: academic or news)
5. 1Password Security Breach: What Was Accessed and What Wasn't. MacRumors. publié 2026-11-25. https://www.macrumors.com/2026/11/25/1password-security-breach/ (consulté 2026-11-26; tier 2: academic or news)
6. 1Password Hacked, Customer Data and Source Code Stolen in GitHub Account Breach. The Hacker News. publié 2026-11-26. https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html (consulté 2026-11-26; tier 2: academic or news)

## Citer cette page

Mimirwiki. "1Password." Version 5370d9a3, 2026-11-26. https://mimirwiki.com/fr/wiki/1password
