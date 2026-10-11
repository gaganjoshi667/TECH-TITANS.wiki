#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <HTTPClient.h>
#include <Preferences.h>
#include <time.h>

// =============== PIN CONFIGURATION ===============
const int BULB_PIN    = 23;  // Bulb (LED, or relay input for a real bulb)
const int RED_LED_PIN = 19;  // Motion indicator
const int PIR_PIN     = 27;  // PIR OUT
const int CURRENT_PIN = 34;  // ACS712 OUT through divider

// Set to false if your relay module switches ON with a LOW signal
const bool BULB_ACTIVE_HIGH = true;

// =============== WIFI AND DISCORD (fill in your own) ===============
const char* WIFI_SSID = "gagan";
const char* WIFI_PASSWORD = "9380688032";
const char* DISCORD_WEBHOOK_URL = "https://discordapp.com/api/webhooks/1558536883955310635/ni1gxWL0WVQ4OM-SqeUqmQaYGoSG5dX-bqFUmeVCNTrtWZmRBvCcP-LWYNp6RqOJVB2-";

// =============== MOTION SETTINGS ===============
// Bulb turns OFF after this long with no motion (5000 = 5 s for demo,
// use 300000 = 5 min for a real room)
const unsigned long NO_MOTION_TIMEOUT = 5000;
const unsigned long PIR_STABLE_MS = 100;
const unsigned long PIR_WARMUP_MS = 30000;

// =============== POWER SETTINGS ===============
const float DIVIDER_RATIO = 25.0f / 15.0f;      // 10k + 15k divider
const float ACS_SENSITIVITY_MV_PER_A = 100.0f;  // ACS712 20A
const float LOAD_VOLTAGE_V = 3.3f;
float acsZeroMv = 2500.0f;                      // measured at startup

const unsigned long SENSOR_INTERVAL_MS = 250;

// =============== TIME ZONE (India, UTC+5:30) ===============
const long GMT_OFFSET_SECONDS = 19800;
const int DAYLIGHT_OFFSET_SECONDS = 0;

// =============== SAVED ENERGY ===============
Preferences preferences;
float totalSavedWh = 0.0f;     // energy saved by auto-off (all time)
float currentOffSavedWh = 0.0f; // saved during the current absence
float lastSavedTotalWritten = 0.0f;

// =============== SENSOR VALUES ===============
float measuredCurrentA = 0.0f;
float measuredPowerW = 0.0f;
float lastOnPowerW = 0.0f;     // bulb power while it was ON

// =============== STATE ===============
bool monitoringStarted = false;
bool motionState = false;
bool candidateMotion = false;
bool lightOn = false;

unsigned long startupTime = 0;
unsigned long candidateSince = 0;
unsigned long lastMotionTime = 0;
unsigned long lastSensorRead = 0;
unsigned long lastEnergyUpdate = 0;
unsigned long lastSaveTime = 0;

// =============== BULB CONTROL ===============
void setBulb(bool on) {
  lightOn = on;
  digitalWrite(BULB_PIN, (on == BULB_ACTIVE_HIGH) ? HIGH : LOW);
}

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
        if ((unsigned char)c >= 0x20) output += c;
        break;
    }
  }
  return output;
}

// =============== TIMESTAMP ===============
String getTimestamp() {
  struct tm timeInfo;
  if (!getLocalTime(&timeInfo, 10)) return "";
  char buffer[32];
  strftime(buffer, sizeof(buffer), "%Y-%m-%dT%H:%M:%S+05:30", &timeInfo);
  return String(buffer);
}

// =============== ACS712 ===============
float readSensorMilliVolts() {
  const int samples = 128;
  uint32_t total = 0;
  for (int i = 0; i < samples; i++) total += analogReadMilliVolts(CURRENT_PIN);
  return (total / (float)samples) * DIVIDER_RATIO;
}

// Call once with the bulb OFF to find the real zero-current voltage
void calibrateZero() {
  float sum = 0;
  const int rounds = 8;
  for (int i = 0; i < rounds; i++) sum += readSensorMilliVolts();
  acsZeroMv = sum / rounds;
  Serial.print("Calibrated zero-current output (mV): ");
  Serial.println(acsZeroMv, 1);
}

void readPower() {
  float current = (readSensorMilliVolts() - acsZeroMv) / ACS_SENSITIVITY_MV_PER_A;
  if (current < 0.0f) current = 0.0f;

  measuredCurrentA = current;
  measuredPowerW = LOAD_VOLTAGE_V * measuredCurrentA;

  // Remember the bulb's power while it is ON, to estimate savings when OFF
  if (lightOn && measuredPowerW > 0.001f) lastOnPowerW = measuredPowerW;

  Serial.print("Current: ");
  Serial.print(measuredCurrentA, 4);
  Serial.print(" A | Power: ");
  Serial.print(measuredPowerW, 4);
  Serial.println(" W");
}

// =============== ENERGY TEXT ===============
String getEnergyText() {
  String msg;
  msg += "Bulb power when ON: ";
  msg += String(lastOnPowerW, 4);
  msg += " W\n";
  msg += "Energy saved this absence: ";
  msg += String(currentOffSavedWh, 6);
  msg += " Wh\n";
  msg += "TOTAL energy saved: ";
  msg += String(totalSavedWh, 6);
  msg += " Wh (";
  msg += String(totalSavedWh / 1000.0f, 8);
  msg += " kWh)";
  return msg;
}

void saveEnergy() {
  if (totalSavedWh != lastSavedTotalWritten) {
    preferences.putFloat("savedWh", totalSavedWh);
    lastSavedTotalWritten = totalSavedWh;
  }
  lastSaveTime = millis();
}

