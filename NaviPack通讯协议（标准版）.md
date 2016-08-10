##　　　　　　　　　　　　　**NaviPack通讯协议**
#**1.	版本修改信息**
|版本号|	修改日期|	修改内容|
| --------   | -----:  | :----:  |
|1.0| 	2016.05.03	|初始创建|
|1.1|   2016.05.14	|修改了一些小错误|
|1.2|	2016.05.16|	修改了编码器的输出接口，修改为直接输出累计里程值的形式，简化了底盘板工作。加入了命令流程|
|1.3|	2016.05.17|	大幅修改了文档内容和结构，条理更加清晰，内容更加丰富|
|1.4|	2016.06.01|	将超声波数据的位宽，修改为将原来的U8，修改为U16。将数据写入返回时的数据长度由写入长度，修改为恒定为0（表示返回时携带的数据量）。|
|1.5|	2016.06.03|将数据写入长度和读取长度字段的位宽由1个字节修改为4个字节。|
|1.6|	2016.07.01|	添加了AngularPos，用于表示底盘当前的航向角|
|1.7|	2016.07.12|	修改应用层协议|
|1.8|	2016.07.22|	移除原“5.1算法控制器”协议内容|
<br>
#**2.	名字解释**  
　　**底盘驱动板：**实现机器人驱动的电路板，一般由电机驱动芯片和传感器采集电路组成，其中传感器采集电路包括编码器、超声波、碰撞、地测等。其负责接收来自算法控制器的运动控制命令，按照指定的角速度和线速度工作。  
　　**算法控制器：**实现SLAM算法，得到机器人位姿数据，并可以控制机器人的运动。通过串口和USB连接底盘驱动板和上位机，其中USB和串口功能等效，USB的速度远大于串口的速度，建议使用USB传输激光雷达和地图数据。  
　　**人机接口板：**实现机器人和用户的交互，以及地图数据显示，用户命令交互等功能。


#**3.	传输层协议**  
　　传输层负责通信链路的封包格式和通信方式，保证数据通信的完整性和正确性。  
　　串口通信数据包的格式如下：  
　　通讯数据包的封装格式：  
　　FrameHead + Data + CheckSum + FrameTail   
其中Data部分为数据域。控制符为0xA5,FrameHead为连续的两个0xAA,FrameTail为连续的两个0x55，如果Data中含0xA5、0xAA、0x55（即特殊字符），则在发送该字符之前添加一个控制符0xA5。CheckSum为8位校验和，即Data的所有数据之和的低八位。（代码示例，见附件）
<br>
<br>
#**4.	会话层协议**  
　　协议层采用利用功能码和寄存器相结合，使协议本身具备一定的可扩展性，“读”和“写”均为站在从机的立场上进行的。“读”即“被读”，表示其设备发送数据到外部；“写”即“被写”，表示设备从外部接收数据。  
所有读写请求的返回值，需要将功能码的最高位置1.  
##**4.1.	数据读取**  
　　　数据读取分为**主动拉取**和**被动接收**两种模式。  
　　　**主动拉取**模式：表示通讯由外部设备发起，先发送读取数据的请求，设备收到请求后，将待读取数据发送给外部设备。  
　　　**被动接收**模式：由于有些数据需要定时读取，因此，此时不需要由外部设备主动读取，由设备按照一定的频率主动往外发送。  
读取请求格式为（只存在于主动拉取模式）：

|域|	描述|	字节|	例子|  
| --------| :-----:  | :----:  | :----:  |  
|设备地址|	表示设备的地址编号。|	1|	0x11|  
|功能码|	表示读取设备的内部功能编码。（最高位为0）|1|0x01|  
|起始地址|	表示待读取数据的起始地址。|	2|	0x00|  
|读取长度|	表示待读取数据的长度|	4|	0x03|  
<br>
设备收到请求后，返回数据格式为（被动接收模式时，将设备将按照一定频率发送，不需要等待请求）：  

