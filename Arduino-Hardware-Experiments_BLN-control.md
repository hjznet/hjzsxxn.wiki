[呼吸灯](https://www.oursparkspace.cn/wp-content/uploads/2016/10/600px-2_1.png)
int brightness = 0;       //表示LED的亮度
int fadeAmount = 5;    //LED亮度变化增量
### void setup()
### {
###   pinMode(11, OUTPUT);     // 设置11号口为输出端口
### }
###  
### void loop()
### {
###   analogWrite(11, brightness);       //把brightness值写入端口
###  
###   brightness = brightness + fadeAmount;  //使亮度在下一次循环发生改变
###  
###   if (brightness <= 0 || brightness >= 255)
###      fadeAmount = -fadeAmount ;       //在亮度最高或最低时进行翻转

###   delay(30);      //延时30毫秒                       
### }