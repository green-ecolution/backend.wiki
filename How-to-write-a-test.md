>**Anmerkung**: Ich habe es so verstanden, dass die Wiki-Seiten ein bisschen unabhängig voneinander sein sollen. Deshalb fehlt hier auf jeden Fall eine Einleitung für die Leser:innen, um das Thema besser einzuordnen.

>**Anmerkung:** Wo genau soll ich das im Backend umsetzen? Bitte etwas konkreter angeben, auf welchen Teil oder Layers sich das bezieht.

>**Anmerkung:** Am besten nimmst du ein konkretes Beispiel aus dem Backend und zeigst daran, wie wir genau testen – also welche Struktur, welche Hilfsmethoden, und was typisch für unsere Testfälle ist.

 

1. Reset the test DB before each test:
```
suite.ResetDB(t)
```
2. Seed necessary data for the test scenario:
```
suite.InsertSeed(t, "path/to/seed")
```
3. Create the repository under test:
```
r := NewTreeClusterRepository(suite.Store, mappers)
```
4. Define the test input (often via a `createFn`):
```
createFn := func(tc *entities.TreeCluster, _ storage.TreeClusterRepository) (bool, error) {
    tc.Name = "example"
    return true, nil
}
```
5. Call the method and capture the result:
```
result, err := r.Create(context.Background(), createFn)
```
6. Make assertions using testify:
```
assert.NoError(t, err)
assert.NotNil(t, result)
assert.Equal(t, "example", result.Name)
```
7. Test error cases by adjusting createFn, using canceled contexts, invalid data, etc.