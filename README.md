#include <Wire.h>
#include <Adafruit_SHT31.h>
#include <OneWire.h>
#include <DallasTemperature.h>
Adafruit_SHT31 sht = Adafruit_SHT31();
OneWire oneWire(21);
DallasTemperature ds(&oneWire);

float stullTw(float T, float RH){
  float rh = RH < 1 ? 1 : (RH>100?100:RH);
  return T*atan(0.151977*sqrtf(rh+8.313659f))
       + atan(T+rh) - atan(rh-1.676331f)
       + 0.00391838f*powf(rh,1.5f)*atan(0.023101f*rh) - 4.686035f;
}

void setup(){
  Serial.begin(115200);
  Wire.begin(23,22);
  if(!sht.begin(0x44)) { Serial.println("SHT31 init failed"); while(1); }
  ds.begin();
}

void loop(){
  float Tdb = sht.readTemperature();
  float RH  = sht.readHumidity();
  if(isnan(Tdb)||isnan(RH)){ Serial.println("SHT31 read fail"); delay(1500); return; }

  float Tw = stullTw(Tdb,RH);

  ds.requestTemperatures();
  float Tg = ds.getTempCByIndex(0);
  bool ok = (Tg!=DEVICE_DISCONNECTED_C && Tg>-50 && Tg<150);

  float WBGT = ok ? (0.7f*Tw + 0.2f*Tg + 0.1f*Tdb) : NAN;

  Serial.print("Tdb:"); Serial.print(Tdb,2);
  Serial.print(" C, Tw:"); Serial.print(Tw,2);
  Serial.print(" C, Tg:"); if(ok) Serial.print(Tg,2); else Serial.print("N/A");
  Serial.print(" C, WBGT:"); if(ok) Serial.print(WBGT,2); else Serial.print("N/A");
  Serial.println(" C");
  delay(3000);
}
