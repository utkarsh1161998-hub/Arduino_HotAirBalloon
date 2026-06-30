#include <Wire.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_BMP280.h>
#include <SoftwareSerial.h>
#include <TinyGPS++.h>

// Pins for Communication
SoftwareSerial hc12(4, 5); // HC-12 Radio: RX=D4, TX=D5
SoftwareSerial gpsSerial(2, 3); // GPS: RX=D2, TX=D3

// Pins for Camera Control
const int CAMERA_TRIGGER_PIN = 7;

Adafruit_BMP280 bmp; // I2C
TinyGPSPlus gps;

unsigned long lastTelemetryTime = 0;
const long interval = 2000; // Send data every 2 seconds

void setup() {
  Serial.begin(9600);
  hc12.begin(9600);
  gpsSerial.begin(9600);
  
  pinMode(CAMERA_TRIGGER_PIN, OUTPUT);
  digitalWrite(CAMERA_TRIGGER_PIN, LOW);

  if (!bmp.begin(0x76)) { // Check your BMP280 I2C address (0x76 or 0x77)
    Serial.println("Could not find a valid BMP280 sensor, check wiring!");
    while (1);
  }
}

void loop() {
  // Feed GPS object with incoming serial data
  while (gpsSerial.available() > 0) {
    gps.encode(gpsSerial.read());
  }

  // Every 2 seconds, log data and trigger camera
  if (millis() - lastTelemetryTime >= interval) {
    lastTelemetryTime = millis();
    
    float temperature = bmp.readTemperature();
    float altitude = bmp.readAltitude(1013.25); // Adjusted to local sea level pressure

    // 1. Trigger the ESP32-CAM to take a picture
    digitalWrite(CAMERA_TRIGGER_PIN, HIGH);
    delay(100); 
    digitalWrite(CAMERA_TRIGGER_PIN, LOW);

    // 2. Construct Telemetry String
    String telemetryData = "ALT:" + String(altitude) + "m," + "TEMP:" + String(temperature) + "C,";
    
    if (gps.location.isValid()) {
      telemetryData += "LAT:" + String(gps.location.lat(), 6) + "," + "LON:" + String(gps.location.lng(), 6);
    } else {
      telemetryData += "LAT:NoFix,LON:NoFix";
    }

    // 3. Transmit data over radio to ground station
    hc12.println(telemetryData);
    
    // Also print to local USB serial for debugging
    Serial.println("Transmitted: " + telemetryData);
  }
}
