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


