## 12 mei 2025

- Gebruikersinfo (minimaal) opslaan in eigen database van access
- Rol in invite is niet hetzelfde als een rol in access
  - In de config van access wordt opgenomen wat de manage-id van de access applicatie is, voor de communicatie met de invite API
  - In access worden bij het aanmaken van een organisatie meerdere rollen aangemaakt in invite
  - de eerste gebruiker van een org wordt zowel manager als gast
  - Deze rollen hebben in Access een betekenis, bijvoorbeeld Beheerder van organisatie A, Lid van organisatie A
  - Bij het aanmaken de juiste deeplink naar de org
- Invite krijgt een api-only functie om toegang te vragen voor een rol
  - De managers van de rol krijgen een mail om dit goed te keuren (in invite)
  - na goedkeuren krijgt de gebruiker een mail (naar invite), en de deeplink naar de org
- Bij het aanmaken van een applicatie in Access, maken we ook een rol in invite aan, onder de access applicatie
- SCV vanuit CRM (te herkennen aan entitlements) is direct de eigenaar van de org
  - Op dat moment wordt de org aangemaakt in access als deze nog niet bestaat
  - Inclusief invite rollen, en de lidmaatschappen daarvan
- De rol/rechten op het beheren van een applicatie in access staan in invite onder de access-applicatie
  - Niet te verwarren met rollen in de applicatie, voor bijvoorbeeld PDP
- Informatieprofielen worden in json-config. Bij het ophalen uit manage bij latere weergaven proberen we dit terug te leiden




