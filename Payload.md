Once **The Things Stack Cloud** has decoded the raw LoRaWAN data, it produces a JSON payload that our backend can easily interpret. Here is an example:

```json
{
  "data": {
    "messageType": "normal",
    "temperature": 25.5,
    "waterContent": 0.45,
    "latitude": 52.123456,
    "longitude": 4.567890,
    "timeTaken": 1697385600,
    "batteryVoltage": 3.7,
    "WM30_Resistance": 1200,
    "WM30_CB": 500,
    "WM60_Resistance": 1500,
    "WM60_CB": 600,
    "WM90_Resistance": 1800,
    "WM90_CB": 700,
    "deviceName": "Sensor_123"
  }
}
```

In our backend, we subscribe to TTN’s MQTT topic to receive this JSON. We then process it with a function that converts the payload into a format that matches our domain model:

```go
func (m *Mqtt) handleMqttMessage(_ MQTT.Client, msg MQTT.Message) {
    sensorData, err := m.convertToMqttPayloadResponse(msg)
    if err != nil {
        slog.Error("error converting mqtt payload", "error", err)
        return
    }

    domainPayload := m.mapper.FromResponse(sensorData)
    _, err = m.svc.SensorService.HandleMessage(context.Background(), domainPayload)
    if err != nil {
        slog.Error("error handling sensor message", "error", err)
    }
}
```

