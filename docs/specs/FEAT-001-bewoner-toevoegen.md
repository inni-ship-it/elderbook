# Feature Specification: Bewoner toevoegen

<!--
  TEMPLATE INSTRUCTIONS
  =====================
  This template follows a spec-driven development approach for AI-assisted coding.
  Fill in each section focusing on WHAT the feature does and WHY — not HOW it should
  be implemented. Implementation details belong in the technical plan, not here.

  Usage:
  - One spec per feature or functional slice
  - Store in docs/specs/ and version-control alongside your code
  - Use [NEEDS CLARIFICATION: question] markers for unresolved decisions (max 3)
  - Remove optional sections that don't apply — don't leave them as N/A
  - Reference your arc42 architecture docs where relevant rather than duplicating them

  Workflow: Specify → Plan → Tasks → Implement
  This template covers the "Specify" phase.
-->

## 1. Overview

| Field           | Value                                              |
| --------------- | -------------------------------------------------- |
| Feature ID      | FEAT-001                                           |
| Impact Map ref  | F2.1                                               |
| Status          | Draft                                              |
| Author          | Claude / Boekenvrijwilliger-team                   |
| Created         | 2026-03-14                                         |
| Last updated    | 2026-03-14                                         |
| Epic / Parent   | Epic 2: Bewonerbeheer                              |

### 1.1 Problem Statement

Bewoners van het woonzorgcentrum roteren — er komen regelmatig nieuwe bewoners bij. Voordat een boekenvrijwilliger boeken kan uitlenen aan een nieuwe bewoner, moet deze persoon geregistreerd worden in het systeem met naam, kamernummer en eventuele opmerkingen.

### 1.2 Goal

Een boekenvrijwilliger kan snel en eenvoudig een nieuwe bewoner toevoegen aan het systeem, zodat er direct boeken aan deze bewoner uitgeleend kunnen worden.

### 1.3 Non-Goals

- Bewonersgegevens importeren uit een extern systeem (bijv. zorgadministratie)
- Bewonersprofielen met uitgebreide persoonlijke informatie
- Bewoners zelf toegang geven tot de app

## 2. User Stories

### US-001: Nieuwe bewoner toevoegen

**As a** boekenvrijwilliger,
**I want** een nieuwe bewoner registreren met naam, kamernummer en opmerkingen,
**so that** ik direct boeken aan deze bewoner kan uitlenen.

## 3. Functional Requirements

| ID     | Requirement                                                                                             | Priority | User Story |
| ------ | ------------------------------------------------------------------------------------------------------- | -------- | ---------- |
| FR-001 | Het systeem toont een formulier met velden: voornaam, achternaam, kamernummer, opmerkingen               | Must     | US-001     |
| FR-002 | Het systeem valideert dat voornaam, achternaam en kamernummer ingevuld zijn (opmerkingen is optioneel)   | Must     | US-001     |
| FR-003 | Het systeem slaat de nieuwe bewoner op en toont deze in de bewonerlijst                                  | Must     | US-001     |

## 4. Acceptance Scenarios

### SC-001: Bewoner succesvol toevoegen (FR-001, FR-002, FR-003)

```gherkin
Given de vrijwilliger is ingelogd en bevindt zich op het scherm "Bewoner toevoegen"
When de vrijwilliger voornaam "Jan", achternaam "De Vries", kamernummer "12" invult
  And op "Opslaan" klikt
Then wordt de bewoner "Jan De Vries" aangemaakt in het systeem
  And verschijnt de bewoner in de bewonerlijst
```

### SC-002: Bewoner toevoegen met opmerkingen (FR-001, FR-003)

```gherkin
Given de vrijwilliger is ingelogd en bevindt zich op het scherm "Bewoner toevoegen"
When de vrijwilliger voornaam "Marie", achternaam "Bakker", kamernummer "7" invult
  And bij opmerkingen "Leest graag grote letter boeken" invult
  And op "Opslaan" klikt
Then wordt de bewoner "Marie Bakker" aangemaakt met de opmerking "Leest graag grote letter boeken"
```

### SC-003: Verplichte velden niet ingevuld (FR-002)

```gherkin
Given de vrijwilliger is ingelogd en bevindt zich op het scherm "Bewoner toevoegen"
When de vrijwilliger alleen voornaam "Jan" invult
  And op "Opslaan" klikt
Then wordt er geen bewoner aangemaakt
  And toont het systeem een foutmelding bij de ontbrekende velden achternaam en kamernummer
```

