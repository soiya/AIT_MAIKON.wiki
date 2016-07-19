#ソースコード
```
void setup(){
  size(200,200);
  arduino=new Arduino(this,"/dev/cu.usbserial-14P50261");
  
  //vibration motor  setup
  arduino.pinMode(VIBRATION_PIN,Arduino.OUTPUT);
  
  // button setup
  arduino.pinMode(BUTTON1_PIN,Arduino.INPUT);
  arduino.pinMode(BUTTON2_PIN,Arduino.INPUT);
  arduino.pinMode(BUTTON3_PIN,Arduino.INPUT);
  
  
  // 7segument setup
  for(int i=0; i < SEGU_KETA.length; i++){
    arduino.pinMode(SEGU_KETA[i],Arduino.OUTPUT);
  }
  
  // franerate setup
  frameRate(120);
}
```
<br>
##目的
スイッチと4桁7セグとヴァイブレータの認識を行っている<br>
フレームレートは4桁7セグの関係で120まで上げた．<br>