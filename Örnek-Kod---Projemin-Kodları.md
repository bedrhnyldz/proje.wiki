#define pin 3
#define kirmizi 4
#define yesil 5
#define buzzer 6



void setup() {
  Serial.begin(9600);
  pinMode(pin, INPUT);
  pinMode(kirmizi, OUTPUT);
  pinMode(yesil, OUTPUT);
  pinMode(buzzer, OUTPUT);
}

void loop() {


  Serial.print("NORMAL DURUM: ");
  Serial.println();
  digitalWrite(kirmizi, LOW);
  digitalWrite(yesil, HIGH);
  digitalWrite(buzzer, LOW);
  delay(10);



  
  if(digitalRead(pin) == 0)
  {

    Serial.println("DEPREM Var!!! ÇÖK-KAPAN-TUTUN");
    digitalWrite(kirmizi, HIGH);
    digitalWrite(yesil, LOW);
    digitalWrite(buzzer, HIGH);
    delay(100);
    Serial.println("DEPREM Var!!! ÇÖK-KAPAN-TUTUN");
    digitalWrite(kirmizi, HIGH);
    digitalWrite(yesil, LOW);
    digitalWrite(buzzer, HIGH);
   
  }

}