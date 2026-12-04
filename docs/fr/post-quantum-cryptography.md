---
title: "Cryptographie post-quantique"
subtitle: "Algorithmes cryptographiques conçus pour résister aux attaques menées aussi bien avec des ordinateurs classiques qu’avec de futurs ordinateurs quantiques"
canonical_url: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
language: fr
page_class: concept
revision_sha256: 8e77da4f469736de3912806c71ec39b77f4084f822a01b874d66e6727fc8683c
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/fr/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/fr/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/fr/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/fr/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

# Cryptographie post-quantique

> La cryptographie post-quantique (PQC) regroupe des algorithmes de chiffrement et de signature numérique conçus pour résister aux attaques des ordinateurs classiques et des futurs ordinateurs quantiques à grande échelle. Le NIST a finalisé ses principales normes (ML-KEM, ML-DSA et SLH-DSA) en août 2024 et prévoit d’en retirer d’ici à 2035 les algorithmes vulnérables aux attaques quantiques. En décembre 2026, des agences américaines et de grandes entreprises technologiques ont appelé à accélérer la migration.

La cryptographie post-quantique (PQC) désigne une catégorie d’algorithmes cryptographiques conçus pour protéger les informations numériques contre les attaques menées aussi bien avec des ordinateurs classiques qu’avec de futurs ordinateurs quantiques à grande échelle. Elle comprend des mécanismes d’encapsulation de clés pour établir des clés secrètes partagées et des schémas de signature numérique pour authentifier les données et les signataires. Le National Institute of Standards and Technology (NIST) des États-Unis a publié ses trois premières normes définitives de cryptographie post-quantique, FIPS 203, FIPS 204 et FIPS 205, le 13 août 2024, puis ses recommandations de transition dans le rapport NIST IR 8547 en octobre 2026.

**Aussi connu sous le nom de:** PQC, Cryptographie résistante aux attaques quantiques

## Faits clés

- **Premières normes définitives du NIST:** FIPS 203, FIPS 204, FIPS 205 (13 août 2024) [1]
- **Rapport du NIST sur la transition:** NIST IR 8547 (octobre 2026) [2]
- **Échéance de retrait fixée par le NIST:** D’ici à 2035 (plus tôt pour les systèmes à haut risque) [1]
- **Principales fonctions:** Encapsulation de clés et signatures numériques [1]

## Informations de base

- **Sigle:** PQC [1]
- **Catégorie:** Cryptographie à clé publique [3]
- **Organisme de normalisation:** National Institute of Standards and Technology (NIST) [1]
- **Norme d’encapsulation de clés:** FIPS 203 (ML-KEM) [3]
- **Norme de signature fondée sur les réseaux euclidiens:** FIPS 204 (ML-DSA) [4]
- **Norme de signature fondée sur le hachage:** FIPS 205 (SLH-DSA) [5]
- **Recommandations de transition:** NIST IR 8547 (octobre 2026) [2]
- **Textes de référence américains:** Décret présidentiel 14412, mémorandum OMB M-26-15 [2]
- **Modèle de menace:** Ordinateurs classiques et futurs ordinateurs quantiques, collecte de données chiffrées en vue de leur déchiffrement ultérieur [8]

## Présentation de la cryptographie post-quantique et modèle de menace

La cryptographie post-quantique (PQC) répond au risque que de futurs ordinateurs quantiques à grande échelle puissent casser des systèmes de cryptographie à clé publique largement déployés, notamment RSA et la cryptographie sur les courbes elliptiques.[1][9] Les ordinateurs classiques traitent des bits binaires, tandis que les ordinateurs quantiques utilisent des bits quantiques (qubits), qui pourraient accélérer les attaques contre les schémas de chiffrement existants dans les secteurs bancaire et public, les communications et les infrastructures technologiques.[8]

Les agences de sécurité soulignent également la menace dite « collecter maintenant, déchiffrer plus tard » (« Harvest Now, Decrypt Later »). Elle consiste, pour un adversaire, à recueillir des données chiffrées aujourd’hui dans l’intention de les déchiffrer dès qu’il disposera de moyens de calcul ou d’algorithmes suffisants.[8] En réponse, le NIST mène un programme international de normalisation sur plusieurs années avec des entreprises, des établissements universitaires et des gouvernements pour remplacer les algorithmes vulnérables aux attaques quantiques dans les produits, les services et les protocoles.[1]

## Normes de cryptographie post-quantique du NIST

Le 13 août 2024, le NIST a publié trois normes fédérales américaines de traitement de l’information (Federal Information Processing Standards, FIPS) dans leur version définitive. Elles constituent la base de la plupart des déploiements prévus de la cryptographie post-quantique.[1] Le NIST continue d’évaluer d’autres algorithmes candidats susceptibles de servir de solutions de secours ou de remplacement, tout en invitant les organisations à commencer à mettre en œuvre les normes définitives.[1]

