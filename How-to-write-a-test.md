> Anmerkung: Mir sind die Beispiele zu konkret. Ich hätte mir eher eine Guideline gewünscht, wie man generell Tests in unserem System schreibt, da nicht nur Tests in der Storage/Service oder Server Layer geschrieben werden sollten. 
Mir geht es auch darum z.B. zu wissen, welche Art von Test-Schreibweise genutzt wird, wie die Benennung von Tests ist …
Vielleicht auch zu wissen, wie man sagen kann, welche mock-Dateien erstellt werden sollen, wie diese erstellt werden können etc.

## Introduction
Once you know what to test and have the environment ready, this section shows you how to actually write tests.
It includes one example for each of the three layers.

## Storage Layer
[The test below](https://github.com/green-ecolution/green-ecolution-backend/blob/4a70e4d7b26984d751d75008ded08571ce70b606/internal/storage/postgres/treecluster/create_test.go#L15) ensures that a TreeCluster entity is successfully created with the name "test". It verifies that no errors occur during creation, the resulting object is not nil, and its fields are correctly initialized. Key assertions include checking the name, generated ID, timestamps (CreatedAt, UpdatedAt), and default values for other fields such as address, description, moisture level, coordinates, watering status, soil condition, and archive status.

```go
t.Run("should create tree cluster with name", func(t *testing.T) {
   // given
   suite.ResetDB(t)
   suite.InsertSeed(t, "internal/storage/postgres/seed/test/treecluster")
   r := NewTreeClusterRepository(suite.Store, mappers)
   createFn := func(tc *entities.TreeCluster, _ storage.TreeClusterRepository) (bool, error) {
	tc.Name = "test"
	return true, nil
   }

   // when
   got, err := r.Create(context.Background(), createFn)

   // then
   assert.NoError(t, err)
   assert.NotNil(t, got)
   assert.Equal(t, "test", got.Name)
   assert.NotZero(t, got.ID)
   assert.WithinDuration(t, got.CreatedAt, time.Now(), time.Second)
   assert.WithinDuration(t, got.UpdatedAt, time.Now(), time.Second)
   assert.Nil(t, got.Region)
   assert.Empty(t, got.Trees)
   assert.Equal(t, "", got.Address)
   assert.Equal(t, "", got.Description)
   assert.Equal(t, 0.0, got.MoistureLevel)
   assert.Nil(t, got.Latitude)
   assert.Nil(t, got.Longitude)
   assert.Equal(t, entities.WateringStatusUnknown, got.WateringStatus)
   assert.Equal(t, entities.TreeSoilConditionUnknown, got.SoilCondition)
   assert.False(t, got.Archived)
   assert.Nil(t, got.LastWatered)
})
```

## Service Layer
[This test](https://github.com/green-ecolution/green-ecolution-backend/blob/4a70e4d7b26984d751d75008ded08571ce70b606/internal/service/domain/evaluation/evaluation_test.go#L72) checks what happens when there's a problem getting the number of tree clusters. It sets up fake (mock) data sources and makes the cluster repository return an error on purpose. Then it runs the GetEvaluation function and makes sure:

* An error is returned.
* All numbers in the result (like sensor count, tree count, etc.) are zero.
* Lists like vehicles and regions are empty.

This makes sure the system handles errors properly and doesn’t return random or incorrect data.

```go
t.Run("should return error when getting cluster count fails", func(t *testing.T) {
   wateringPlanRepo := storageMock.NewMockWateringPlanRepository(t)
   clusterRepo := storageMock.NewMockTreeClusterRepository(t)
   treeRepo := storageMock.NewMockTreeRepository(t)
   sensorRepo := storageMock.NewMockSensorRepository(t)
   vehicleRepo := storageMock.NewMockVehicleRepository(t)

   svc := evaluation.NewEvaluationService(clusterRepo, treeRepo, sensorRepo, wateringPlanRepo, vehicleRepo)

   clusterRepo.EXPECT().GetCount(context.Background(), entities.TreeClusterQuery{}).Return(int64(0), errors.New("internal error"))
   evaluation, err := svc.GetEvaluation(context.Background())

   assert.Error(t, err)
   assert.Equal(t, int64(0), evaluation.SensorCount)
   assert.Equal(t, int64(0), evaluation.TreeClusterCount)
   assert.Equal(t, int64(0), evaluation.TreeCount)
   assert.Equal(t, int64(0), evaluation.WateringPlanCount)
   assert.Equal(t, int64(0), evaluation.TotalWaterConsumption)
   assert.Equal(t, int64(0), evaluation.UserWateringPlanCount)
   assert.Empty(t, evaluation.VehicleEvaluation)
   assert.Empty(t, evaluation.RegionEvaluation)
})
```

## Server Layer
[This test](https://github.com/green-ecolution/green-ecolution-backend/blob/4a70e4d7b26984d751d75008ded08571ce70b606/internal/server/http/middleware_test.go#L17) checks that the health check endpoint works correctly. It sets up a simple app with a health check route, sends a GET request to /health, and makes sure:

* There’s no error in the request.
* The response status code is 200 OK.

This confirms the app is running and healthy.

```go
t.Run("should return status 200 for health check", func(t *testing.T) {
   app := fiber.New()
   app.Use(middleware.HealthCheck(nil))

   req := httptest.NewRequest("GET", "/health", nil)
   resp, err := app.Test(req, -1)
   if err != nil {
  	t.Fatalf("Request failed: %v", err)
   }
   if resp != nil {
	defer resp.Body.Close()
   }

   assert.Nil(t, err)
   assert.Equal(t, http.StatusOK, resp.StatusCode, "Health check should return status 200")
})
```