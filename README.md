# ESP32-Based-solenoid-lock-system
A solenoid lock based system with ESP32 where if a person enters wrong password, the lock would not open and a buzzer will go off. Additionally, the notification that someone tried to open the lock will be sentto the user's phone.
 Features
- Password-based authentication
- Solenoid lock control
- Buzzer alert for wrong attempts
  Components Used
- ESP32
- Solenoid Lock
- Buzzer
- Keypad
- GSM Module
Working
The system verifies the entered password. If correct, the solenoid unlocks. If incorrect, the buzzer is activated.
Simulation link : https://wokwi.com/projects/411694561003272193. Here led is used instead of solenoid lock just for simulation purpose. when correct password is entered led blinks. Likewise, when correct password entered, lock opens.
code :
#include <Keypad.h>

const char* correctPassword = "1234";
char enteredPassword[5];
int position = 0;

const int relayPin = 13;   
const int buzzerPin = 12; 

const byte ROWS = 4;
const byte COLS = 4;
char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};

byte rowPins[ROWS] = {5, 18, 19, 21}; 
byte colPins[COLS] = {22, 23, 25, 26};

Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

void setup() {
  Serial.begin(9600);
  pinMode(relayPin, OUTPUT);
  pinMode(buzzerPin, OUTPUT);
  digitalWrite(relayPin, LOW);
  digitalWrite(buzzerPin, LOW);
}

void loop() {
  char key = keypad.getKey();

  if (key) {
    Serial.print("Key Pressed: ");
    Serial.println(key);  
    
    if (key == '#') {
      enteredPassword[position] = '\0';  
      checkPassword();
      position = 0;  
    } 
    else if (key == '*') {
      // Reset the entered password
      position = 0;
      Serial.println("Password cleared!");
    }
    else {
      enteredPassword[position] = key;
      position++;
    }
  }
}

void checkPassword() {
  if (strcmp(enteredPassword, correctPassword) == 0) {
    Serial.println("Correct Password!");
    digitalWrite(relayPin, HIGH); 
    delay(10000); // Keep LED on for 10 seconds
    digitalWrite(relayPin, LOW);  
  } else {
    Serial.println("Incorrect Password!");
    tone(buzzerPin, 1000, 2000); 
  }
}
