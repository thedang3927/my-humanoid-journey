///nguyenthedang
const int LED_PIN = 4;
unsigned long lastMs = 0;
bool ledOn = false;

void setup()
{
    pinMode(LED_PIN, OUTPUT);
}

void loop()
{
    /*
    digitalWrite(LED_PIN, HIGH);
    delay(500);
    digitalWrite(LED_PIN, LOW);
    delay(500);
    */
    unsigned long now = millis();
    if(now - lastMs >= 500)
    {
        lastMs = now;
        ledOn = !ledOn;
        digitalWrite(LED_PIN, ledOn);
    }
}
/*
https://velxio.dev/thedang3927/my-humanoid-journey-m0/
*/