|域|	描述|	字节|	例子|  
| --------   | :-----:  | :----:  |:----:  |  
|设备地址|	表示设备的地址编号。|	1	|0x11|  
|功能码|	表示读取设备的内部功能编码。（最高位为1）|1|0x01|  
|起始地址|	表示返回数据的起始地址。|	2|	0x00|  
|返回长度|	表示返回数据的长度	|4|	n|  
|DATA0|	数据字节1|||  		
|DATA1|	数据字节2|||		  
|DATA2|	数据字节3|||		  
|…|	…|||		  
|DATAn|	数据字节n（n<= 255）|||		  
|错误码|	表示本次读取的错误码|	1|	0x00|   
##**4.2.	数据写入**  
　　当外部需要向设备发送数据时，将按照如下格式发送：  

|域|	描述|	字节|	例子|
| --------   | :-----:  | :----:  |-----:  |
|设备地址	|表示设备的地址编号。|	1|	0x11|
|功能码|	表示写入设备的内部功能编码。（最高位为0）|1|0x01|
|起始地址|	表示写入内容的起始地址。|	2|	0x00|
|写入长度|	表示写入内容的长度|	4|	n|
|DATA0|	数据字节1|||		
|DATA1|	数据字节2|||		
|DATA2|	数据字节3|||		
|…|	…|||		  
|DATAn|	数据字节n（n<= 255）|||	 

外部设备收到写入数据要求后，将根据需要，返回如下内容（ACK）：

|域|	描述|	字节|	例子|
| --------   | :-----:  | :----:  |-----:  |
|设备地址|	表示设备的地址编号。|	1	|0x11|
|功能码	|表示写入设备的内部功能编码。（最高位为1）	|1|	0x01|
|起始地址|	表示写入内容的起始地址。|	2|	0x00|
|返回长度|	表示本次ACK数据的长度（= 0）|	4|	0x00|
|错误码|	表示本次读取的错误码|	1|	0x00|

有些功能码将会返回上述ACK，有些将不返回ACK。
<br>
##**4.3.	功能码列表**
<table>
      <tr>
      <th>设备地址</th>	
      <th>功能码</th>	
      <th>功能名称</th>	
      <th>RW</th>	
      <th>读写模式</th>	
      <th>主机硬件接口</th>
      </tr>
      <tr>
      <th rowspan="11">算法控制器0x11</th>	
      <th>0x01</th>	
      <th>状态寄存器组</th>	
      <th>只读</th>	
      <th>被动接收</th>
      <th>USB</th>
      </tr>
      <tr>
	  <th>0x02</th>	
	  <th>读取控制寄存器组</th>	
	  <th>只读</th>	
	  <th>主动拉取</th>	
	  <th>UART/USB</th>
	  </tr>
	  <tr>
	  <th>0x03</th>	
	  <th>写入控制寄存器组</th>	
	  <th>只写</th>	
	  <th>无ACK</th>	
	  <th>UART/USB</th>
	  </tr>
	  <tr>
	  <th>0x04</th>	
	  <th>读取目标路径点组</th>	
	  <th>只读</th>	
	  <th>主动拉取</th>	
	  <th>USB</th>
	  </tr>
	  <tr>
	  <th>0x05</th>	
	  <th>写入目标路径点组</th>	
	  <th>只写</th>	
	  <th>无ACK</th>
	  <th>USB</th>
	  </tr>
	  <tr>
	  <th>0x06</th>	
	  <th>路径规划点数据</th>	
	  <th>只读</th>	
	  <th>被动接收</th>
	  <th>USB</th>
	  </tr> 
	  <tr>
	  <th>0x07</th>	
	  <th>激光雷达原始数据</th>	
	  <th>只读</th>	
	  <th>被动接收</th>
	  <th>USB</th>
	  </tr> 		
	  <tr>
	  <th>0x08</th>	
	  <th>激光雷达图层数据</th>	
	  <th>只读</th>	
	  <th>被动接收</th>
	  <th>USB</th>
	  </tr> 					
	  <tr>
	  <th>0x09</th>	
	  <th>超声波图层数据</th>	
	  <th>只读</th>	
	  <th>被动接收</th>
	  <th>USB</th>
	  </tr> 		
	  <tr>
	  <th>0x0A</th>	
	  <th>开关量图层数据</th>	
	  <th>只读</th>	
	  <th>被动接收</th>
	  <th>USB</th>
	  </tr> 				
      <tr>
	  <th>0x0B</th>	
	  <th>地图图层数据</th>	
	  <th>只读</th>	
	  <th>被动接收</th>
	  <th>USB</th>
	  </tr> 
	  <tr>
      <th rowspan="4">底盘控制器0x12</th>	
      <th>0x01</th>	
      <th>读取控制寄存器组</th>	
      <th>只读</th>	
      <th>主动拉取</th>
      <th>UART/USB</th>
      </tr>
      <tr>
	  <th>0x02</th>	
	  <th>写入控制寄存器组</th>	
	  <th>只写</th>	
	  <th>无ACK</th>
	  <th>UART/USB</th>
	  </tr> 
 	  <tr>
	  <th>0x03</th>	
	  <th>状态寄存器组</th>	
	  <th>只读</th>	
	  <th>被动接收</th>
	  <th>UART/USB</th>
	  </tr> 				
	  <tr>
	  <th>0x04</th>	
	  <th>参数寄存器组</th>	
	  <th>只读</th>	
	  <th>主动拉取</th>
	  <th>UART/USB</th>
	  </tr> 	