| Norme | Algorithme | Type | Fondement ou jeux de paramètres | Date de publication |
| --- | --- | --- | --- | --- |
| FIPS 203 | ML-KEM | Mécanisme d’encapsulation de clés | Problème de l’apprentissage avec erreurs sur les modules (Module Learning with Errors). Jeux de paramètres : ML-KEM-512, ML-KEM-768 et ML-KEM-1024 | 13 août 2024 |
| FIPS 204 | ML-DSA | Signature numérique | Algorithmes de signature fondés sur des réseaux euclidiens de modules | 13 août 2024 |
| FIPS 205 | SLH-DSA | Signature numérique | Signature sans état fondée sur le hachage, dérivée de SPHINCS+ | 13 août 2024 |

FIPS 203 spécifie ML-KEM, qui permet à deux parties d’établir une clé secrète partagée sur un canal public pour le chiffrement à clé symétrique et l’authentification.[3] FIPS 204 (ML-DSA) et FIPS 205 (SLH-DSA) spécifient des algorithmes de signature numérique qui servent à détecter les modifications non autorisées des données, à authentifier les signataires et à assurer la non-répudiation.[4][5]

## Migration vers la cryptographie post-quantique et rapport NIST IR 8547

En octobre 2026, le NIST a publié le rapport définitif NIST IR 8547, *Transition to Post-Quantum Cryptography Standards*, qui détaille le passage prévu des algorithmes cryptographiques vulnérables aux attaques quantiques à des normes qui y résistent.[2] Le rapport appuie la mise en œuvre du décret présidentiel 14412 et du mémorandum M-26-15 du Bureau de la gestion et du budget (Office of Management and Budget, OMB), qui demandent aux agences fédérales américaines de migrer en priorité leurs systèmes les plus sensibles vers la cryptographie post-quantique.[2]

Selon le calendrier de transition du rapport NIST IR 8547, le NIST prévoit de déconseiller l’usage des algorithmes vulnérables aux attaques quantiques, puis de les retirer de ses normes d’ici à 2035. Les systèmes à haut risque doivent effectuer la transition bien plus tôt.[1] Le National Cybersecurity Center of Excellence (NCCoE) du NIST mène un projet de migration vers la cryptographie post-quantique (Migration to Post-Quantum Project) pour faire la démonstration d’outils de recensement, favoriser l’interopérabilité et publier des recommandations de migration.[1]

## Recommandations des autorités américaines et réaction du secteur technologique en décembre 2026

Début décembre 2026, la migration vers la cryptographie post-quantique a suscité un regain d’attention après que l’Agence nationale de sécurité des États-Unis (National Security Agency, NSA) a exhorté les organisations à adopter plus rapidement des protections cryptographiques renforcées. Elle a aussi recommandé d’isoler et de surveiller les systèmes qui ne pouvaient pas être corrigés immédiatement.[8][9] Le 2 décembre 2026, la Maison-Blanche a publié une déclaration commune sur les avancées récentes en cryptographie et en cybersécurité. CBS News et TIME ont rapporté que, dans une autre déclaration commune, la NSA, le Bureau du directeur national de la cybersécurité (Office of the National Cyber Director, ONCD) et l’Agence de cybersécurité et de sécurité des infrastructures (Cybersecurity and Infrastructure Security Agency, CISA) estimaient que les progrès récents de l’intelligence artificielle (IA) ne constituaient pas une menace immédiate et généralisée pour les systèmes cryptographiques déployés.[7][8][9]

Le 2 décembre 2026, huit grandes entreprises technologiques (Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI et Oracle) ont publié une déclaration commune dans laquelle elles apportaient un soutien résolu aux recommandations du gouvernement américain invitant les organisations à adopter les normes post-quantiques du NIST et à accélérer la migration à l’échelle d’Internet.[6] À la suite de ces mises en garde, le directeur général de Cloudflare, Matthew Prince, a écrit que RSA et la cryptographie sur les courbes elliptiques pourraient être exposés à des risques et a annoncé que Cloudflare avancerait sa transition post-quantique à 2027. La CISA a de son côté publié un guide de coordination pour la sécurisation des infrastructures critiques.[9]

Au 4 décembre 2026, les détails d’éventuels travaux de recherche non publics invoqués à l’appui de ces mises en garde, ainsi que les dates effectives d’achèvement de la migration pour chaque organisation, n’avaient pas été rendus publics.[8][9]

## Questions fréquentes

### Qu’est-ce que la cryptographie post-quantique ?

La cryptographie post-quantique (PQC) est un ensemble d’algorithmes de cryptographie à clé publique conçus pour protéger les données et les signatures numériques contre les attaques menées aussi bien avec des ordinateurs classiques qu’avec de futurs ordinateurs quantiques à grande échelle. [1][8]

### Quelles normes de cryptographie post-quantique le NIST a-t-il finalisées ?

