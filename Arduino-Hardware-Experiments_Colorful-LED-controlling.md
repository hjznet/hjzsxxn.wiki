[彩色LED连接图](https://www.oursparkspace.cn/wp-content/uploads/2016/10/600px-Csled02.jpg)
[彩色LED内部](https://www.oursparkspace.cn/wp-content/uploads/2016/10/Csled01.jpg)
（电阻为390欧）
### code：
### void setup()
### {
###   pinMode(11, OUTPUT);  //发红色光
###   pinMode(10, OUTPUT);  //发绿色光
###   pinMode(9, OUTPUT);   //发蓝色光
### }
###  
### void loop()
### {
###   digitalWrite(11,HIGH); digitalWrite(10,LOW); digitalWrite(9,LOW);
###   delay(1000);                    
###   digitalWrite(11,LOW); digitalWrite(10,HIGH); digitalWrite(9,LOW);
###   delay(1000);                    
###   digitalWrite(11,LOW); digitalWrite(10,LOW); digitalWrite(9,HIGH);
###   delay(1000);                    
### }

### 可根据调制脉冲宽度改变光的颜色