### SC-004: Twee bewoners op dezelfde kamer (FR-001, FR-003)

```gherkin
Given er bestaat al een bewoner "Jan De Vries" op kamer "12"
When de vrijwilliger een nieuwe bewoner "Ans De Vries" op kamer "12" toevoegt
Then wordt de bewoner "Ans De Vries" succesvol aangemaakt op kamer "12"
  And staan beide bewoners in de bewonerlijst
```

## 5. Domain Model

### 5.1 Entities

#### Bewoner (Resident)

Een bewoner van het woonzorgcentrum die boeken leent via de boekenvrijwilligers.

| Attribute    | Type     | Constraints              | Description                                  |
| ------------ | -------- | ------------------------ | -------------------------------------------- |
| id           | UUID     | PK, generated            | Unieke identifier                            |
| voornaam     | string   | required, max 100 chars  | Voornaam van de bewoner                      |
| achternaam   | string   | required, max 100 chars  | Achternaam van de bewoner                    |
| kamernummer  | string   | required, max 10 chars   | Kamernummer in het woonzorgcentrum            |
| opmerkingen  | string   | optional, max 500 chars  | Vrije tekst, bijv. leesvoorkeuren            |
| createdAt    | datetime | generated, immutable     | Aanmaakdatum                                 |

### 5.2 Relationships

De bewoner-entity zal later relaties krijgen met uitleningen (F4.1) en leesgeschiedenis (F5.1), maar die vallen buiten scope van deze feature.

### 5.3 Domain Rules and Invariants

- **Verplichte velden**: Voornaam, achternaam en kamernummer moeten altijd ingevuld zijn.
- **Geen uniciteitsvereiste op kamernummer**: meerdere bewoners kunnen op dezelfde kamer zitten.
- **Speciale tekens in namen**: namen met accenten, koppeltekens en apostrofs (bijv. "François", "Van 't Hof") zijn geldig.

## 6. Non-Functional Requirements

| ID      | Category    | Requirement                                                       |
| ------- | ----------- | ----------------------------------------------------------------- |
| NFR-001 | Autorisatie | Alleen ingelogde boekenvrijwilligers kunnen bewoners toevoegen    |

## 7. Edge Cases and Error Scenarios

| ID   | Scenario                                                          | Expected Behavior                                             |
| ---- | ----------------------------------------------------------------- | ------------------------------------------------------------- |
| EC-1 | Vrijwilliger voert extreem lange naam in (>100 tekens)            | Invoer wordt afgekapt of validatiefout getoond                |
| EC-2 | Vrijwilliger voert speciale tekens in bij naam (accenten, koppeltekens) | Wordt geaccepteerd — namen als "François" en "Van 't Hof" zijn geldig |
| EC-3 | Vrijwilliger is niet ingelogd en probeert bewoner toe te voegen   | Wordt doorgestuurd naar de inlogpagina                        |

## 8. Success Criteria

| ID     | Criterion                                             |
| ------ | ----------------------------------------------------- |
| SC-001 | Alle acceptance scenarios slagen                      |
| SC-002 | Een bewoner toevoegen kost minder dan 30 seconden     |

## 9. Dependencies and Constraints

### 9.1 Dependencies

- **F1.1 Google SSO** — authenticatie moet werken voordat bewoners toegevoegd kunnen worden

### 9.2 Constraints

- De app wordt gebruikt op eigen telefoons van vrijwilligers — het formulier moet mobiel-vriendelijk zijn

## 10. Open Questions

Geen open vragen — alle beslissingen zijn genomen.

---

<!--
  CHECKLIST — Complete before moving to the Plan phase
  ====================================================
  - [x] Problem statement is clear and concise
  - [x] All user stories have acceptance scenarios
  - [x] Each functional requirement traces to a user story
  - [x] Domain model covers all entities mentioned in the requirements
  - [x] Domain rules and invariants are listed
  - [x] Edge cases cover failure modes, not just happy paths
  - [x] Non-functional requirements are specific and measurable
  - [ ] Arc42 references point to the right sections (n.v.t. — geen arc42 docs aanwezig)
  - [x] No more than 3 [NEEDS CLARIFICATION] markers remain (0 markers)
  - [x] Open questions are assigned and have a resolution path (geen open vragen)
-->
