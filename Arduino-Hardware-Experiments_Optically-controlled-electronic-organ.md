[光控电子琴原理图](https://www.oursparkspace.cn/wp-content/uploads/2016/10/500px-01.png)
### code：
### /定义音阶常量  
### #define Do 262  
### #define Re 294  
### #define Mi 330  
### #define Fa 349  
### #define Sol 392  
### #define La 440  
### #define Si 494  
### int val=0; 
### int buzzerPin=7;   //定义蜂鸣器针脚  
###  
### void setup(){  
###   Serial.begin(115200);
###   pinMode(buzzerPin,OUTPUT);  
### }  

### void loop()
### {
###    int n = analogRead(A0);   //读取模拟口A0，获取光强
###    Serial.println(n);        // 用于IDE串口观察窗
###    val=0;
###    if(n<=200) 
###      val=Do;
###    else if(n<=220)
###      val=Re;
###    else if(n<=240)
###      val=Mi;
###    else if (n<=300) 
###      val=Fa;
###    else if (n <=350) 
###      val=Sol;
###    else if (n<=400) 
###      val=La;
###    else if (n<=500) 
###      val=Si;
###    if (val)
###    {
###      tone(buzzerPin,val,1000);
###      delay(1000); 
###     }
###     else
###      delay(100); //防止写串口速度过快
### }
