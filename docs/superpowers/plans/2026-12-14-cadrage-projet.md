# Cadrage du projet Blog des Lauréats Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Mettre à jour la note de cadrage du projet avec cinq objectifs SMART et une séparation claire entre In-Scope et Out-of-Scope.

**Architecture:** Ce changement reste limité à un document Markdown existant. Le plan conserve les informations validées du projet, structure les objectifs de manière vérifiable et corrige les contradictions avec le tutoriel en maintenant le périmètre Web.

**Tech Stack:** Markdown.

**Spec:** La demande de mission fournie par l'utilisateur et `docs/cadrage/note-cadrage.md`.

## Global Constraints

- Rédiger le document en français simple.
- Conserver le nom « Blog des Lauréats », l'établissement Solicode Tanger et le formateur ESSARRAJ Fouad.
- Présenter exactement cinq objectifs SMART distincts.
- Inclure consultation, profils lauréats, espace auteur, administration, API Web et tests automatisés dans In-Scope.
- Exclure application mobile native, messagerie instantanée, paiements, abonnement et fonctionnalités IA complexes.
- Indiquer que toute évolution du périmètre doit être validée par le Product Owner.

## Review Focus

- Objectif SMART incomplet ou non mesurable : vérifier que chaque objectif contient une action précise, un indicateur chiffré, une condition réaliste et une échéance ou une étape.
- Périmètre ambigu : vérifier que chaque élément apparaît une seule fois dans In-Scope ou Out-of-Scope.
- Divergence avec le tutoriel : vérifier qu'aucune application mobile native n'est décrite comme incluse.
- Absence de contexte : vérifier que le document explique pourquoi le projet existe et à qui il profite.
- Validation manquante : vérifier que le rôle du formateur/Product Owner reste explicite.

---

### Task 1: Revising the Project Charter

**Files:**
- Modify: `docs/cadrage/note-cadrage.md`
- Test: Review the document manually against the validation checklist below.

**Interfaces:**
- Consumes: `docs/cadrage/note-cadrage.md`, the approved short design, and the mission requirements.
- Produces: a complete and self-contained Markdown project charter that satisfies the livrable criteria.

- [ ] **Step 1: Replace the generic strategic objective with a clear project purpose**

Conserver le contexte existant, mais présenter explicitement que le projet centralise les retours d'expérience professionnels des anciens apprenants pour les rendre consultables par les apprenants actuels et les visiteurs.

- [ ] **Step 2: Replace the SMART section with exactly five numbered objectives**

Préparer une liste de cinq objectifs utilisant tous les éléments SMART :

1. Une consultation responsive dans les trois sprints de réalisation, mesurée par au moins 50 articles de démonstration consultables.
2. Un espace auteur permettant la création, la modification et la soumission d'au moins 10 articles de test avant la fin du sprint 2.
3. Une administration couvrant les utilisateurs, catégories et statuts des articles, validée par au moins 100 % des cas d'acceptation prioritaires.
4. Une API Web documentée couvrant les données nécessaires à la consultation, vérifiée par des tests automatisés avant la mise en production.
5. Une qualité minimale vérifiée par PHPUnit, avec au moins 80 % des parcours prioritaires exécutés par des tests avant la livraison finale.

Adapter les chiffres seulement si une donnée approuvée du projet impose une valeur différente; sinon, utiliser les valeurs ci-dessus.

- [ ] **Step 3: Update the In-Scope section**

Conserver la consultation, la recherche, le filtrage, les profils, l'authentification, l'espace auteur, l'administration, la modération et ajouter une liste explicite pour l'API Web et les tests automatisés.

- [ ] **Step 4: Update the Out-of-Scope section**

Exclure clairement les applications mobiles natives, la messagerie instantanée, les paiements et abonnements, les réseaux sociaux complexes et les recommandations IA.

- [ ] **Step 5: Preserve the parties prenantes, constraints and risks**

Conserver les parties prenantes existantes, les contraintes techniques pertinentes, la protection des données personnelles et les risques actuels. Corriger toute formulation qui suggère qu'une application native fait partie du périmètre.

- [ ] **Step 6: Verify the Markdown deliverable**

Run: `git diff --check -- docs/cadrage/note-cadrage.md`

Expected: no whitespace errors.

Then verify manually:

```text
- context explains the need and audience
- exactly five objectives are present
- every objective contains a specific action, measurable criterion, attainable method, realistic scope and timeline
- In-Scope and Out-of-Scope are mutually exclusive
- API and automated tests are explicitly in scope
- native mobile applications are explicitly excluded
```

- [ ] **Step 7: Review and commit the document**

Run:

```powershell
git --no-pager diff -- docs/cadrage/note-cadrage.md
git --no-pager status --short
git add docs/cadrage/note-cadrage.md
git diff --cached --check
git commit -m "Clarify project framing and scope"
git push origin sprint0
```

Expected: only `docs/cadrage/note-cadrage.md` is committed, the commit succeeds, and `sprint0` is synchronized with `origin/sprint0`.
