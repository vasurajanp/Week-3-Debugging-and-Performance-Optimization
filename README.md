const int sensorPin = A0;
const int threshold = 600;
unsigned long lastRead = 0;
const unsigned long interval = 250;

void setup() {
  Serial.begin(9600);
}

void loop() {
  unsigned long now = millis();

  if (now - lastRead >= interval) {
    lastRead = now;
    int sensorValue = analogRead(sensorPin);

    Serial.print("Sensor Value: ");
    Serial.println(sensorValue);

    if (sensorValue >= threshold) {
      Serial.println("Alert: Threshold Reached");
    } else {
      Serial.println("Status: Normal");
    }
  }
}
