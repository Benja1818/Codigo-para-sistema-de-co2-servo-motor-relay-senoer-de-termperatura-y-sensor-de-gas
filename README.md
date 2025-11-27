#include <ESP8266WiFi.h>
#include <PubSubClient.h>
#include <Servo.h>
#include <DHT.h> // Necesitas instalar la librería "DHT sensor library" de Adafruit

// ---- CONFIGURACIÓN WIFI ----
const char* ssid = "DML";
const char* password = "jotdog777";

// ---- CONFIGURACIÓN MQTT ----
const char* mqtt_server = "20.14.72.11";
const int mqtt_port = 1884;

// ---- TOPICS MQTT ----
const char* topic_gas_ppm = "co2monitor/esp8266/mq2/ppm";
const char* topic_temp = "co2monitor/esp8266/mq2/temp"; // Nuevo topic temperatura
const char* topic_cmd_servo = "co2monitor/esp8266/servo/set";
const char* topic_cmd_fan = "co2monitor/esp8266/fan/set";

WiFiClient espClient;
PubSubClient client(espClient);

// ---- HARDWARE ----
const int mq2Pin = A0;

// Ventilador (Relay) en D2 (GPIO4)
const int fanPin = 4; 

// Servo en D3 (GPIO0)
Servo miServo;
const int servoPin = 0; 

// Sensor Temperatura en D4 (GPIO2)
#define DHTPIN 2
#define DHTTYPE DHT11 // CAMBIA A DHT22 SI ES TU SENSOR (DHT11 es el azul, DHT22 es blanco)
DHT dht(DHTPIN, DHTTYPE);

// ---- CALLBACK (RECEPCIÓN DE COMANDOS) ----
// Esta función se ejecuta cuando llega un mensaje desde la App
void callback(char* topic, byte* payload, unsigned int length) {
  String msg = "";
  for (int i = 0; i < length; i++) {
    msg += (char)payload[i];
  }

  // Control Servo (Ventana)
  if (strcmp(topic, topic_cmd_servo) == 0) {
    if (msg.equals("OPEN")) {
      miServo.write(180); // Abrir ventana
    } else if (msg.equals("CLOSE")) {
      miServo.write(0);   // Cerrar ventana
    }
  }

  // Control Ventilador (Relay)
  if (strcmp(topic, topic_cmd_fan) == 0) {
    // Nota: Si tu relay funciona al revés (se enciende con LOW), invierte HIGH/LOW aquí.
    if (msg.equals("ON")) {
      digitalWrite(fanPin, HIGH); // Encender ventilador
    } else if (msg.equals("OFF")) {
      digitalWrite(fanPin, LOW);  // Apagar ventilador
    }
  }
}

void setup_wifi() {
  delay(10);
  // Conectar a WiFi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
  }
}

void reconnect() {
  // Bucle hasta que estemos conectados
  while (!client.connected()) {
    if (client.connect("ESP8266_Full_System")) {
      // Una vez conectado, suscribirse a los comandos
      client.subscribe(topic_cmd_servo);
      client.subscribe(topic_cmd_fan);
    } else {
      delay(5000); // Esperar 5 segundos antes de reintentar
    }
  }
}

void setup() {
  Serial.begin(9600);
  setup_wifi();

  client.setServer(mqtt_server, mqtt_port);
  client.setCallback(callback);

  // Inicializar Hardware
  pinMode(fanPin, OUTPUT);
  digitalWrite(fanPin, LOW); // Ventilador apagado al inicio

  miServo.attach(servoPin);
  miServo.write(0); // Ventana cerrada al inicio

  dht.begin(); // Iniciar sensor de temperatura
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  client.loop(); // Importante para recibir mensajes MQTT

  // 1. Leer y enviar nivel de Gas
  int gasVal = analogRead(mq2Pin);
  char msgGas[10];
  sprintf(msgGas, "%d", gasVal);
  client.publish(topic_gas_ppm, msgGas);

  // 2. Leer y enviar Temperatura
  float t = dht.readTemperature();
  if (!isnan(t)) {
    char msgTemp[10];
    dtostrf(t, 4, 1, msgTemp); // Convertir float a string (ej: "24.5")
    client.publish(topic_temp, msgTemp);
  }

  delay(2000); // Esperar 2 segundos entre lecturas
}
