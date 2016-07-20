#ソースコード
```
void setTask(){
  task_hours = button1State;
  task_minutes = button2State;
  showMatrix(task_hours, task_minutes); 
}
```
##目的
バイブを実行させる時間を保存するための関数．<br>
実行時間は，[[task_hours]]と[[task_minutes]]に格納される．<br>
その後，設定した時刻を表示するため[[showMatrix()]]に移動する．
