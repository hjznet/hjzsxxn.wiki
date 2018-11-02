[自动控制路灯](https://www.oursparkspace.cn/wp-content/uploads/2016/10/400px-1-01.png)
### ### ### int a =400;        //AD转换后的亮度值，0最亮，1023最暗
### ### ### void setup ()
### ### ### {
### ### ###     Serial.begin(115200); //设置串口波特率
### ### ###     pinMode(7,OUTPUT);    //设置输出口
### ### ### }
### ### ### void loop()
### ### ### {
### ### ###    int n= analogRead(A0);   // 读取模拟口A0，获取光强
### ### ###    Serial.println(n);      // 用于IDE串口观察窗
### ### ###    if (n>a )               // 天黑时光敏电阻阻值变大
### ### ###       digitalWrite(7,HIGH);
### ### ###    else
### ### ###         digitalWrite(7,LOW);
### ### ###    delay(200);            //防止串口写入速度过快
### ### ### }