</table>
<br>
<br>
#**5.	应用层协议**

　　寄存器组，所有变量按照其数据宽度顺序排列。如写AngularVelocity时，其功能码设置为：0x01,起始地址设置为：4，写入长度设置为：4。同一个功能码可以一次性读写多个变量。
注意，不同类型的变量，所占宽度不一样。
<br>

##**5.1.	算法控制器**
详见SDK文档。
<br>

##**5.2.	底盘控制器**

###**5.2.1.	控制寄存器组（设备地址：0x12, 功能码：读 0x01 写 0x02）**
　　底盘控制器的控制寄存器，用于接收来自设备的命令，并执行。  

|变量名|寄存器|	说明|	位宽|
| ------| ------:  | :----:  |  :----:  |
|LineVelocity|	当前线速度|	设备收到该命令后，控制电机，使得载体达到指定的线速度。单位：毫米/秒|S32|
|AngularVelocity|	当前角速度|设备收到该命令后，控制电机，使得载体达到指定的角速度。单位：毫弧度/秒|S32|
<br>
###**5.2.2.	状态寄存器组（设备地址：0x12, 功能码：0x03）**
底盘状态寄存器组，表示底盘的各种状态数据和传感器数据。底盘需要按照一定的周期（10~50ms）发送该寄存器组的内容到设备。

