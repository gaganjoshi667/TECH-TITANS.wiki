CODE


#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <HTTPClient.h>
#include <Preferences.h>
#include <time.h>
#include <math.h>

// =============== PIN CONFIGURATION ===============
const int WHITE_LED_PIN = 23;  // White LED always ON
const int RED_LED_PIN   = 19;  // Motion indicator
const int PIR_PIN       = 27;  // PIR OUT
const int HALL_PIN      = 34;  // ACS712 OUT through divider

// =============== WIFI AND DISCORD ===============
const char* WIFI_SSID = "gagan";
const char* WIFI_PASSWORD = "9380688032";
const char* DISCORD_WEBHOOK_URL =
  "https://discordapp.com/api/webhooks/1558536883955310635/ni1gxWL0WVQ4OM-SqeUqmQaYGoSG5dX-bqFUmeVCNTrtWZmRBvCcP-LWYNp6RqOJVB2-";

// =============== MOTION SETTINGS ===============
const unsigned long NO_MOTION_TIMEOUT = 5000;
const unsigned long PIR_STABLE_MS = 100;
const unsigned long PIR_WARMUP_MS = 30000;

// =============== POWER SETTINGS ===============
// ACS712 20A nominal sensitivity: 100 mV/A.
// Divider: 10k from OUT to GPIO junction,
//          15k from junction to GND.
const float DIVIDER_RATIO = 25.0f / 15.0f;
const float ACS_SENSITIVITY_MV_PER_A = 100.0f;

// Nominal zero-current output for a 5V ACS712.
// Actual offset can differ between modules.
const float ACS_ZERO_MV = 2500.0f;

// The GPIO-driven LED circuit is supplied from about 3.3V.
const float LOAD_VOLTAGE_V = 3.3f;

// Sensor measurement interval
const unsigned long SENSOR_INTERVAL_MS = 250;
const unsigned long SAVE_INTERVAL_MS = 60000;
const unsigned long ENERGY_UPDATE_MS = 60000;

// =============== TIME ZONE ===============
const long GMT_OFFSET_SECONDS = 19800;
const int DAYLIGHT_OFFSET_SECONDS = 0;

// =============== SAVED ENERGY ===============
Preferences preferences;

float totalWastedWh = 0.0f;
float currentAbsenceWh = 0.0f;

// =============== SENSOR VALUES ===============
float measuredCurrentA = 0.0f;
float measuredPowerW = 0.0f;

// =============== MOTION STATE ===============
bool monitoringStarted = false;
bool motionState = false;
bool candidateMotion = false;
bool wasteAlertSent = false;

unsigned long startupTime = 0;
unsigned long candidateSince = 0;
unsigned long lastMotionTime = 0;
unsigned long lastSensorRead = 0;
unsigned long lastEnergyUpdate = 0;
unsigned long lastSaveTime = 0;
unsigned long lastEnergyMessage = 0;

// =============== JSON ESCAPING ===============
String jsonEscape(const String& input) {
  String output;
  output.reserve(input.length() + 16);

  for (unsigned int i = 0; i < input.length(); i++) {
    char c = input[i];

    switch (c) {
      case '"':  output += "\\\""; break;
      case '\\': output += "\\\\"; break;
      case '\n': output += "\\n"; break;
      case '\r': output += "\\r"; break;
      case '\t': output += "\\t"; break;

      default:
        if ((unsigned char)c >= 0x20) {
          output += c;
        }
        break;
    }
  }

  return output;
}

// =============== TIMESTAMP ===============
String getTimestamp() {
  struct tm timeInfo;

  if (!getLocalTime(&timeInfo, 10)) {
    return "";
  }

  char buffer[32];
  strftime(
    buffer,
    sizeof(buffer),
    "%Y-%m-%dT%H:%M:%S+05:30",
    &timeInfo
  );

  return String(buffer);
}

