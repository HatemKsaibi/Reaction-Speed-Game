# Reaction-Speed-Game
//Reaction Speed game is a two players game. The game uses LEDs, buttons and an active //buzzer. To win this game you have to press the button as soon as the white LED turns on. //The first player to press the button wins.
//Code: 
int white = 12;
int green = 11;
int yellow = 10;
int red = 9;
int white2 = 8;
int buzzer = 7;
int button = 6;
int button2 = 2;

bool buttonpressed = 0;
void setup() {
  // put your setup code here, to run once:
  pinMode(white,OUTPUT);
  pinMode(green,OUTPUT);
  pinMode(yellow,OUTPUT);
  pinMode(red,OUTPUT);
  pinMode(white2,OUTPUT);
  pinMode(buzzer,OUTPUT);
  pinMode(button, INPUT_PULLUP);
  pinMode(button2,INPUT_PULLUP);

  randomSeed(analogRead(A0));

}

void loop() {
  // put your main code here, to run repeatedly:
  digitalWrite(green, HIGH);
  digitalWrite(buzzer,HIGH);
  delay(100);
  digitalWrite(buzzer,LOW);
  delay(900);
  digitalWrite(green,LOW);
  digitalWrite(yellow, HIGH);
  digitalWrite(buzzer,HIGH);
  delay(100);
  digitalWrite(buzzer,LOW);
  delay(900);
  digitalWrite(yellow,LOW);
  digitalWrite(red, HIGH);
  digitalWrite(buzzer,HIGH);
  delay(100);
  digitalWrite(buzzer,LOW);
  delay(random(900,4901));
  digitalWrite(red,LOW);

  while(buttonpressed == 0){
    digitalWrite(white, HIGH);
    digitalWrite(white2, HIGH);
    if(digitalRead(button) == 0){
      buttonpressed = 1;
      digitalWrite(white2,LOW);
    }else if(digitalRead(button2) == 0){
      buttonpressed = 1;
      digitalWrite(white,LOW);

    }
  }
  digitalWrite(buzzer,HIGH);
  delay(500);
  digitalWrite(buzzer,LOW);
  delay(1500);
  digitalWrite(white,LOW);
  digitalWrite(white2,LOW);
  buttonpressed = 0;



}
