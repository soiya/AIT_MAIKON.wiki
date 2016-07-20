#ソースコード
```
// Arduino.LOW -> light a 7segment
void showMatrix(int a, int b){
  if(!task_button_flag){arduino.digitalWrite(4, Arduino.HIGH);}
  
  for(int keta = 0; keta < 4; keta++){
    if(keta == 0){
      for(int i = 0; i < USE_PIN.length; i++){arduino.digitalWrite(USE_PIN[i], INT_MATRIX[a/10][i]);}
      if(task_button_flag){arduino.digitalWrite(4, Arduino.HIGH);}
      
      arduino.digitalWrite(SEGU_KETA[keta], Arduino.HIGH);
      delay(5);
      arduino.digitalWrite(SEGU_KETA[keta], Arduino.LOW);
    }
    else if(keta == 1){
      for(int i = 0; i < USE_PIN.length; i++){arduino.digitalWrite(USE_PIN[i], INT_MATRIX[a%10][i]);}
      if(task_button_flag){arduino.digitalWrite(4, Arduino.LOW);}
      
      arduino.digitalWrite(SEGU_KETA[keta], Arduino.HIGH);
      delay(5);
      arduino.digitalWrite(SEGU_KETA[keta], Arduino.LOW);
    }
    else if(keta == 2){
      for(int i = 0; i < USE_PIN.length; i++){arduino.digitalWrite(USE_PIN[i], INT_MATRIX[b/10][i]);}
      if(task_button_flag){arduino.digitalWrite(4, Arduino.HIGH);}
      
      arduino.digitalWrite(SEGU_KETA[keta], Arduino.HIGH);
      delay(5);
      arduino.digitalWrite(SEGU_KETA[keta], Arduino.LOW);
    }
    else if(keta == 3){
      for(int i = 0; i < USE_PIN.length; i++){arduino.digitalWrite(USE_PIN[i], INT_MATRIX[b%10][i]);}
      if(task_button_flag){arduino.digitalWrite(4, Arduino.HIGH);}
      
      arduino.digitalWrite(SEGU_KETA[keta], Arduino.HIGH);
      delay(5);
      arduino.digitalWrite(SEGU_KETA[keta], Arduino.LOW);
    }
  }
}
```

##目的
###個々の定数が深く関係している
* [[SEGU_KETA]]
* [[USE_PIN]]
* [[INT_MATRIX]]

###if文で分岐されているketaについて
```
if(keta == 0)
else if(keta == 1)
else if(keta == 2)
else if(keta == 3)
```
の分岐は４桁の桁一つ一つを光らすための分岐である．<br>

LEDマトリクスと同じ説明で大丈夫