// =============== ACS712 MEASUREMENT ===============
void readPower() {
  const int samples = 128;
  uint32_t totalMilliVolts = 0;

  for (int i = 0; i < samples; i++) {
    totalMilliVolts += analogReadMilliVolts(HALL_PIN);
  }

  // Average voltage at GPIO 34
  float gpioMilliVolts =
    totalMilliVolts / (float)samples;

  // Reconstruct ACS712 OUT voltage before the divider.
  float sensorMilliVolts =
    gpioMilliVolts * DIVIDER_RATIO;

  // Current estimate in amperes.
  // Assumes positive current flows from IP+ to IP-.
  float current =
    (sensorMilliVolts - ACS_ZERO_MV) /
    ACS_SENSITIVITY_MV_PER_A;

  // Do not report negative current as positive consumption.
  if (current < 0.0f) {
    current = 0.0f;
  }

  measuredCurrentA = current;

  // DC power estimate: P = V * I
  measuredPowerW = LOAD_VOLTAGE_V * measuredCurrentA;

  Serial.print("Estimated current: ");
  Serial.print(measuredCurrentA, 4);
  Serial.print(" A | Estimated power: ");
  Serial.print(measuredPowerW, 4);
  Serial.println(" W");
}

// =============== ENERGY TEXT ===============
String getEnergyText() {
  String msg;

  msg += "Estimated current: ";
  msg += String(measuredCurrentA, 4);
  msg += " A\n";

  msg += "Estimated power: ";
  msg += String(measuredPowerW, 4);
  msg += " W\n";

  msg += "Energy this absence: ";
  msg += String(currentAbsenceWh, 6);
  msg += " Wh\n";

  msg += "TOTAL estimated wasted energy: ";
  msg += String(totalWastedWh, 6);
  msg += " Wh (";
  msg += String(totalWastedWh / 1000.0f, 8);
  msg += " kWh)";

  return msg;
}

// =============== SAVE ENERGY ===============
void saveEnergy() {
  preferences.putFloat("totalWh", totalWastedWh);
  lastSaveTime = millis();
}

// =============== DISCORD EMBED ===============
bool sendDiscordMessage(
  const String& title,
  const String& description,
  int color
) {
  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("Wi-Fi disconnected; message not sent.");
    return false;
  }

  WiFiClientSecure client;

  // Prototype only: disables TLS certificate verification.
  // Configure certificate verification before deployment.
  client.setInsecure();

  HTTPClient https;

  if (!https.begin(client, DISCORD_WEBHOOK_URL)) {
    Serial.println("HTTPS initialization failed.");
    return false;
  }

  https.addHeader("Content-Type", "application/json");

  String payload = "{\"embeds\":[{";
  payload += "\"title\":\"" + jsonEscape(title) + "\",";
  payload += "\"description\":\"" +
             jsonEscape(description) + "\",";
  payload += "\"color\":" + String(color);

  String timestamp = getTimestamp();

  if (timestamp.length() > 0) {
    payload += ",\"timestamp\":\"";
    payload += jsonEscape(timestamp);
    payload += "\"";
  }

  payload += "}]}";

  int code = https.POST(payload);

  Serial.print("Discord HTTP response: ");
  Serial.println(code);

  bool success = (code == 200 || code == 204);

  if (!success) {
    Serial.println("Discord message failed.");

    if (code > 0) {
      Serial.println(https.getString());
    } else {
      Serial.println(https.errorToString(code));
    }
  }

  https.end();
  return success;
}

// =============== SETUP ===============
void setup() {
  Serial.begin(115200);

  pinMode(WHITE_LED_PIN, OUTPUT);
  pinMode(RED_LED_PIN, OUTPUT);
  pinMode(PIR_PIN, INPUT);

  analogReadResolution(12);
  analogSetPinAttenuation(HALL_PIN, ADC_11db);

  // White LED ALWAYS ON.
  digitalWrite(WHITE_LED_PIN, HIGH);
  digitalWrite(RED_LED_PIN, LOW);

  preferences.begin("roommonitor", false);
  totalWastedWh = preferences.getFloat("totalWh", 0.0f);

  startupTime = millis();
  lastEnergyUpdate = startupTime;
  lastSaveTime = startupTime;

  WiFi.mode(WIFI_STA);
  WiFi.setAutoReconnect(true);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  Serial.print("Connecting to Wi-Fi...");

  unsigned long wifiStart = millis();

  while (WiFi.status() != WL_CONNECTED &&
         millis() - wifiStart < 20000) {
    delay(250);
    Serial.print(".");
  }

  Serial.println();

  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("Wi-Fi connected.");

    configTime(
      GMT_OFFSET_SECONDS,
      DAYLIGHT_OFFSET_SECONDS,
      "pool.ntp.org",
      "time.google.com"
    );

    struct tm timeInfo;
    getLocalTime(&timeInfo, 5000);

    sendDiscordMessage(
      "ROOM MONITOR ONLINE",
      "ESP32 monitoring system started.\n"
      "WHITE LIGHT: ON\n"
      "PIR monitoring: initializing",
      3447003
    );
  } else {
    Serial.println("Wi-Fi unavailable; local monitoring continues.");
  }

  readPower();

  Serial.println("White LED remains ON.");
  Serial.println("PIR warm-up: 30 seconds.");
}

