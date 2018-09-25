串口助手类库项目，目前基于 .NET Framework 3.5 构建。

## 目录

### [一、DetectCom 检测串口类](./DetectCom)

#### [1、简单实现自动刷新串口列表](./DetectCom#1%E7%AE%80%E5%8D%95%E5%AE%9E%E7%8E%B0%E8%87%AA%E5%8A%A8%E5%88%B7%E6%96%B0%E4%B8%B2%E5%8F%A3%E5%88%97%E8%A1%A8)

#### [2、自定义使用线程刷新串口列表](./DetectCom#2%E8%87%AA%E5%AE%9A%E4%B9%89%E4%BD%BF%E7%94%A8%E7%BA%BF%E7%A8%8B%E5%88%B7%E6%96%B0%E4%B8%B2%E5%8F%A3%E5%88%97%E8%A1%A8)

#### [3、自定义串口刷新时间间隔](./DetectCom#3%E8%87%AA%E5%AE%9A%E4%B9%89%E4%B8%B2%E5%8F%A3%E5%88%B7%E6%96%B0%E6%97%B6%E9%97%B4%E9%97%B4%E9%9A%94)

#### [4、自定义默认COM名称](./DetectCom#4%E8%87%AA%E5%AE%9A%E4%B9%89%E9%BB%98%E8%AE%A4com%E5%90%8D%E7%A7%B0)

### [二、ConfigCom 配置串口类](./ConfigCom)

#### [0、配置结构](./ConfigCom#0%E9%85%8D%E7%BD%AE%E7%BB%93%E6%9E%84)

#### [1、简单实现配置工作](./ConfigCom#1%E7%AE%80%E5%8D%95%E5%AE%9E%E7%8E%B0%E9%85%8D%E7%BD%AE%E5%B7%A5%E4%BD%9C)

#### [2、绑定配置控件](./ConfigCom#2%E7%BB%91%E5%AE%9A%E9%85%8D%E7%BD%AE%E6%8E%A7%E4%BB%B6)

#### [3、修改配置参数](./ConfigCom#3%E4%BF%AE%E6%94%B9%E9%85%8D%E7%BD%AE%E5%8F%82%E6%95%B0)

#### [4、自定义端口号控件默认选项](./ConfigCom#4%E8%87%AA%E5%AE%9A%E4%B9%89%E7%AB%AF%E5%8F%A3%E5%8F%B7%E6%8E%A7%E4%BB%B6%E9%BB%98%E8%AE%A4%E9%80%89%E9%A1%B9)

### [三、SerialPortHelper 串口助手类](./SerialPortHelper)

#### [1、使用前的准备工作](./SerialPortHelper#1%E4%BD%BF%E7%94%A8%E5%89%8D%E7%9A%84%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C)

#### [2、实例化串口助手类](./SerialPortHelper#2%E5%AE%9E%E4%BE%8B%E5%8C%96%E4%B8%B2%E5%8F%A3%E5%8A%A9%E6%89%8B%E7%B1%BB)

### [四、SerialData 串口数据类](./SerialData)

#### [1、byte[]转成string](./SerialData#1byte%E8%BD%AC%E6%88%90string)

#### [2、string类型转成byte[]](./SerialData#2string%E7%B1%BB%E5%9E%8B%E8%BD%AC%E6%88%90byte)

#### [3、byte[]转16进制格式string](./SerialData#3byte%E8%BD%AC16%E8%BF%9B%E5%88%B6%E6%A0%BC%E5%BC%8Fstring)

#### [4、字符串转16进制字节数组](./SerialData#4%E5%AD%97%E7%AC%A6%E4%B8%B2%E8%BD%AC16%E8%BF%9B%E5%88%B6%E5%AD%97%E8%8A%82%E6%95%B0%E7%BB%84)

#### [5、判断Byte数组是否可以转换成字符串](./SerialData#5%E5%88%A4%E6%96%ADbyte%E6%95%B0%E7%BB%84%E6%98%AF%E5%90%A6%E5%8F%AF%E4%BB%A5%E8%BD%AC%E6%8D%A2%E6%88%90%E5%AD%97%E7%AC%A6%E4%B8%B2)
