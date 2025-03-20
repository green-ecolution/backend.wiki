The backend employs an event-driven messaging system to manage complex dependencies efficiently. This approach allows different parts of the application to communicate asynchronously, reducing direct dependencies between components. By using events, the system can be more modular, scalable, and easier to maintain. It ensures that features can evolve independently while still responding to system-wide changes in a structured and reliable manner. 

## Overview: Events and Subscribers
- **Events** represent significant actions or state changes within the system.
- **Subscribers** listen for specific events and execute predefined logic in response.
- **Event Dispatching** allows the system to propagate changes without tightly coupling components.
This setup facilitates extensibility, enabling new features to be added without modifying existing logic extensively.

## List of all events
|Name|Triggered When|
|--- | --------- |
|`update tree` | When a tree's data is modified by a user or automated system |
|`create tree` | When a new tree is added to the database manually or via an import |
|`delete tree` | When a tree is deleted due to removal, errors, or other administrative actions |
|`update tree cluster` | When a tree cluster's data is modified by a user or automated system |
|`receive sensor dataas Backend ` | When new sensor data is received from an IoT device |
|`update watering plan` | When a watering plan is modified by a user or automated system |

## How to create new events?
1. Define a new `EventType`.
2. Create an event struct extending `BasicEvent`, including necessary attributes (e.g., previous and new states).
3. Implement a subscriber struct that conforms to the `Subscriber` interface. This determines how the event is processed.

### Example
```go
// TODO: Add go through comments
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
Subscribers register themselves to listen for specific events and handle them asynchronously.

### Starting Subscribers
```go
//! main.go

// TODO: Add go through comments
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
Additional documentation on EventManager and Subscriber can be found at:
[Green Ecolution Backend Documentation](https://pkg.go.dev/github.com/green-ecolution/green-ecolution-backend/internal/worker).
