## Trees

### Get
Objekt kann über die ID erreicht werden.

### Create
Folgende schritte müssen beachtet werden:
1. Überprüfen, ob TreeCluster durch `tree_cluster_id` existiert
2. Überprüfen, ob Sensor durch `sensor_id` existiert
3. Adresse (Reverse Geocoding?)

Dazu:
1. Wenn TreeCluster ID enthalten, den Mittelpunkt vom TreeCluster neu berechnen

### Delete
1. Image löschen?
2. Tree löschen

## TreeCluster

### Get
Objekt kann über die ID erreicht werden.

### Create
Folgende schritte müssen beachtet werden:
1. Es muss der Mittelpunkt von der Baumgruppe ermittelt werden. Dazu wird der Schnittpunkt aller enthaltenen Bäume innerhalb der Baumgruppe berechnet
2. Adresse (Reverse Geocoding?)

### Update
1. 

## Sensor

### Get
Objekt kann über die ID erreicht werden.

### Create
Sensor kann erstellt werden

### Update
Sensor kann angepasst werden

### Delete
1. Sensor Daten löschen
