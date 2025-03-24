## Introduction
Once you know what to test and have the environment ready, this section shows you how to actually write tests.
It includes one example for each of the three layers.

## Storage Layer
```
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
```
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
```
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