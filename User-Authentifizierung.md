## Konzept
Die Benutzerverwaltung wird nicht von uns implementiert. Wir setzen auf das OpenID Connect Prinzip. Derzeit wird Keycloak verwendet. Durch die Architektur des Backends können auch weitere/andere Provider verwendet werden. Im Folgenden wird der Login Flow vom Frontend zum Backend und zum AuthServer (hier Keycloak) dargestellt.

### Login Flow
![image](https://github.com/user-attachments/assets/51b0601d-6be7-4df2-aa1a-f930daf7560b)