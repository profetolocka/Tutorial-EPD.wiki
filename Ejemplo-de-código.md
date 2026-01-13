<span style="color:blue">Este es el codigo del reloj</span>

🚀

```cpp
/*
 * Author: Ernesto Tolocka (Profe Tolocka)
 * Date: 2026-1-10
 * Description: Internet-synchronized clock using the NTP protocol
 * Notes: It uses the EE04 board and a 5.83-inch, 4-grayscale-level EPD.
 * 
 * Copyright (c) 2026 Seeed Studio
 * License: MIT
 */

#include "TFT_eSPI.h"
#include "bitmap.h"

EPaper epaper;

#include <WiFi.h>
#include <time.h>

const char* ssid = "LosToloNetwork";
const char* password = "performance15";

const char* months [] = {
  "January", "February", "March", "April", "May", "June", "July",
  "August", "September", "October", "November", "December"
};

char buffer1[6];   // "HH:MM" + null terminator
char buffer2[15];  // Month name and day of month

int lastMinute = -1;

void setup() {
  Serial.begin(115200);

  // Connect to WiFi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi connected!");

  // Time zone configuration
  configTime(-3 * 3600, 0, "pool.ntp.org");

  // Initialize the EPD and configure it
  epaper.begin();
  epaper.fillScreen(TFT_WHITE);          // Clear the screen
  epaper.setFreeFont(&Orbitron_Light_32); // Select font
  epaper.setRotation(2);                 // Rotate 180 degrees
  epaper.setTextDatum(MC_DATUM);          // Center text

  // epaper.initGrayMode(GRAY_LEVEL4);

  // Display background bitmap
  epaper.drawBitmap(0, 270, bottom, 648, 211, TFT_BLACK);

  // GRAY2 changes rotation
  // drawBitmap does not work in 4-grayscale mode
}

void loop() {
  
  struct tm timeinfo;

  if (getLocalTime(&timeinfo)) {
    if (timeinfo.tm_min != lastMinute) {

      Serial.println("Time to update");
      Serial.println(&timeinfo, "Time: %H:%M:%S");
      Serial.println(&timeinfo, "Date: %Y-%m-%d");

      int hour     = timeinfo.tm_hour;
      int minutes  = timeinfo.tm_min;
      int dayMonth = timeinfo.tm_mday;
      int month    = timeinfo.tm_mon;

      lastMinute = minutes;

      // Clear previous text
      epaper.fillRect(0, 60, epaper.width(), 120, TFT_WHITE);

      // Display time with large digits
      epaper.setTextSize(4);
      sprintf(buffer1, "%02d:%02d", hour, minutes);
      epaper.drawString(buffer1, epaper.width() / 2, 100);

      // Display date with smaller characters
      epaper.setTextSize(2);

      // Clear previous text
      epaper.fillRect(50, 250, 560, 70, TFT_WHITE);

      sprintf(buffer2, "%s %02d", months[month], dayMonth);
      epaper.drawString(buffer2, epaper.width() / 2, 270);

      epaper.update();
    }
  } 
  else {
    Serial.println("Failed to obtain time");
    return;
  }
}
```

Listo el codigo
