# Sensor-NODE-1
NODE 1 Source code to send sensor value to central server (ESP8266) via WIFI communication link
#include <ESP8266WiFi.h>
#include <ESP8266HTTPClient.h>
#include <DHT.h>

// ---------------- SENSOR CONFIG ----------------
#define DHTPIN 2        // GPIO2 (D4 on NodeMCU)
#define DHTTYPE DHT11

DHT dht(DHTPIN, DHTTYPE);

// ---------------- WIFI CONFIG ----------------
const char* ssid = "TEMP_AP";
const char* password = "12345678";

// Central ESP8266 AP server
const char* serverURL = "http://192.168.4.1/data";

// ---------------- SETUP ----------------
void setup() {
  Serial.begin(115200);
  delay(100);

  dht.begin();

  WiFi.begin(ssid, password);

  Serial.print("Connecting to WiFi");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nConnected successfully!");
  Serial.print("Client IP: ");
  Serial.println(WiFi.localIP());
}

// ---------------- LOOP ----------------
void loop() {

  // Read temperature
  float temp = dht.readTemperature();

  if (isnan(temp)) {
    Serial.println("❌ Failed to read DHT11 sensor");
    delay(3000);
    return;
  }

  Serial.print("🌡 Temperature: ");
  Serial.println(temp);

  // Send data to central ESP8266
  if (WiFi.status() == WL_CONNECTED) {

    WiFiClient client;
    HTTPClient http;

    String url = String(serverURL) + "?temp=" + String(temp, 1);

    http.begin(client, url);   // ✅ FIXED NEW API

    int httpCode = http.GET();

    if (httpCode > 0) {
      Serial.println("✅ Data sent successfully");
    } else {
      Serial.print("❌ HTTP error: ");
      Serial.println(httpCode);
    }

    http.end();
  }

  delay(3000); // DHT11 stability delay
}
