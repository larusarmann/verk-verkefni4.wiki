## Spurningar
### 1. Hvað er þetta á Arduino og hlutverk þess?

- það stýrir spennumagninu sem er hleypt er inn í Arduino-in.

### 2. Að hvaða leyti er gagnapinni 13 sérstakur í Arduino Uno?
-Pinni 13: Þessi pinni er tengdur með innbyggðum LED, þegar pinni 13 er HIGH - LED er á og þegar pinni 13 er LOW, þá er slökkt á honum.

### 3. Hver er munurinn á digtial og analog input pinnum?
- analog input pinnar eru mjög hægir, en segja þér nokkuð nákvæmlega hver spennan er á pinnanum.
- digital input pinnar eru mjög hraðir, en þeir segja þér ekki spennuna nákvæmlega, bara hvort það sé hærra eða lægra en talan sem var sett inn í kóðan.

### 4. Hjá sumum digital pinnum er tilda merki (~) fyrir PWM. Hvað er e. Pulse Width Modulation (PWM) og fyrir hvað er það notað?
- PWM stendur fyrir Pulse width Modulation og það er einhver skonar aðferð sem stjórnar styrki. 
PWM-ið sendur út "pulse" - analogWrite getur stýrt magnið af svo kallaða "pulse".


##Video
### 4.2 https://www.youtube.com/watch?v=fZDfQYHRlXc&feature=share
### 4.3 https://www.youtube.com/watch?v=G9b-UlJgzt4&feature=share

## Kóðinn
### 4.2
/*
  Blink
  Turns on an LED on for one second, then off for one second, repeatedly.
 
  This example code is in the public domain.
 */
 
// Pin 13 has an LED connected on most Arduino boards.
// give it a name:
int led = 13;

// the setup routine runs once when you press reset:
void setup() {                
  // initialize the digital pin as an output.
  pinMode(led, OUTPUT);     
}

// the loop routine runs over and over again forever:
void loop() {
  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);               // wait for a second
}

### 4.3
/*
Adafruit Arduino - Lesson 3. RGB LED
*/

int redPin = 11;
int greenPin = 10;
int bluePin = 9;

//uncomment this line if using a Common Anode LED
//#define COMMON_ANODE

void setup()
{
  pinMode(redPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  pinMode(bluePin, OUTPUT);  
}

void loop()
{
  setColor(255, 0, 0);  // red
  delay(1000);
  setColor(0, 255, 0);  // green
  delay(1000);
  setColor(0, 0, 255);  // blue
  delay(1000);
  setColor(255, 255, 0);  // yellow
  delay(1000);  
  setColor(80, 0, 80);  // purple
  delay(1000);
  setColor(0, 255, 255);  // aqua
  delay(1000);
}

void setColor(int red, int green, int blue)
{
  #ifdef COMMON_ANODE
    red = 255 - red;
    green = 255 - green;
    blue = 255 - blue;
  #endif
  analogWrite(redPin, red);
  analogWrite(greenPin, green);
  analogWrite(bluePin, blue);  
}