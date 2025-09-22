# Flood-Monitoring-System-using-IoT
An IoT-based Flood Monitoring System continuously measures the water level in rivers, dams, or urban drainage systems using sensors like Ultrasonic sensor / Float sensor / Water level sensor.
#include <ESP8266WiFi.h>
#include <PubSubClient.h>

// WiFi Credentials
const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

// MQTT Broker (public broker or your server IP)
const char* mqtt_server = "broker.hivemq.com";

WiFiClient espClient;
PubSubClient client(espClient);

// Ultrasonic Sensor Pins
#define TRIG D5
#define ECHO D6
#define BUZZER D2

long duration;
int distance;

void setup_wifi() {
  delay(10);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
  }
}

void reconnect() {
  while (!client.connected()) {
    if (client.connect("FloodMonitor01")) {
      client.publish("flood/status", "Device Connected");
    } else {
      delay(5000);
    }
  }
}

void setup() {
  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);
  pinMode(BUZZER, OUTPUT);

  Serial.begin(115200);

  setup_wifi();
  client.setServer(mqtt_server, 1883);
}

int getDistance() {
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  duration = pulseIn(ECHO, HIGH);
  distance = duration * 0.034 / 2; // cm
  return distance;
}

void loop() {
  if (!client.connected()) reconnect();
  client.loop();

  int level = getDistance();   // water level distance
  char msg[50];
  sprintf(msg, "Water Level: %d cm", level);
  client.publish("flood/level", msg);

  // Threshold alert
  if (level < 20) { // Less distance = high water level
    digitalWrite(BUZZER, HIGH);
    client.publish("flood/alert", "FLOOD WARNING! Water level too high!");
  } else {
    digitalWrite(BUZZER, LOW);
  }

  delay(5000); // Every 5 sec update
}
