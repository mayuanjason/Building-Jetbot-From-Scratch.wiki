> Since the Jetbot official [Teleoperation](https://github.com/NVIDIA-AI-IOT/blob/master/notebooks/teleoperation/teleoperation.ipynb) program needs a third party Gamepad Controller to control Jetbot, so I create this project based on Flask and HTML/JavaScript, with this project, you can only use mobile phone browser to control Jetbot.

## 1. Setup Development Environment on your Jetson Nano
> Here we use Flask to build back-end Web server, and use HTML/CSS/JavaScript to build front-end GUI.
1. Downloading project repo
   ```
   $ git clone https://github.com/mayuanjason/mbot.git
   ```

2. Installing Flask
   ```
   (mbot) $ sudo pip3 install flask
   ```

5. Installing python-dotenv, for managing all the environment variables of this project
   ```
   (mbot) $ sudo pip3 install python-dotenv
   ```

6. Installing Watchdog
   ```
   (mbot) $ sudo pip3 install watchdog
   ```

7. Installing Adafruit Python Library for DC + Stepper Motor HAT (Optinal)
   > Adafruit-Motor-HAT-Python-Library should be already installed on Jetson Nano if you follow the guide [Getting Started With Jetson Nano Developer Kit](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit)
   ```
   $ git clone https://github.com/adafruit/Adafruit-Motor-HAT-Python-Library.git
   $ cd Adafruit-Motor-HAT-Python-Library/
   $ python setup.py install
   ```

8. Installing traitlets (Optional)
   > traitlets should be already installed on Jetson Nano if you follow the guide [Getting Started With Jetson Nano Developer Kit](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit)<br>
   > The Motor module used by Jetbot depend on traitlets module，so we need to install traitlets module
   ```
   (mbot) $ sudo pip3 install traitlets
   ```

## 2. Testing the Simple Web GUI
1. Enter mbot directory
   ```
   (mbot) $ cd mbot/mbot
   ```

2. Run the application
   ```
   (mbot) $ python3 app.py
   ```

3. Viewing the Web GUI on another device on your network
   > If you have tablet or mobile phone connected to the same router as Jetbot, then you should be able to open a web browser on that device and point it to the following URL:
   ```
   http://x.x.x.x:5000/
   ```
   Where `x.x.x.x` is the IP address of Jetbot. For example, if the IP address of Jetbot is `192.168.0.106`, then enter the following URL on your tablet or mobile phone:  
   ```
   http://192.168.0.106:5000/
   ```
   If everything goes well, your web browser should look something like the following:<br>
   <a href="images/mbot_gui.jpeg"><img src="images/mbot_gui.jpeg" witdh="120" height="120"></a>


## 3. Porject File Deployment
```
|--mbot/
   |--static/
      |--css/
         mbot_gui.css
      |--images/
      |--js/
         jquery-3.3.1.min.js   // jQuery resource file
         mbot_gui.js           // front-end JS file
   |--templates/
      mbot_gui.html            // front-end template file
   app.py                      // Web server
   base_camera.py              // base camera drvier
   camera_opencv.py            // USB camera driver
   camera_pi.py                // Raspberry Pi camera driver
   camera.py                   // camera stub file
   motor.py                    // TT motor driver
   robot.py                    // robot driver
```

## 4. Understanding the Simple GUI
// TO BE DONE

## 5. A More Advanced GUI using jQuery, jqWidgets and KineticJS
### 5.1. Testing the Advanced Web GUI
1. Enter mbot2 directory
   ```
   (mbot) $ cd mbot/mbot2
   ```

2. Run the application
   ```
   (mbot) $ python3 app.py
   ```

3. Viewing the Web GUI on another device on your network
   ```
   http://x.x.x.x:5000/
   ```
   Where `x.x.x.x` is the IP address of Jetbot. For example, if the IP address of Jetbot is `192.168.0.106`, then enter the following URL on your tablet or mobile phone:
   ```
   http://192.168.0.106:5000/
   ```
   If everything goes well, your web browser should look something like the following:<br>
   <a href="images/advanced_mbot_gui.jpeg"><img src="images/advanced_mbot_gui.jpeg" witdh="120" height="120"></a>
