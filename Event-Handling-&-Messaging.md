## Event system in general
Was sind Events, was sind Subscriber, wie ist das alles grob aufgebaut, um einen überblick zu bekommen

## List of all events
|Name|Triggered When|
|--- | --------- |
|`update tree` | When a tree's data is modified by a user or automated system |
|`create tree` | When a new tree is added to the database manually or via an import |
|`delete tree` | When a tree is deleted due to removal, errors, or other administrative actions |
|`update tree cluster` | When a tree cluster's data is modified by a user or automated system |
|`receive sensor data` | When new sensor data is received from an IoT device |
|`update watering plan` | When a watering plan is modified by a user or automated system |

## How to create new events?
1. neuen `EventType` hinzufügen
2. neues event struct erstellen, welches das struct `BasicEvent` erweitert und mit benötigten attributen (prev/new/...)
3. Subscriber struct erstellen, welches das interface `Subscriber` implementiert. Hier wird entschieden, welche Methode aufgerufen werden soll



```go
type EventUpdateTree struct {
  BasicEvent
  Prev         *Tree
  New          *Tree
  PrevOfSensor *Tree
}

type UpdateTreeSubscriber struct {
  tcs service.TreeClusterService
}

func NewUpdateTreeSubscriber(tcs service.TreeClusterService) *UpdateTreeSubscriber {
  return &UpdateTreeSubscriber{
    tcs: tcs,
  }
}

func (s *UpdateTreeSubscriber) EventType() entities.EventType {
  return entities.EventTypeUpdateTree
}

func (s *UpdateTreeSubscriber) HandleEvent(ctx context.Context, e entities.Event) error {
  event := e.(entities.EventUpdateTree)
  return s.tcs.HandleUpdateTree(ctx, &event)
}
```

## How to listen to an event?
über subscriber kann auf events gehört werden.

Wie starte ich einen subscriber und Co.

```go
subscribers := []worker.Subscriber{
	subscriber.NewUpdateTreeSubscriber(services.TreeClusterService),
	subscriber.NewCreateTreeSubscriber(services.TreeClusterService),
	subscriber.NewDeleteTreeSubscriber(services.TreeClusterService),
	subscriber.NewSensorDataSubscriber(services.TreeClusterService, services.TreeService),
	subscriber.NewUpdateWateringPlanSubscriber(services.TreeClusterService),
}

for _, sub := range subscribers {
	wg.Add(1)
	go func(sub worker.Subscriber) {
		defer wg.Done()
		if err := em.RunSubscription(ctx, sub); err != nil {
			slog.Error("stop subscription with err", "eventType", sub.EventType(), "err", err)
		}
	}(sub)
}
```

## Further Informations
Further documentation on the `EventManager` and `Subscriber` can be found here: https://pkg.go.dev/github.com/green-ecolution/green-ecolution-backend/internal/worker
