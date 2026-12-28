# Ultrasonic distance sensor

We can use a 40 kHz transducer and receiver to create an inaudible sound that will be reflected by an object in the path, and deduce the distance from the travel time.

![Setup 2026](2026-10-05a.jpg)

![Overview 2026](2026-10-05.jpg)

The code (see [`ultrasonic_lcd2004_en.ino`](ultrasonic_lcd2004_en.ino)) is:

``` c
// 2019-10-25 https://github.com/kreier/407B/blob/master/ultrasonic/ultrasonic_lcd2004_en.ino
// 2026-10-05 https://github.com/marie-curie-stem/arduino/tree/main/examples/ultrasonic_lcd2004_en

#include <Wire.h>
#include <hd44780.h>
#include <hd44780ioClass/hd44780_I2Cexp.h> // include i/o class header
#include <NewPing.h>

#define  TRIGGER_PIN   11
#define  ECHO_PIN      10
#define  MAX_DISTANCE 350 // Maximum distance we want to ping for (in centimeters).
                          // Maximum sensor distance is rated at 400-500cm.
#define  PROXIMITY      8 // IR proximity sensor is connected to this pin
#define  LED           13

int DistanceIn;
int DistanceCm;

unsigned long time; // runs over after 4294967295 milliseconds or 49days 17:02:47.295
unsigned long runtime; // seconds this system actually runs
int rollover = 0;
long days = 0;
long hours = 0; // if int it causes an overflow after 32768/3600 = 9.1 hours
int minutes = 0;
int seconds = 0;
uint8_t block = 255;
uint32_t counter = 0;

NewPing sonar(TRIGGER_PIN, ECHO_PIN, MAX_DISTANCE);

hd44780_I2Cexp lcd; // declare lcd object: auto locate & config display for hd44780 chip

void setup()
{
  Serial.begin(115200);  // start serial to PC
  Serial.println("Ultrasonic Distance Measurement");  
  pinMode(LED, OUTPUT); // for status LED
  pinMode(PROXIMITY, INPUT);
  time = millis();
  
  // initialize LCD with number of columns and rows:
  lcd.begin(20, 4);

  // Print a message to the LCD
  lcd.setCursor(0,0);  
  lcd.print("uptime 00d 00:00:00 ");
  lcd.setCursor(0,1); 
  lcd.print("ultrasonic distance:");
}

void uptime() {
  if( millis() < time ) { // rollover happened after unsigned long 4294967295 milliseconds = 49.71 days
    time = millis();
    rollover++;
  }
  runtime = 4294967UL * rollover + time / 1000;
  //lcd.setCursor(0,1);
  //lcd.print(runtime);
  //lcd.print("  ");
  days = runtime / 86400;
  hours = (runtime - days*86400) / 3600;
  minutes = (runtime - days*86400 - hours*3600) / 60;
  seconds = (runtime - days*86400 - hours*3600 - minutes*60);
  lcd.setCursor(0, 0);
  lcd.print("uptime ");
  lcd.print(days);
  lcd.print("d ");
  print2dig(hours);
  lcd.print(":");
  print2dig(minutes);
  lcd.print(":");
  print2dig(seconds);
  lcd.print(" ");
  time = millis();
}

void distance() {
   DistanceIn = sonar.ping_in();
   lcd.setCursor(0,2); 
   lcd.print("Ping: ");
   lcd.print(DistanceIn);  // converts ping time to distance and writes to serial 
                           // (0 = outside set distance range, no ping echo)
   lcd.print(" in   ");
  
   //delay(100);  waits 100 milliseconds between pings. 29 milliseconds is the shortest delay between 2 pings
   DistanceCm = sonar.ping_cm(); // 10 pings per second
   lcd.setCursor(0,3);
   lcd.print("Ping: ");
   lcd.print(DistanceCm); 
   lcd.print(" cm  ");
   // counter += 1;
   // if ((counter % 2) == 0) Serial.println(DistanceCm); // for less frequent ultrasonic values
   Serial.println(DistanceCm);
}

void print2dig (int number) {
  if (number < 10) {
    lcd.print("0");
  }
  lcd.print( number );
}

void proximity() {
  lcd.setCursor(12,2);
  block = 255;
  if( digitalRead(PROXIMITY) == 1) block = 160;
  for(int z=0 ; z < 8; z++) lcd.write(block);
}

void loop()
{
  distance();
  proximity();
  uptime();
  delay(100);   // waits 100 milliseconds between pings. 29 milliseconds is the shortest delay between 2 pings
}
```

And you can use the plotter from the IDE:

![Plotter](2026-10-05b.jpg)
