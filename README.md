# Live ESP32 Ultrasonic Distance Dashboard

Public dashboard + data receiver (Node.js, no dependencies).

## Deploy publicly on Render (free)
1. Upload these files to your GitHub repo (server.js, package.json, public/, send-test.js, README.md).
2. Go to render.com > New > Web Service > connect the GitHub repo.
3. Settings: Runtime = Node, Build Command = `npm install`, Start Command = `node server.js`, Instance = Free.
4. Deploy. You get a public URL like https://ultrasonic-dashboard.onrender.com
   - Dashboard: https://ultrasonic-dashboard.onrender.com
   - Data URL for senders: https://ultrasonic-dashboard.onrender.com/api/data

Note: free Render services sleep after ~15 min idle and take ~30-50 sec to wake up on the next request.
Data is kept in memory, so history resets on restart.

## Data format (POST JSON to /api/data)
    {
      "device_id": "ultrasonic-01",
      "distance_cm": 36.7,
      "status": "safe",
      "timestamp": "2026-11-25T10:21:00Z"
    }

## ESP32 sketch (HTTPS, for the public URL)
    #include <WiFi.h>
    #include <WiFiClientSecure.h>
    #include <HTTPClient.h>

    const char* ssid = "YOUR_WIFI";
    const char* pass = "YOUR_PASSWORD";
    const char* url  = "https://YOUR-APP.onrender.com/api/data";
    const int trigPin = 5, echoPin = 18;

    float readCm() {
      digitalWrite(trigPin, LOW);  delayMicroseconds(2);
      digitalWrite(trigPin, HIGH); delayMicroseconds(10);
      digitalWrite(trigPin, LOW);
      long t = pulseIn(echoPin, HIGH, 30000);
      return t * 0.0343 / 2;
    }

    void setup() {
      pinMode(trigPin, OUTPUT); pinMode(echoPin, INPUT);
      WiFi.begin(ssid, pass);
      while (WiFi.status() != WL_CONNECTED) delay(500);
    }

    void loop() {
      float d = readCm();
      WiFiClientSecure client;
      client.setInsecure();               // skip certificate check
      HTTPClient http;
      http.begin(client, url);
      http.addHeader("Content-Type", "application/json");
      String body = "{\"device_id\":\"ultrasonic-01\",\"distance_cm\":" + String(d, 1) +
                    ",\"status\":\"" + (d < 20 ? "warning" : "safe") + "\"}";
      http.POST(body);
      http.end();
      delay(1000);
    }

## Test without hardware
    node send-test.js https://YOUR-APP.onrender.com/api/data

## Run locally
    node server.js   ->  http://localhost:3000

## API
- POST /api/data    send a reading
- GET  /api/latest  latest reading (+ online flag)
- GET  /api/history last readings (?limit=60)
- GET  /api/devices known device ids
