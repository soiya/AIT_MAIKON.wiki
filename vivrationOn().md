#ソースコード
```
void vivrationOn(){
  clock();
  
  arduino.digitalWrite(VIBRATION_PIN, Arduino.HIGH);
  if(arduino.digitalRead(BUTTON3_PIN) == Arduino.HIGH || second() == 59){
    arduino.digitalWrite(VIBRATION_PIN, Arduino.LOW);
    vibration_flag = false;
    delay(200);
  }
}
```
##目的
バイブ起動中も時間を表示し続けないと行けないので[[clock()]]，その後バイブをONしている．<br>
if文はA3ピンに繋がれているスイッチ([[BUTTON3_PIN]])をおした時又は，指定時間を過ぎると自動的に止まるように設定している．<br>
バイブを止めたことを保存するため[[vibration_flag]]をfalseにしている．