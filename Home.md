# [燃气检测系统](https://haas.iot.aliyun.com/solution/detail/solution?versionId=800A7CBECC59649A00000002&dataId=800A7CBECC59649A)
![image](https://user-images.githubusercontent.com/78364027/223045508-c827026d-7304-4b83-af5a-d2ca0c0a0893.png)
## 背景介绍
天然气是国人目前家庭里边烹饪和取暖所用的主要燃料，其主要成分是甲烷（CH4），同时还含有少量的丙烷、乙烷、丁烷等其他少量气体。天然气本身无色无味，密度比空气小。如果发生天然气泄漏，其在空气中浓度达到5%～15%时，遇到明火就会爆炸。如今天然气普及，每年由于因使用不当、人为因素（忘记关闭开关）造成的燃气泄漏爆炸事故接连不断。

## 步骤
![image](https://user-images.githubusercontent.com/78364027/223055603-a888e023-2ab4-403c-8bf7-d51f7a177ad7.png)


## 硬件电路
![image](https://user-images.githubusercontent.com/78364027/224234974-d08955d4-8c5f-4526-8f1c-0084f3a32940.png)

硬件 | [MQ2烟雾传感器](https://www.dfrobot.com.cn/goods-539.html) | RGB三色LED | 乐鑫ESP32开发板 |
---- | ------------ | --------- | -------------- |
端口标识 | GND | GND | GND |
  | VCC | - | 3V3 |
  | DAT | - | VP |
  | - | R | 25 |
  | - | G | 26 |
  | - | B | 27 |
硬件说明 | 硬件积木说明 | 高电平触发LED亮灯 | 快速开始详细端口定义 | 

####  主控
使用[esp32s](https://haas.iot.aliyun.com/solution/detail/hardware?spm=a2cpu.b17028610.0.0.17a360b1bsqQiA&versionId=800C9562896F994200000001&dataId=800C9562896F9942)，能够通过wifi连接阿里云IoT平台。
#### 传感器
使用[mq2传感器](https://haas.iot.aliyun.com/solution/detail/hardware?spm=a2cpu.b17028610.0.0.17a360b1bsqQiA&versionId=800CEE990B95992200000002&dataId=800CEE990B959922)
#### RGB
RGB LED
#### 蜂鸣器
报警
硬件	MQ2
烟雾传感器	RGB
三色LED	乐鑫
ESP32开发板	安信可
NODEMCU-32S开发板	01Studio
pyWiFi-ESP32开发板
端口标识	GND	GND	GND	GND	GND
VCC	-	3V3	3V3	3V3
DAT	-	VP	SVP	36
-	R	25	P25	25
-	G	26	P26	26
-	B	27	P27	27
硬件说明	[硬件积木说明](https://haas.iot.aliyun.com/solution/detail/hardware?versionId=800CEE990B95992200000002&dataId=800CEE990B959922)	高电平触发
LED亮灯	[快速开始](https://haas.iot.aliyun.com/haasapi/index.html?#/Python/docs/zh-CN/startup/ESP32_startup)
[详细端口定义](https://haas.iot.aliyun.com/haasapi/index.html?#/Python/docs/zh-CN/startup/ESP32_startup?id=%E4%B9%90%E9%91%AB-esp32_devkitc)	[快速开始](https://haas.iot.aliyun.com/haasapi/index.html?#/Python/docs/zh-CN/startup/ESP32_startup)
[详细端口定义](https://haas.iot.aliyun.com/haasapi/index.html?#/Python/docs/zh-CN/startup/ESP32_startup?id=%e5%ae%89%e4%bf%a1%e5%8f%af-nodemcu-32)	[快速开始](https://haas.iot.aliyun.com/haasapi/index.html?#/Python/docs/zh-CN/startup/ESP32_startup)
[详细端口定义](https://haas.iot.aliyun.com/haasapi/index.html?#/Python/docs/zh-CN/startup/ESP32_startup?id=_01studio-pywifi-esp32)
## 嵌入式软件
在vsocode中，安装haas插件，并且根据提示安装相关的工具如git和conda。  
  
参考[教程](https://haas.iot.aliyun.com/haasapi/index.html?spm=a2cpu.b17028610.0.0.17a360b1bsqQiA#/Python/docs/zh-CN/startup/ESP32_startup?id=%e4%b8%89%e3%80%81%e5%9b%ba%e4%bb%b6%e7%83%a7%e5%bd%95)，使用haas插件烧写[esp32](https://haas.iot.aliyun.com/haasapi/index.html?spm=a2cpu.b17028610.0.0.17a360b1bsqQiA#/Python/docs/zh-CN/startup/ESP32_startup?id=%E4%B9%90%E9%91%AB-esp32_devkitc)的[固件](https://haas.iot.aliyun.com/haasapi/index.html?#/Python/docs/zh-CN/startup/startup)。烧写时需要摁一下boot键。  

然后修改wifi和mqtt三元组。
![image](https://user-images.githubusercontent.com/78364027/224218453-bf11ae95-cee3-4e70-b125-d73ee0329af7.png)



本开发板使用了CP2102串口芯片，需要安装[驱动](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)。
![image](https://user-images.githubusercontent.com/78364027/224217643-247bcb8d-e711-44c6-84c7-2ad43f92096d.png)
安装后检查设备管理器的串口驱动是否正常：
![image](https://user-images.githubusercontent.com/78364027/224217731-2b38843c-ddd7-4c6b-a0b7-60d3b8bf5a60.png)
vscode中点击部署运行，即可烧录。
![image](https://user-images.githubusercontent.com/78364027/224218273-f4c75fac-d990-4ca8-9c44-b304d0fa026b.png)

## 云端
参考[Haas的示例](https://haas.iot.aliyun.com/solution/detail/solution?versionId=800A7CBECC59649A00000002&dataId=800A7CBECC59649A)，创建产品后导入物模型即可。