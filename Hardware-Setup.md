[Nvidia 官方硬件安装步骤](https://github.com/NVIDIA-AI-IOT/jetbot/wiki/Hardware-Setup) 中有些地方说的不够明白，这里我进一步进行说明：

## Tools needed
这里安利一款南旗23合一螺丝刀套装

<a href="images/23_in_1.jpg"><img src="images/23_in_1.jpg" witdh="360" height="360"></a>

## Assembly
### Step 3 - Solder motor driver
首先，你可能买到两种接头的电机：

<a href="images/Assy_3-1.jpg"><img src="images/Assy_3-1.jpg" witdh="240" height="240"></a>
<a href="images/Assy_3-2.jpg"><img src="images/Assy_3-2.jpg" witdh="240" height="240"></a>

其次，在焊接电机驱动板时，要根据你买到的电机的接头，来焊接不同的接插件。
如果电机是公头，按照下图焊接电机驱动板即可。

**如果电机是母头，需要将红框中的接插件换成排针。**

<a href="images/Assy_3-3.jpg"><img src="images/Assy_3-3.jpg" witdh="240" height="240"></a>

### Step 11 - Wire motor driver to PiOLED display
电机驱动板与 PiOLED display 的连接如下图所示：

<a href="images/Assy_11-1.png"><img src="images/Assy_11-1.png" witdh="240" height="240"></a>

### Step 13 - Attach wide angle sensor
<a href="images/Assy_13-1.jpg"><img src="images/Assy_13-1.jpg" witdh="240" height="240"></a>
<a href="images/Assy_13-2.jpg"><img src="images/Assy_13-2.jpg" witdh="240" height="240"></a>

从上图可以看出，160° 的广角镜头是通过不干胶粘到底板上的，时间久了，就会从底板脱落，因此最好用 [热熔胶枪](https://baike.baidu.com/item/%E7%83%AD%E7%86%94%E8%83%B6%E6%9E%AA/1815422) 将摄像头粘牢。

### Step 15 - Organize wires
如果按照[官方零件清单](https://github.com/NVIDIA-AI-IOT/jetbot/wiki/bill-of-materials)购买两根 Right Angle 的 USB Cable，在插入充电宝时，就会遇到接头冲突的问题。

<a href="images/Assy_15-1.jpg"><img src="images/Assy_15-1.jpg" witdh="240" height="240"></a>

如果换成直头的 USB Cable，就不会有这样的问题。

<a href="images/Assy_15-2.jpg"><img src="images/Assy_15-2.jpg" witdh="240" height="240"></a>

## Finished JetBot
<a href="images/Assy_16-1.jpg"><img src="images/Assy_16-1.jpg" witdh="240" height="240"></a>