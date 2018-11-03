### 实验：
小彩灯、彩色LED、智能控制风扇、光敏电阻or温敏电阻控制路灯or其他功能

### 过程：
crtl+c&v，理解代码后，计算灯、电阻的匹配值【注意额定电压、功率】，接好电路，连接arduino板子，编译、上传成功后，就可以实验成功了。

### 问题&解决过程：
编译无问题，上传过后显示error： can't open device "/dev/ttyACMO" : Permission denied. 因为在terminal里用hjz执行root命令的时候也会出现这个error提示，所以专门去检索了如何在非mini的有桌面linux系统下使用root身份登陆（即在整个操作环境中使用root而非只在terminal中应用）然而并没有用。专门去了arduino的中文社区但是搜索到没有什么有用的，再上了CSDN和菜鸟课程，菜鸟课程是没有的，但是CSDN上有一点改变用户的用户组而达到目的的：需要将用户添加到dialout组内，详见：https://bbs.csdn.net/topics/391944286 。而dialout负责的是用户对串口的权限：Full&direct access to serial ports. Members of this group can reconfigure the modem, dial anywhere, etc.

但是出了一点问题，这样操作过后并没有起到作用：求助后了解到某些配置、变量等等的修订必须reboot才能起效，或者对修改后的配置文件使用source命令，使修改生效。后来reboot后就可以了：P