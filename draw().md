#ソースコード
```
void draw(){
  println(vibration_flag);
  if((task_hours == now_h && task_minutes == now_m) && vibration_flag){　//1つ目のif
    vivrationOn();
  }
  else if(task_button_flag){ //2つ目のif
    buttonRead();
    setTask();
  }
  else{ //3つ目のif
    buttonRead();
    clock();
  }
}
```

##目的
###１つ目のif
現在時刻と設定した時刻が同じになったらヴァイブレータが起動するための条件分岐<br>
ヴァイブレータ起動に関しての関数は[[vivrationOn()]]<br>

###2つ目のif
[[task_button_flag]]がtureの時に起動する．<br>
よってA3ピンに接続されているスイッチが押されたことを意味しており，<br>
バイブ起動時刻設定モードの時はこのifに滞在することになる．<br>
バイブ起動時刻設定モード時にA1,A2ボタンを押すと時、分を任意の時刻に合わせていることになるのだが，その任意の時刻を保存するために[[setTask()]]が走っている．<br>
ボタンが押された時の処理については[[buttonRead()]]．<br>

###3つ目のif
時刻表示モードにいる時滞在する．<br>
よって、起動初期にいる部分になる．<br>
[[clock()]]で常に時間を表示し，[[buttonRead()]]でボタンが押されたかどうか監視している．