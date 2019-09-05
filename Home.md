# ReSpeaker 4-Mic Array for Raspberry Pi Setup

![alt text](https://img.icons8.com/metro/52/000000/loudspeaker.png)

### Table of contents

1. Board Basics
2. Driver Installation and Audacity test run
3. Enabling the LEDs
4. DoA with Keywords
5. DoA without Keywords

### 1. Board Basics

ReSpeaker 4-Mic Array is an expansion board for Raspberry Pi developed with AC108, an integrated four-channel ADC (Analog to Digital Converter) with I2C/TDM (Inter-IC Sound/Time-Division Multiplexing) output transition. The device can pick up sounds in a three-metre radius.

ReSpeaker 4-Mic Array contains 12 APA102 programmable LEDs and it presents features such as VAD (Voice Activity Detection), DoA (Direction of Arrival), KWS (Keyword Search), pointing to the position of the source of sound via the LED ring.

### 2. Driver Installation and Audacity test run

The AC108 codec needs to be built manually using the following commands:

```python
sudo apt-get update
sudo apt-get upgrade
git clone https://github.com/respeaker/seeed-voicecard.git
cd seeed-voicecard
sudo ./install.sh
reboot
```

Then, the headphone jack on Raspberry Pi for audio output must be selected. Run:

```python
sudo raspi-config
```

Select *7 Advanced Options*, then *A4 Audio*. Head over to *Select 1 Force 3.5mm ('headphone') jack*, then select *Finish*.

Next, the test run will be run with Audacity. Install the program with the command:

```python
sudo apt install audacity
```

Then, run Audacity by typing in the terminal:

```python
audacity
```

Select the *ALSA* option, *AC108* and *4* channels as the input, as well as *bcm2835 alsa: - (hw:1:0)* as the output. 

### 3. Enabling the LEDs

To enable the LEDs, the SPI (Serial Peripheral Interface) needs to be activated:

```python
sudo raspi-config
```

Head over to *Interfacing Options*, then go to *SPI* and enable it. Finally, exit the tool.

Use the commands below to get the APA102 LEDs libraries and examples:

```python
cd
git clone https://github.com/respeaker/4mics_hat.git
cd 4mics_hat
```

Install the Python virtual environment tool:

```python
sudo apt install python-virtualenv
```

Then, create a virtual environment by typing in:

```python
virtualenv --system-site-packages ~/env 
```

Perform the environment's activation using:

```python
source ~/env/bin/activate 
```

Lastly, install *spidev* and *gpiozero* with:

```python
pip install spidev gpiozero 
```

Run an example code in the virtual environment using the command below:

```python
python pixels_demo.py
```

### 4. DoA with Keywords

With this feature, ReSpeaker will point out the direction of where a specific word comes from. In this example, after running all of the commands below, spell out loud the word "snowboy" to activate the sound detector.

Begin by setting up the voice engine. Make sure the virtual environment is activated and that the working directory is *4mics_hat*. Install the dependencies for the *snowboy* example by typing in the following:

```python
sudo apt install libatlas-base-dev
```

Then, install *pyaudio*, which enables the use of Python to play and record audio.

```python
sudo apt install python-pyaudio
```

Insert the command below to install *snowboy* for the KWS feature:

```python
pip install ./snowboy*.whl
```

Next, install *webrtc*, a project which provides web browsers with Real-Time Communication:

```python
pip install ./webrtc*.whl
cd ~/
```

Finish off the installation with the following commands:

```python
git clone https://github.com/voice-engine/voice-engine
cd voice-engine/
python setup.py install
```

Under the same virtual environment, run the demo by typing in:

```python
cd ~/4mics_hat
python kws_doa.py
```

### 5. DoA without Keywords

This feature will enable ReSpeaker to point towards the source of any incoming sound. Begin by installing the dependencies:

```python
sudo apt-get install portaudio19-dev
sudo pip install pyaudio
sudo pip install webrtcvad
sudo apt-get install python-numpy 
sudo pip install pyusb
```

Then, run the following:

```python
cd ~
git clone https://github.com/respeaker/mic_array.git
cd mic_array
```

Next, edit *vad_doa.py* to show *CHANNELS = 4* (check this on line 10), then try running:

```python
python vad_doa.py
```

Should any errors pop up after running the command above, try instead:

```python
python3 vad_doa.py
```

Python 3 might not recognise the *Queue* module, and in the case this happens, edit *mic_array.py* to show *import queue* (line 2). Then, go to line 25 of the same script and modify it to show *self.queue = queue.Queue()*. Then, run again the command above.
