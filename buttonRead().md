#ソースコード
```
void buttonRead(){
  // button behavior
  if( (arduino.digitalRead(BUTTON1_PIN) == Arduino.HIGH) && task_button_flag){ //1
    button1State++;
    delay(200);
  }
  if( (arduino.digitalRead(BUTTON2_PIN) == Arduino.HIGH) && task_button_flag){ //2
    button2State++;
    delay(100);
  }
  if(arduino.digitalRead(BUTTON3_PIN) == Arduino.HIGH){ //3
    //reset flagment
    //setting mode -> vaibration = F , 7seg DP flag = T)
    if(task_button_flag) {task_button_flag = false; vibration_flag = true;}
    else {task_button_flag = true;vibration_flag = false;}
    delay(200);
  }
  
  // 7segment display reset
  // hours
  if(button1State >= 24){ //4
    button1State = 0;
  }
  // minute
  if(button2State >= 60){ //5
    button2State = 0;
  }
}
```

##目的
###if文1,2つ目
バイブ時刻設定モードの時に起動．[[task_button_flag]]←がtureなので<br>
バイブを鳴らすために設定する時、分をカウントしている．<br>
[[button1State]]，[[button2State]]と[[setTask()]]を見るとわかる．

##if文3つ目
モード切替判定の要の部分．<br>
A1ピンに繋がれているスイッチ([[BUTTON3_PIN]])を押したら反応する．<br>
いま，どのモードであるのかを[[task_button_flag]]と[[vibration_flag]]で判断している．<br>
###時刻表示モード→バイブ時刻設定モード
` else {task_button_flag = true;vibration_flag = false;}`<br>この部分に当たる．<br>
バイブ時刻設定モードに移行するため[[task_button_flag]]はtureになる．<br>
バイブ時刻設定中にバイブがご作動するのを防ぐため[[vibration_flag]]はfalseにする．
###バイブ時刻設定モード→時刻表示モード
`if(task_button_flag) {task_button_flag = false; vibration_flag = true;}`<br>この部分に当たる．<br>
時刻表示モードに移行するため[[task_button_flag]]はfalseになる．<br>
指定した時刻にバイブを起動できるように[[vibration_flag]]はtrueにする．

##if文4,5つ目の
時は0-23,分は0-59表記なのでそれを越さないように初期化処理を行っている．