|变量名|	寄存器|	说明|	类型|
| --------   |:-----:  | :----: | :----: |
|Ultrasound1|	超声波传感器1|超声波测量距离，单位：毫米|	U16|
|Ultrasound2|	超声波传感器2||		U16|
|Ultrasound3|	超声波传感器3||		U16|
|Ultrasound4|	超声波传感器4||		U16|
|Ultrasound5|	超声波传感器5||		U16|
|Ultrasound6|	超声波传感器6||		U16|
|Ultrasound7|	超声波传感器7||		U16|
|Ultrasound8|	超声波传感器8||		U16|
|DropSensor |	跌落传感器|Bit0~Bit5：每位表示跌落传感器开关值，0:关；1:开|	U8|
|IRSensor|	红外传感器|	Bit0~Bit15：表示红外传感器开关值，0:关；1:开|	U16|
|CollisionSensor|	碰撞传感器|	Bit0~Bit7：表示碰撞传感器开关值，0:关；1:开|	U8|
|AngularPos|	当前航向角位置|	表示机器人的当前航向角位置，底层如有可以提供，如果没有，设置为0。单位：毫弧度|	S16|
|LeftEcoderPos|	当前左边里程计的积分位置|	表示机器人左边轮子运行的累计位置值。轮子正转加，反转减。单位：毫米|	S32|
|RightEcoderPos|	当前右边里程计的积分位置|	表示机器人左边轮子运行的累计位置值。轮子正转加，反转减。单位：毫米|	S32|
|LineVelocity|	当前线速度|	表示机器人当前线速度单位：毫米/s|	S32|
|AngularVelocity|	当前角速度|	表示机器人当前角速度单位：毫弧度/s|	S32|
|ChargeStatus|	当前载体充电状态|	表示当前载体的充电状态，0表示没有充电，1表示在充电，2表示已充满|	U8|
|BatteryStatus|	当前载体的剩余电量|	表示当前载体的剩余电量百分比。|	U8|
|ErrorState	|错误寄存器|	【有哪些错误值待定】|	U16|
<br>
###**5.2.3.	参数寄存器组（设备地址：0x12, 功能码：0x04）**
<br>
　　底盘参数寄存器组，表示当前底盘的传感器的物理参数。这些参数被用于设备对底盘的传感器数据进行处理。
<table>
  <tr>
  <th>变量名</th>	
  <th>寄存器</th>	
  <th>说明</th>	
  <th>类型</th>
  </tr>
  <tr>
  <th>Ultrasound0Pos</th>	
  <th>超声波传感器0的安装角度</th>	
  <th rowspan="28">角度单位是度。安装角度是指以正前方为0度，顺时针旋转的角度值。可视角度是指水平方向的角度。传感器不存在时，设置为-1。</th>	
  <th>S16</th>
  </tr>
  <tr>
  <th>Ultrasound0Perspective</th>
  <th>超声波传感器0的可视角度</th>
  <th>S16</th>
  </tr>
