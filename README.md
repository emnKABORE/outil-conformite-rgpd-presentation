# Conformité RGPD : présentation de l'outil

Outil de bureau pour piloter la conformité RGPD d'un organisme : analyses d'impact (AIPD/PIA), registre des traitements, sous-traitants, demandes de droits, violations de données, échéances et dossier d'audit.

> Ce dépôt est une **présentation** : il contient la description de l'outil et des captures d'écran, mais pas le code source. Toutes les données visibles sont **fictives** (entreprise imaginaire « Aurelia Services à la Personne »). Projet de Emery Kaboré, juriste RGPD.

[English summary below](#english-summary)

## Problème résolu et public visé

Un DPO, un juriste ou un référent conformité d'une petite ou moyenne structure gère souvent son registre dans un classeur Excel, ses AIPD dans un outil à part, et suit les droits des personnes, les violations et les sous-traitants dans des tableaux séparés. Les échéances (réponse sous un mois, notification sous 72 heures, révision des AIPD) se perdent.

Cet outil rassemble ces sujets dans une seule interface, relie les modules entre eux (un traitement renvoie à sa fiche, son AIPD, ses sous-traitants, ses demandes de droits et ses violations) et signale ce qui reste à faire.

Public visé : DPO, juristes et référents RGPD travaillant seuls ou en petite équipe.

## Choix de conception

- **Données sur place** : stockage local, aucun appel réseau vers l'extérieur, aucun prestataire tiers.
- **Un seul outil** au lieu de classeurs et de documents dispersés.
- **Sauvegarde** : export et restauration au format JSON, sauvegarde automatique toutes les cinq minutes dans l'application de bureau.
- **Technique** : React, TypeScript, Vite, Electron, persistance IndexedDB. Application de bureau utilisée sous Windows.

## Fonctionnalités

| Module | Ce que fait l'outil |
|---|---|
| Plan de conformité | Tableau de bord en cinq étapes (cartographier, identifier, réaliser, valider, suivre) avec les alertes à traiter |
| AIPD / PIA | Éditeur en cinq étapes : contexte, principes fondamentaux, mesures, risques (accès illégitime, modification non désirée, disparition), validation. Neuf critères de déclenchement, avis du DPO, avis des personnes concernées, décision, plan d'actions, révision périodique (12, 24 ou 36 mois), historique des versions avec comparaison, annulation et rétablissement, rapport PDF |
| Registre des traitements | Lecture d'un classeur Excel de registre, fiches détaillées, indicateurs de complétude, liste des traitements à compléter, synthèse. Dans l'application de bureau : modification des fiches, création et suppression de traitements directement dans le classeur, avec copie de sécurité datée avant chaque écriture |
| Sous-traitants | Lecture d'un classeur de registre des sous-traitants, indicateurs (contrat en place, clauses RGPD, date de fin, AIPD nécessaire et validée, incidents, dernière mise à jour) |
| Demandes de droits | Registre des demandes (accès, rectification, effacement, limitation, portabilité, opposition, décision automatisée), échéance calculée à un mois, prolongeable de deux mois, courriers types (accusé de réception, réponse favorable, refus motivé) |
| Violations de données | Registre des violations, compte à rebours de 72 heures pour la notification à la CNIL, niveau de risque, information des personnes, courriers types |
| Courriers et modèles | Courriers préremplis et modifiables, exportables en PDF, en fichier Word ou par copie. Modèles : information des personnes, avenant de sous-traitance |
| Échéances et alertes | Vue unique des échéances (droits, violations, révisions d'AIPD, contrats), export au format calendrier (.ics), brouillon de courriel |
| Contrôles de cohérence | Détection d'informations manquantes ou incohérentes dans le registre (base légale, finalité, durée de conservation, destinataires, AIPD requise non réalisée, etc.) |
| Dossier d'audit | Un PDF de synthèse à présenter en cas de contrôle (registre, AIPD, sous-traitants, violations, droits) sans données personnelles des demandeurs |
| Autres | Recherche globale, pièces jointes sur les dossiers, journal de traçabilité (export CSV), aide contextuelle, import des AIPD de l'ancien logiciel PIA de la CNIL |

### Ce que l'outil ne fait pas

- Aucune fonction d'intelligence artificielle.
- Aucun profil utilisateur, aucun mot de passe, aucun chiffrement des données au repos : l'outil est conçu pour un seul utilisateur sur un poste ou une session protégés.
- Pas de tests automatisés à ce jour.
- Pas de synchronisation, pas de version en ligne, pas de travail à plusieurs.

## Base juridique couverte

| Article du RGPD | Traitement dans l'outil |
|---|---|
| Art. 5.2 (responsabilité) | Journal de traçabilité des actions |
| Art. 6 et 9 | Rappels dans l'aide contextuelle et contrôle de cohérence sur la base légale |
| Art. 12 | Délai de réponse d'un mois, prolongation de deux mois, courriers de réponse |
| Art. 13 | Modèle de courrier d'information des personnes |
| Art. 15 à 22 | Typologie des demandes de droits et suivi |
| Art. 28 | Suivi des contrats de sous-traitance, indicateurs, modèle d'avenant |
| Art. 30 | Lecture, contrôle et modification du registre des traitements |
| Art. 33 et 34 | Registre des violations, délai de 72 heures, courriers de notification et d'information |
| Art. 35 | AIPD selon la méthode de la CNIL |

Non couverts : articles 25 (protection des données dès la conception), 36 (consultation préalable de la CNIL), 37 à 39 (désignation du DPO) et 44 à 49 (transferts hors UE).

## Captures d'écran (données fictives)

| | |
|---|---|
| ![Plan de conformité](docs/captures/plan-de-conformite.png) | ![Éditeur d'AIPD](docs/captures/pia-editeur.png) |
| ![Registre des traitements](docs/captures/registre.png) | ![Sous-traitants](docs/captures/sous-traitants.png) |
| ![Violations](docs/captures/violations.png) | ![Demandes de droits](docs/captures/droits.png) |
| ![Échéances](docs/captures/echeances.png) | ![Dossier d'audit](docs/captures/audit.png) |

## Limites connues et pistes d'évolution

- Un seul utilisateur, sans authentification ni chiffrement des données au repos.
- Les modèles de courriers sont des trames : ils doivent être relus et validés juridiquement avant tout envoi.
- Format de registre lié à un modèle d'organisme précis.
- Pistes : tests automatisés, import d'un registre au format générique, profils et validation à plusieurs, chiffrement local des données, couverture des articles 25 et 36.

Cet outil aide à organiser le suivi de conformité ; il ne remplace ni l'analyse juridique ni l'avis d'un DPO.

## Origine et crédits

- **Ce qui vient de la CNIL** : la méthode d'analyse d'impact (critères, étapes, principes fondamentaux, trois risques) et le format d'export des AIPD de l'ancien logiciel PIA, que l'outil sait importer. Le logiciel PIA de la CNIL (https://github.com/LINCnil/pia) est publié sous licence GPL-3.0.
- **Ce qui a été ajouté** : l'application elle-même (réécriture en React et TypeScript), le registre des traitements et des sous-traitants, les droits des personnes, les violations, les échéances, les courriers, les contrôles de cohérence, le dossier d'audit, la recherche, les versions et l'application de bureau.

## Code source

Le code source n'est pas publié dans ce dépôt. Une démonstration de l'outil est possible sur demande.

## Contact

Emery Kaboré, juriste RGPD.

---

## English summary

**Conformité RGPD** is a desktop tool (React, TypeScript, Electron) that helps a DPO or compliance officer of a small organisation manage GDPR compliance in one place: DPIA editor following the French CNIL method, record of processing activities (read from and written to an Excel workbook in the desktop app), processors, data subject requests (one-month deadline), personal data breaches (72-hour countdown), deadlines with calendar export, letter templates and an audit PDF.

- This repository is a presentation only (description and screenshots). The source code is not published. A demo is available on request.
- Single user, local storage only, no network calls, no AI features, no automated tests yet.
- All data shown is fictitious (imaginary company).
- GDPR articles actually handled: 5(2), 12, 13, 15 to 22, 28, 30, 33, 34, 35 (DPIA method). Not covered: 25, 36, 37 to 39, 44 to 49.
- Built on the method of the French CNIL PIA software (GPL-3.0), as an independent rewrite.
