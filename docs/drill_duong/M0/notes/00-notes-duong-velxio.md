const int LED_IN = 4;
unsigned long lastMs = 0;
bool ledOn = false;

void setup() {
  pinMode(LED_IN, OUTPUT);
  Serial.begin(115200);
}

void loop() {
  unsigned long now = millis();

  if (now - lastMs >= 250) {
    lastMs = now;
    ledOn = !ledOn;
    digitalWrite(LED_IN, ledOn);

    Serial.print("Time: ");
    Serial.print(now);
    Serial.print(" | Led status: ");
    Serial.println(ledOn ? "On" : "Off");
  }
}


Tại sao lại nên tách biệt việc khai báo hai biến lastMs và now ?
=> Vì biến lastMs được sử dụng để lưu trữ giá trị xuyên suốt các lần lặp loop() nên cần được thiết lập là biến global (or static),
còn biến now chỉ được dùng tức thời trong lượt quét nên để local cho gọn bộ nhớ và tránh xung đột. 