<tr>
<th>Ultrasound1Pos</th>	
<th>超声波传感器1的安装角度</th>
<th>S16</th>
</tr>
<tr>
<th>Ultrasound1Perspective</th>
<th>超声波传感器1的可视角度</th>		
<th>S16</th>
</tr>
<tr>
<th>…</th>
<th>…</th>
<th>S16</th>
</tr>
<tr>
<th>Ultrasound7Angle</th>
<th>超声波传感器7的安装角度</th>
<th>S16</th>
</tr>
<tr>
<th>Ultrasound7Perspective</th>
<th>超声波传感器7的可视角度</th>
<th>S16</th>
</tr>
<tr>
<th>DropSensor0Pos</th>	
<th>防跌落传感器0的安装角度</th>
<th>S16</th>
</tr>
<tr>
<th>DropSensor0Perspective</th>
<th>防跌落传感器0的可视角度</th>
<th>S16</th>
<tr>
<th>DropSensor1Pos</th>	
<th>防跌落传感器1的安装角度</th>		
<th>S16</th>
</tr>
<tr>
<th>DropSensor1Perspective</th>	
<th>防跌落传感器1的可视角度</th>		
<th>S16</th>
<tr>
<th>…</th>
<th>…</th>		
<th>S16</th>
</tr>
<tr>
<th>DropSensor15Angle</th>
<th>防跌落传感器5的安装角度</th>
<th>S16</th>
<tr>
<th>DropSensor15Perspective</th>
<th>防跌落传感器5的可视角度</th>		
<th>S16</th>
</tr>
<tr>
<th>IRSensor0Pos</th>
<th>红外传感器0的安装角度</th>
<th>S16</th>
</tr>
<tr>
<th>IRSensor0Perspective</th>	
<th>红外传感器0的可视角度</th>		
<th>S16</th>
</tr>
<tr>
<th>IRSensor2Pos</th>	
<th>红外传感器2的安装角度</th>
<th>S16</th>
</tr>
<tr>
<th>IRSensor2Perspective</th>
<th>红外传感器2的可视角度</th>
<th>S16</th>
</tr>
<tr>
<th>…</th>
<th>…</th>
<th>S16</th>
</tr>
<tr>
<th>IRSensor15Angle</th>
<th>红外传感器15的安装角度</th>
<th>S16</th>
</tr>
<tr>
<th>IRSensor15Perspective</th>
<th>红外传感器15的可视角度</th>
<th>S16</th>
</tr>
<tr>
<th>CollisionSensor0Pos</th>
<th>碰撞传感器0的安装角度</th>
<th>S16</th>
</tr>
<tr>
<th>CollisionSensor0Perspective</th>
<th>碰撞传感器0的可视角度</th>		
<th>S16</th>
</tr>
<tr>
<th>CollisionSensor2Pos</th>
<th>碰撞传感器2的安装角度</th>
<th>S16</th>
</tr>
<tr>
<th>CollisionSensor2Perspective</th>
<th>碰撞传感器2的可视角度</th>
<th>S16</th>
<tr>
<th>…</th>	
<th>…</th>	
<th>S16</th>
</tr>
<tr>
<th>CollisionSensor15Angle</th>
<th>碰撞传感器15的安装角度</th>
<th>S16</th>
</tr>
<tr>
<th>CollisionSensor15Perspective</th>	<th>碰撞传感器15的可视角度</th>		
<th>S16</th>
</tr>
</table>
<br>
##**5.3.	注意事项**
　　注意，为了保持按字节读取的一致性，在编程时要用#pragma pack(1)和#pragma pack()包围结构体，例如：  
![](http://yqall02.baidupcs.com/file/18743c4780a17a9d2d2491b5216e5a74?bkt=p3-140018743c4780a17a9d2d2491b5216e5a749ed0fe5c0000000017c4&fid=3290642992-250528-501762524622210&time=1470809822&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-S32V4rB82CayVtTEaUm2BckNsVI%3D&to=yqhb&fm=Yan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=0&fm2=Yangquan,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=140018743c4780a17a9d2d2491b5216e5a749ed0fe5c0000000017c4&sl=77660238&expires=8h&rt=pr&r=559135822&mlogid=5162610403350649870&vuk=3290642992&vbdid=2986531449&fin=QQ%E6%88%AA%E5%9B%BE20160808195335.png&fn=QQ%E6%88%AA%E5%9B%BE20160808195335.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=5162610403350649870&dp-callid=0.1.1)  
<br>
<br>
#**6.	工作流程**
　　设备启动后，底盘控制器，需要按照固定的周期（10~50ms）不停地上报自己的工作状态和各种传感器参数(状态寄存器的传感器部分)，并等待算法控制器的运动控制命令（控制寄存器的TargetLineVelocity，TargetAngleVelocity）。当底盘控制器收到运动控制命令后，开始控制电机，实现两个Velocity的控制。  
　　同时，算法控制器，等待人机接口的命令，并根据需要，发送地图，路径规划点，激光雷达的数据到人机接口板。
整体流程如下图所示：
![](http://yqall02.baidupcs.com/file/594a14a30301e9ae5113e57ff542f4d0?bkt=p3-1400594a14a30301e9ae5113e57ff542f4d0d0751255000000007450&fid=3290642992-250528-1057425644111711&time=1470809782&sign=FDTAXGERLBH-DCb740ccc5511e5e8fedcff06b081203-vD%2F8AdwsEBB3Lt7OM8kbVHAku8A%3D&to=yqhb&fm=Yan,B,T,t&sta_dx=0&sta_cs=0&sta_ft=png&sta_ct=0&fm2=Yangquan,B,T,t&newver=1&newfm=1&secfm=1&flow_ver=3&pkey=1400594a14a30301e9ae5113e57ff542f4d0d0751255000000007450&sl=74776654&expires=8h&rt=pr&r=718160942&mlogid=5162599618398847556&vuk=3290642992&vbdid=2986531449&fin=QQ%E6%88%AA%E5%9B%BE20160808155635.png&fn=QQ%E6%88%AA%E5%9B%BE20160808155635.png&slt=pm&uta=0&rtype=1&iv=0&isw=0&dp-logid=5162599618398847556&dp-callid=0.1.1)