// =============== MAIN LOOP ===============
void loop() {
  unsigned long now = millis();

  // Always keep the white LED ON.
  digitalWrite(WHITE_LED_PIN, HIGH);

  // Read the ACS712 periodically.
  if (now - lastSensorRead >= SENSOR_INTERVAL_MS) {
    lastSensorRead = now;
    readPower();
  }

  // PIR warm-up
  if (!monitoringStarted) {
    digitalWrite(RED_LED_PIN, LOW);

    if (now - startupTime < PIR_WARMUP_MS) {
      return;
    }

    monitoringStarted = true;
    candidateMotion = (digitalRead(PIR_PIN) == HIGH);
    candidateSince = now;
    lastMotionTime = now;
    lastEnergyUpdate = now;

    Serial.println("PIR monitoring started.");
  }

  // Filter brief changes in the PIR signal.
  bool rawMotion = (digitalRead(PIR_PIN) == HIGH);

  if (rawMotion != candidateMotion) {
    candidateMotion = rawMotion;
    candidateSince = now;
  }

  // Accept stable motion-state changes.
  if (now - candidateSince >= PIR_STABLE_MS &&
      candidateMotion != motionState) {

    motionState = candidateMotion;

    if (motionState) {
      lastMotionTime = now;
      wasteAlertSent = false;
      currentAbsenceWh = 0.0f;

      digitalWrite(RED_LED_PIN, HIGH);

      String msg =
        "MOTION DETECTED\n"
        "WHITE LIGHT: ON\n"
        "POWER STATUS: ON\n\n";

      msg += getEnergyText();

      msg += "\n\nPlease turn the light OFF manually "
             "if it is not needed.";

      sendDiscordMessage(
        "MOTION DETECTED - POWER IS ON",
        msg,
        3066993
      );

    } else {
      digitalWrite(RED_LED_PIN, LOW);
      lastMotionTime = now;

      Serial.println("Motion stopped. Starting 5-second timer.");
    }
  }

  // Keep the indicators in their correct states.
  if (motionState) {
    digitalWrite(RED_LED_PIN, HIGH);
  } else {
    digitalWrite(RED_LED_PIN, LOW);
  }

  // Calculate accumulated energy during absence.
  unsigned long elapsedMs = now - lastEnergyUpdate;

  if (!motionState &&
      now - lastMotionTime >= NO_MOTION_TIMEOUT) {

    float elapsedHours = elapsedMs / 3600000.0f;
    float addedWh = measuredPowerW * elapsedHours;

    currentAbsenceWh += addedWh;
    totalWastedWh += addedWh;
  }

  lastEnergyUpdate = now;

  // Save the total periodically.
  if (now - lastSaveTime >= SAVE_INTERVAL_MS) {
    saveEnergy();
  }

  // Initial no-motion alert after 5 seconds.
  if (!motionState &&
      !wasteAlertSent &&
      now - lastMotionTime >= NO_MOTION_TIMEOUT) {

    String msg =
      "NO MOTION DETECTED FOR 5 SECONDS\n"
      "OCCUPANCY: Nobody detected\n"
      "WHITE LIGHT: STILL ON\n"
      "STATUS: POSSIBLE ENERGY WASTE\n\n"
      "ACTION REQUIRED: Please turn OFF the light manually.\n\n";

    msg += getEnergyText();

    sendDiscordMessage(
      "NO MOTION - PLEASE TURN OFF THE LIGHT",
      msg,
      15158332
    );

    wasteAlertSent = true;
    lastEnergyMessage = millis();
    saveEnergy();
  }

  // Send a cumulative-energy update every minute while absent.
  if (!motionState &&
      wasteAlertSent &&
      now - lastEnergyMessage >= ENERGY_UPDATE_MS) {

    String msg =
      "No motion continues to be detected.\n"
      "WHITE LIGHT: STILL ON\n"
      "Please turn OFF the light manually.\n\n";

    msg += getEnergyText();

    sendDiscordMessage(
      "ENERGY WASTE UPDATE",
      msg,
      15158332
    );

    lastEnergyMessage = millis();
    saveEnergy();
  }

  delay(1);
}
