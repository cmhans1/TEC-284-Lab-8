# TEC-284-Lab-8
Traffic light through pushbutton.
const int buttonPin = 2;  // the number of the pushbutton pin
const int redLight = 5;    // the number of the LED pin
const int yellowLight = 6;
const int greenLight = 7;

// variables will change:
int buttonState = 0;  // variable for reading the pushbutton status

void setup() {
  // initialize the LED pin as an output:
  pinMode(redLight, OUTPUT);
  pinMode(yellowLight, OUTPUT);
  pinMode(greenLight, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);

  // Red Light
digitalWrite(redLight, LOW);
digitalWrite(yellowLight, HIGH);
digitalWrite(greenLight, HIGH);
delay(5000);

//Yellow Light
digitalWrite(redLight, HIGH);
digitalWrite(yellowLight, LOW);
digitalWrite(greenLight, HIGH);
delay(2000);

//Green Light
digitalWrite(redLight, HIGH);
digitalWrite(yellowLight, HIGH);
digitalWrite(greenLight, LOW);
delay(5000);


}