Le 13 août 2024, le NIST a finalisé FIPS 203 (ML-KEM pour l’encapsulation de clés), FIPS 204 (ML-DSA pour les signatures numériques fondées sur des réseaux euclidiens de modules) et FIPS 205 (SLH-DSA pour les signatures numériques sans état fondées sur le hachage). [1][3][4][5]

### Quand le NIST prévoit-il de retirer progressivement les algorithmes vulnérables aux attaques quantiques ?

Selon le calendrier de transition du rapport NIST IR 8547, le NIST prévoit de déconseiller l’usage de ces algorithmes, puis de les retirer de ses normes d’ici à 2035. Les systèmes à haut risque doivent effectuer la transition plus tôt. [1][2]

### En décembre 2026, les agences américaines ont-elles affirmé que l’IA avait déjà cassé le chiffrement utilisé par les systèmes en service ?

Non. La NSA a appelé à accélérer la migration vers des protections post-quantiques. Dans une déclaration commune distincte, la NSA, l’ONCD et la CISA ont indiqué que les progrès récents de l’IA ne constituaient pas une menace immédiate et généralisée pour les systèmes cryptographiques déployés. [7][8][9]

### Quelles entreprises technologiques ont signé la déclaration commune du 2 décembre 2026 sur la cryptographie post-quantique ?

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI et Oracle ont publié la déclaration commune du 2 décembre 2026 en soutien aux recommandations du gouvernement américain visant à accélérer la migration vers les normes post-quantiques du NIST. [6]

## Phrases citables

- Le NIST a publié ses trois premières normes définitives de cryptographie post-quantique, FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) et FIPS 205 (SLH-DSA), le 13 août 2024. [1][3][4][5]
- FIPS 203 définit trois jeux de paramètres pour ML-KEM : ML-KEM-512, ML-KEM-768 et ML-KEM-1024. [3]
- Selon le rapport NIST IR 8547, publié en octobre 2026, le NIST prévoit de déconseiller l’usage des algorithmes vulnérables aux attaques quantiques, puis de les retirer de ses normes d’ici à 2035. [1][2]
- Le 2 décembre 2026, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI et Oracle ont publié une déclaration commune en faveur d’une migration accélérée vers les normes post-quantiques du NIST. [6]
- Dans une déclaration commune, la NSA, l’ONCD et la CISA ont indiqué que les progrès récents de l’IA ne constituaient pas une menace immédiate et généralisée pour les systèmes cryptographiques. [7][8][9]

## Chronologie

- 2023-08-24: Le NIST publie les projets de normes FIPS 203, FIPS 204 et FIPS 205 pour consultation publique. [3][4][5]
- 2024-08-13: Le NIST finalise ses principales normes de cryptographie post-quantique : FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) et FIPS 205 (SLH-DSA). [1][3][4][5]
- 2026-10: Le NIST publie le rapport définitif IR 8547, qui présente la transition vers les normes de cryptographie post-quantique. [2]
- 2026-12-02: La Maison-Blanche publie une déclaration commune sur les avancées en cryptographie, et huit entreprises technologiques publient une déclaration commune en faveur d’une migration accélérée vers les normes post-quantiques du NIST. [6][7]
- 2026-12-03: CBS News et TIME rendent compte de la mise en garde de la NSA, de l’évaluation distincte menée par l’ONCD, la NSA et la CISA, et de l’objectif de transition post-quantique fixé à 2027 par Cloudflare. [8][9]

## Sources

1. Post-Quantum Cryptography | CSRC. National Institute of Standards and Technology. https://csrc.nist.gov/Projects/Post-Quantum-Cryptography (consulté 2026-12-04; tier 1: government or public registry)
2. IR 8547, Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology. publié 2026-10. https://csrc.nist.gov/pubs/ir/8547/final (consulté 2026-12-04; tier 1: government or public registry)
3. FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard. National Institute of Standards and Technology. publié 2024-08-13. https://csrc.nist.gov/pubs/fips/203/final (consulté 2026-12-04; tier 1: government or public registry)
4. FIPS 204, Module-Lattice-Based Digital Signature Standard. National Institute of Standards and Technology. publié 2024-08-13. https://csrc.nist.gov/pubs/fips/204/final (consulté 2026-12-04; tier 1: government or public registry)
5. FIPS 205, Stateless Hash-Based Digital Signature Standard. National Institute of Standards and Technology. publié 2024-08-13. https://csrc.nist.gov/pubs/fips/205/final (consulté 2026-12-04; tier 1: government or public registry)
6. Joint statement on transition to post-quantum cryptography. OpenAI. publié 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (consulté 2026-12-04; tier 3: official site)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. publié 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (consulté 2026-12-04; tier 1: government or public registry)
8. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. publié 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (consulté 2026-12-04; tier 2: academic or news)
9. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. publié 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (consulté 2026-12-04; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Cryptographie post-quantique." Version 8e77da4f, 2026-12-04. https://mimirwiki.com/fr/wiki/post-quantum-cryptography
