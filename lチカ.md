# LEDを点灯させてみよう

## 環境
- arduino nano
- arduino IDE

## 1秒ごとにチカチカ
```
#define LED_PIN 13
void setup() {
  pinMode(LED_PIN, OUTPUT);
}
 
void loop() {
  digitalWrite(LED_PIN, HIGH);
  delay(1000);
  digitalWrite(LED_PIN, LOW);
  delay(1000);
}
```

## だんだん明るく
```
#define LED_PIN 13
void setup() {
  pinMode(LED_PIN, OUTPUT);
}
 
void loop() {
  for(int i = 0; i<=255; i++){
    analogWrite(LED_PIN,i);
    delay(10);
  }
}
```