// =============== DISCORD ===============
bool sendDiscordMessage(const String& title, const String& description, int color) {
  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("Wi-Fi disconnected; message not sent.");
    return false;
  }

  WiFiClientSecure client;
  client.setInsecure();  // prototype only
  HTTPClient https;

  if (!https.begin(client, DISCORD_WEBHOOK_URL)) {
    Serial.println("HTTPS initialization failed.");
    return false;
  }

  https.addHeader("Content-Type", "application/json");

  String payload = "{\"embeds\":[{";
  payload += "\"title\":\"" + jsonEscape(title) + "\",";
  payload += "\"description\":\"" + jsonEscape(description) + "\",";
  payload += "\"color\":" + String(color);

  String timestamp = getTimestamp();
  if (timestamp.length() > 0) {
    payload += ",\"timestamp\":\"" + jsonEscape(timestamp) + "\"";
  }
  payload += "}]}";

  int code = https.POST(payload);
  Serial.print("Discord HTTP response: ");
  Serial.println(code);

  bool success = (code == 200 || code == 204);
  if (!success) {
    Serial.println("Discord message failed.");
    if (code > 0) Serial.println(https.getString());
    else Serial.println(https.errorToString(code));
  }

  https.end();
  return success;
}

// =============== SETUP ===============
void setup() {
  Serial.begin(115200);

  pinMode(BULB_PIN, OUTPUT);
  pinMode(RED_LED_PIN, OUTPUT);
  pinMode(PIR_PIN, INPUT);

  analogReadResolution(12);
  analogSetPinAttenuation(CURRENT_PIN, ADC_11db);

  // Bulb OFF first so the sensor's zero-current level can be measured
  setBulb(false);
  digitalWrite(RED_LED_PIN, LOW);
  delay(500);
  calibrateZero();

  // Bulb ON during PIR warm-up
  setBulb(true);

  preferences.begin("roommonitor", false);
  totalSavedWh = preferences.getFloat("savedWh", 0.0f);
  lastSavedTotalWritten = totalSavedWh;

  startupTime = millis();
  lastEnergyUpdate = startupTime;
  lastSaveTime = startupTime;

  WiFi.mode(WIFI_STA);
  WiFi.setAutoReconnect(true);
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  Serial.print("Connecting to Wi-Fi...");
  unsigned long wifiStart = millis();
  while (WiFi.status() != WL_CONNECTED && millis() - wifiStart < 20000) {
    delay(250);
    Serial.print(".");
  }
  Serial.println();

  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("Wi-Fi connected.");
    configTime(GMT_OFFSET_SECONDS, DAYLIGHT_OFFSET_SECONDS,
               "pool.ntp.org", "time.google.com");
    struct tm timeInfo;
    getLocalTime(&timeInfo, 5000);

    sendDiscordMessage(
      "AUTO LIGHT SYSTEM ONLINE",
      "ESP32 started.\nBULB: ON (PIR warming up)\n"
      "The bulb will now switch ON/OFF automatically.",
      3447003);
  } else {
    Serial.println("Wi-Fi unavailable; local control continues.");
  }

  readPower();
  Serial.println("PIR warm-up: 30 seconds.");
}

// =============== MAIN LOOP ===============
void loop() {
  unsigned long now = millis();

  if (now - lastSensorRead >= SENSOR_INTERVAL_MS) {
    lastSensorRead = now;
    readPower();
  }

  // PIR warm-up (bulb stays ON)
  if (!monitoringStarted) {
    if (now - startupTime < PIR_WARMUP_MS) return;

    monitoringStarted = true;
    candidateMotion = (digitalRead(PIR_PIN) == HIGH);
    motionState = candidateMotion;
    candidateSince = now;
    lastMotionTime = now;
    lastEnergyUpdate = now;
    Serial.println("PIR monitoring started. Auto control active.");
  }

  // Debounce the PIR signal
  bool rawMotion = (digitalRead(PIR_PIN) == HIGH);
  if (rawMotion != candidateMotion) {
    candidateMotion = rawMotion;
    candidateSince = now;
  }
  if (now - candidateSince >= PIR_STABLE_MS) {
    motionState = candidateMotion;
  }

  digitalWrite(RED_LED_PIN, motionState ? HIGH : LOW);

  // Count energy saved while the bulb is OFF
  unsigned long elapsedMs = now - lastEnergyUpdate;
  lastEnergyUpdate = now;
  if (!lightOn) {
    float addedWh = lastOnPowerW * (elapsedMs / 3600000.0f);
    currentOffSavedWh += addedWh;
    totalSavedWh += addedWh;
  }

  // ---------- AUTOMATIC CONTROL ----------
  if (motionState) {
    lastMotionTime = now;  // keep the timer fresh while someone is present

    if (!lightOn) {
      setBulb(true);
      Serial.println("Person detected: bulb ON.");

      String msg = "PERSON DETECTED\nBULB: ON\n\n";
      msg += getEnergyText();
      sendDiscordMessage("PERSON ENTERED - BULB ON", msg, 3066993);
    }
  } else if (lightOn && now - lastMotionTime >= NO_MOTION_TIMEOUT) {
    setBulb(false);
    currentOffSavedWh = 0.0f;
    Serial.println("Nobody present: bulb OFF.");

    String msg = "NO MOTION FOR " + String(NO_MOTION_TIMEOUT / 1000) +
                 " SECONDS\nBULB: switched OFF automatically\n\n";
    msg += getEnergyText();
    sendDiscordMessage("ROOM EMPTY - BULB OFF", msg, 15158332);
    saveEnergy();
  }

  if (now - lastSaveTime >= 60000) saveEnergy();

  delay(1);
}