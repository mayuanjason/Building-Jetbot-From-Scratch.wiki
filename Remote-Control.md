鉴于 Jetbot 官方的 [Teleoperation](https://github.com/NVIDIA-AI-IOT/blob/master/notebooks/teleoperation/teleoperation.ipynb) 程序需要购买单独的游戏手柄（Gamepad Controller）控制 Jetbot。这里给出用网页控制小车的实现方案，只要有手机，就可以远程遥控 Jetbot。

## 1. 搭建开发环境
> 这里使用 Flask 框架来搭建后台 Web 程序，然后使用 HTML/CSS/JavaScript 编写前端界面。
1. 安装 Pipenv
   ```
   $ pip3 install pipenv
   ```

2. 下载项目文件
   ```
   $ git clone https://github.com/mayuanjason/mbot.git
   ```

3. 创建虚拟环境
   ```
   $ cd mbot/
   $ pipenv install   // 创建虚拟环境
   $ pipenv shell     // 激活虚拟环境
   ```

4. 安装 Flask
   ```
   (mbot) $ pipenv install flask
   ```

5. 安装 python-dotenv, 用于管理项目的环境变量
   ```
   (mbot) $ pipenv install python-dotenv
   ```

6. 安装 Watchdog，用于监测文件变动
   > 当我们对代码做了修改后，期望的行为是这些改动立刻作用到程序上。重载器的作用就是监测文件变动，然后重新启动开发服务器。<br>默认会使用 Flask (其实是 Werkzeug)内置的 stat 重载器，它的缺点是耗电较严重，而且准确性一般。为了获得更优秀的体验，这里安装另一个用于监测文件变动的 Python 库 Watchdog，安装后 Werkzeug 会自动使用它来监测文件变动。
   ```
   (mbot) $ pipenv install watchdog --dev
   ```

7. 安装 Adafruit Python Library for DC + Stepper Motor HAT
   ```
   $ git clone https://github.com/adafruit/Adafruit-Motor-HAT-Python-Library.git
   $ cd cd Adafruit-Motor-HAT-Python-Library/
   $ python setup.py install
   ```

8. 安装 traitlets 模块
   > Jetbot使用的 Motor 模块，依赖于 traitlets 模块，因此需要安装 traitlets
   ```
   (mbot) $ pipenv install traitlets
   ```

## 2. 测试示例程序
1. 进入项目文件夹mbot
   ```
   (mbot) $ cd mbot/mbot
   ```

2. 运行示例程序
   ```
   (mbot) $ CAMERA=opencv python3 app.py
   ```

3. 手机侧通过浏览器登录如下网址
   ```
   http://x.x.x.x:5000/
   ```
   其中，x.x.x.x 是 Jetbot 的 IP 地址。例如我这里 Jetbot 的 IP 地址是 192.168.0.106，则输入以下 URL：
   ```
   http://192.168.0.106:5000/
   ```
   运行截图如下：<br>
   <a href="images/mbot_gui.jpeg"><img src="images/mbot_gui.jpeg" witdh="120" height="120"></a>

## 3. 项目结构
> 完整的网页控制程序，需要模板（template）和静态文件（static file）来生成更加丰富的网页。模板即包含程序页面的 HTML 文件，静态文件则是需要在 HTML 文件中加载的 CSS 和 JavsCript 文件，以及图片、字体文件等资源文件。默认情况下，模板文件存放在项目根目录中的 templates 文件夹中，静态文件存放在 static 文件夹下，这两个文件夹需要和包含程序实例的模块（app.py）处于同一个目录下，对应的项目结构示例如下：
```
|--mbot/
   |--static/
      |--css/
         mbot_gui.css
      |--images/
      |--js/
         jquery-3.3.1.min.js   // jQuery 资源
         mbot_gui.js           // 前端 JS 文件
   |--templates/
      mbot_gui.html            // 前端模板文件
   app.py                      // 后台 web 程序主模块
   base_camera.py              // camera 主文件
   camera_opencv.py            // USB camera 驱动文件
   camera_pi.py                // Raspberry Pi camera 驱动文件
   camera.py                   // camera 打桩文件
   motor.py                    // TT motor 驱动文件
   robot.py                    // 控制 Jetbot 运行
```

## 4. 程序说明
### 4.1. [app.py](https://github.com/mayuanjason/mbot/blob/master/mbot/app.py)
```
0:  # -*- coding: utf-8 -*-
1:  from importlib import import_module
2:  import os
3:  from flask import Flask, render_template, Response
4:  from robot import Robot
5: 
6:  # import camera driver
7:  if os.environ.get('CAMERA'):
8:      Camera = import_module('camera_' + os.environ['CAMERA']).Camera
9:  else:
10:     from camera import Camera
11: 
12: # Raspberry Pi camera module (requires picamera package)
13: # from camera_pi import Camera
```
**line 3：** 加载 Flask 模块。<br>
**line ４：** 加载 Robot 模块。Robot 模块依赖于 Motor 模块，从 [Jetbot Nano GitHub](https://github.com/NVIDIA-AI-IOT/jetbot) 下载 [robot.py](https://github.com/NVIDIA-AI-IOT/jetbot/blob/master/jetbot/robot.py) 和 [motor.py](https://github.com/NVIDIA-AI-IOT/jetbot/blob/master/jetbot/motor.py)，并将这两个文件保存在 mbot 根目录。<br>
**line 6~13：** 加载 Camera 模块。如果使用 USB 摄像头，运行 `(mbot) $ CAMERA=opencv python3 app.py`。如果使用 Raspberry Pi 摄像头，则注释掉 7~10 行，并去掉第 13 行的注释。

```
16: app = Flask(__name__)
17: 
18: robot = Robot()
19: 
20: 
21: @app.route('/')
22: def mbot_gui():
23:     return render_template('mbot_gui.html')
24: 
25: 
26: @app.route('/teleop/<opcode>')
27: def teleop(opcode):
28:     if opcode == 'forward':
29:         robot.forward()
30:     elif opcode == 'backward':
31:         robot.backward()
32:     elif opcode == 'left':
33:         robot.left()
34:     elif opcode == 'right':
35:         robot.right()
36:     elif opcode == 'stop':
37:         robot.stop()
38:         
39:     return '', 204
```
**line 16：** 创建 Flask 实例。<br>
**line 18：** 创建 Robot 实例。<br>
**line 21~23：** 注册路由（route）。在这里，`app.route()` 装饰器把根地址 `/` 和 `mbot_gui()` 函数绑定起来，当用户访问这个 URL（`http://localhost:5000/`） 时就会触发 mbot_gui() 函数。`mbot_gui()` 函数的作用就是渲染模板文件 mbot_gui.html，并将其显示在浏览器中。这样，我们就能在手机浏览器上看到整个控制界面。<br>
**line 26~39：** 注册路由。不同的是，这里在 URL 规则中添加了变量部分，用 `<变量名>` 的形式表示。Flask 处理请求是会把变量传入teleop()。当用户访问 `http://localhost:5000/teleop/forward` 时就会触发 `teleop()` 函数，并将入参 `opcode` 设置为 `forward`。同理，访问 `http://localhost:5000/teleop/backward`、`http://localhost:5000/teleop/left`，都会触发函数 teleop()。<br>
**<font color=#ff0000>视图函数 teleop() 的缺点是，只能控制 Jetbot 朝12点、3点、6点、9点钟方向前进，如果我想叫 Jetbot 朝右前方45°（2点钟方向）前进，则无法做到。后续我们会改进这个问题。</font>**

```
def gen(camera):
43:     """Video streaming generator function."""
44:     while True:
45:         frame = camera.get_frame()
46:         yield (b'--frame\r\n'
47:                b'Content-Type: image/jpeg\r\n\r\n' + frame + b'\r\n')
48: 
49: 
50: @app.route('/video_feed')
51: def video_feed():
52:     """Video streaming route. Put this in the src attribute of an img tag."""
53:     return Response(gen(Camera()),
54:                     mimetype='multipart/x-mixed-replace; boundary=frame')
```
这部分的说明请参考下面两篇文章，非常的棒：
* [Video Streaming with Flask](https://blog.miguelgrinberg.com/post/video-streaming-with-flask)
* [Flask Video Streaming Revisited](https://blog.miguelgrinberg.com/post/flask-video-streaming-revisited)

```
57: if __name__ == '__main__':
58:     app.run(host='0.0.0.0', port=5000, threaded=True)
```
设置 host='0.0.0.0'，这会让服务器监听所有外部请求。这样局域网内的其他用户就能通过 Jebtot 的 IP 地址访问你的程序就，假设你的 Jebot IP 地址为 192.168.0.106。当局域网内的其他用户访问 `http://192.168.0.106:5000` 时，就会看到浏览器里显示的控制界面。


### 4.2. [mbot_gui.html](https://github.com/mayuanjason/mbot/blob/master/mbot/templates/mbot_gui.html)
```
10: <td colspan="1" width="100%">
11:     <img src="{{ url_for('video_feed') }}">
12: </td>
```
参看上面两篇文章。

```
17: <table width="100%" border="0" cellpadding="0" cellspacing="0">
18:     <tr>
19:         <td colspan="3" style="text-align: center;">
20:             <img id="forward" src="{{ url_for('static', filename='images/arrow-forward.jpg') }}" width="100" alt="" align="middle">                     
21:         </td>
22:     </tr>
23:     <tr>
24:         <td width="33%" style="text-align: center;">
25:             <img id="left" src="{{ url_for('static', filename='images/arrow-left.jpg') }}" width="100" alt="" align="middle">
26:         </td>
27:          <td width="33%" style="text-align: center;">
28:             <img id="stop" src="{{ url_for('static', filename='images/stop.jpg') }}" width="100" alt="" align="middle">
29:          </td>
30:          <td width="33%" style="text-align: center;">
31:             <img id="right" src="{{ url_for('static', filename='images/arrow-right.jpg') }}" width="100" alt="" align="middle">
32:          </td>
33:      </tr>
34:      <tr>
35:         <td colspan="3" style="text-align: center;">
36:             <img id="backward" src="{{ url_for('static', filename='images/arrow-backward.jpg') }}" width="100" alt="" align="middle">
37:         </td>
38:      </tr>   
39: </table>
```
在控制网页上创建五个按钮：forward、left、stop、right、backward，分别用于控制 Jetbot 前进、左转、停止、右转、后退。

### 4.3. [mbot_gui.js](https://github.com/mayuanjason/mbot/blob/master/mbot/static/js/mbot_gui.js)
```
0:  $(function() {
1:      $('#forward').click(function() {
2:          $.ajax({
3:              url: '/teleop/forward',
4:              type: 'get',
5:          })
6:      })
7:      
8:      $('#left').click(function() {
9:          $.ajax({
10:             url: '/teleop/left',
11:             type: 'get',
12:         })
13:     })
14: 
15:     $('#stop').click(function() {
16:         $.ajax({
17:             url: '/teleop/stop',
18:             type: 'get',
19:         })
20:     })
21: 
22:     $('#right').click(function() {
23:         $.ajax({
24:             url: '/teleop/right',
25:             type: 'get',
26:         })
27:     })
28: 
29:     $('#backward').click(function() {
30:         $.ajax({
31:             url: '/teleop/backward',
32:             type: 'get',
33:         })
34:     })
35: })
```
我们在代码最外层创建了一个 $(function() {...}) 函数，这个函数是常见的 $(document).ready(function() {...}) 函数的简写形式。这个函数用来在页面 DOM 加载完毕后执行代码，类似传统 JavaScript 中的 window.onload 方法，所以我们通常会将代码包装在这个函数中。美元符号是 jQuery 的简写，我们通过它来调用 jQuery 提供的多个方案，所以 $.ajax() 等同于 jQuery.ajax()。<br>
在$(function(){...})中，$('#forward')被称为选择器，我们在括号中传入目标元素的id、class或是其他属性来定位到对应的元素，将其创建为 jQuery 对象。我们传入了“前进”按钮的 id 值（forward）以定位到“前进”按钮。在这个选择器上，我们附加了.click(function(){...})，这会为“前进”按钮注册一个单击事件处理函数，当“前进”按钮被单击时就会执行单击事件回调函数。在这个回调函数中,我们使用 $.ajax( )方法发送一个 AJAX 请求到服务器，通过 url 将目标 URL 设为“/teleop/forward”，这会触发视图函数 `teleop(forward)`，视图函数会根据传入的 `opcode` 值，进行不同的操作，这里，会调用 `robot.forward()` 使 Jetbot 前进。

## 5. 一个更酷的网页控制程序
### 5.1. 测试示例程序
1. 进入项目文件夹mbot
   ```
   (mbot) $ cd mbot/mbot２
   ```

2. 运行示例程序
   ```
   (mbot) $ CAMERA=opencv python3 app.py
   ```

3. 手机侧通过浏览器登录如下网址
   ```
   http://x.x.x.x:5000/
   ```
   其中，x.x.x.x 是 Jetbot 的 IP 地址。例如我这里 Jetbot 的 IP 地址是 192.168.0.106，则输入以下 URL：
   ```
   http://192.168.0.106:5000/
   ```
   运行截图如下：<br>
   <a href="images/advanced_mbot_gui.jpeg"><img src="images/advanced_mbot_gui.jpeg" witdh="120" height="120"></a>

### 5.2. 程序说明
#### 5.2.1. [app.py](https://github.com/mayuanjason/mbot/blob/master/mbot2/app.py)

```
26: @app.route('/set_motors/<left_speed>/<right_speed>')
27: def set_motors(left_speed, right_speed):
28:     robot.set_motors(float(left_speed), float(right_speed))
29:     return '', 204
```
前面有说，teleop() 只能控制 Jetbot 朝东南西北四个方向运动，我们在这个程序中，改进这个问题。<br>
这里唯一的改动，就是删掉了视图函数 teleop()，同时新增视图函数 set_motors()，可以看到，set_motors() 通过分别设置左轮和右轮的速度，实现 Jetbot 向任意方向运行。

