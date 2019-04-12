# https://hama0013.github.io/Raspicam-IR-Switch/
MotionEye is a great tool for building a surveillance camera. The only problem is the missing IR switching functionality but can be simply integrated via Python programming by using a switchable	IR-filter camera over GPIO-port. Additionally an external IR spot light can/should be used for night recordings/views. I recommend	something like this:
![ScreenShot](https://github.com/hama0013/Raspicam-IR-Switch/blob/master/pic_small/irspotlight.png)
What do we need?:
RaspberryPi CSI camera with switchable IR activation port. I recommend this one from Banggood: (It can be used any other one, but note the possibility to connect an activation hardware line with 3.3V support)
![ScreenShot](https://github.com/hama0013/Raspicam-IR-Switch/blob/master/pic_small/2019-04-11%2022_09_09-geekworm%20camera%20with%20ir-cut%20function%20for%20raspberry%20pi%203b_%202b_%20b+_%20a+_%20zero%20avail.png)









Raspicam IR-Switch by location horizont sunrise/sunset calculation<br>
All steps are well described at this GIT-Web-Site.(link at top)<br>

The original program is derived from "http://rhodesmill.org/pyephem/" The changes are:
- additional text output for local times (current, next sunset/sunrise)
- additional decision of current situation (day/night), text output, set of the IR pin
- cyclically call every 60 seconds

This described integration is not working with MotionEyeOS because of its limited OS. Better is to install latest Raspbian "https://www.raspberrypi.org/downloads/raspbian/" and install MotionEye manually. Well described here: "https://github.com/ccrisan/motioneye/wiki/Install-On-Raspbian"
I‘ve made all coding with Python over the programming software „Geany“. The Python libraries need an additional installation to use the sunrise/sunset calculations from “ephem”, that can be made very easy with this command in the terminal window:

<pre><code><B>sudo pip install ephem</B></pre></code>

Take the code from this repository: "<B>horizont.py</B>" and start at your Raspi with following command:

<pre><code><B>python horizont.py</B></pre></code>

![ScreenShot](https://github.com/hama0013/Raspicam-IR-Switch/blob/master/pic_small/horizont_screen.png)




