Das Projekt verfolgt eine Clean Architecture Strategie mit der Aufteilung in verschiedene Layer. Dabei hat jede Schicht eine eigene Repräsentation von Entities.

## Server Layer
Der Server Layer ist für jegliche Kommunikation zuständig, wie z.B. Api oder Mqtt. Die Server werden einzeln aufgeteilt, so dass diese nur für sich zuständig sind (`http` weiß nichts von `mqtt` und umgekehrt). Dieser Layer besitzt seine eigene Entitäten, welche mit dem Präfix `...Response` gekennzeichnet sind.

## Service Layer
Der Service Layer beinhaltet die gesamte Domain Logik. Es kennt nur die Entitäten aus der eigenen Domain. 

## Storage Layer
Der Storage Layer ist für jegliche Art des Datenzugriffes und die Datenspeicherung zuständig ist. Die Entitäten werden mit den Präfix `...Entity` benannt.
