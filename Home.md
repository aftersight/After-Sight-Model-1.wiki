Welcome to the After-Sight-Model-1 wiki!

The After Sight Model 1 is a wearable vision assistance device produced by the After Sight NFP Co. located in Alberta, Canada. 

The Code for the After Sight Model 1 comes from contributions all over the world. We have implemented the vOICe, a sensory substitution application (go to www.seeingwithsound.com for more information). We have repackaged some software not specifically meant for the blind/visually impaired to leverage computer vision capabilities including object recognition and face detection/localization (this list is likely to grow over time!). We have also installed a few sensors to detect distance to the nearest object, and a sensor to determine heading and orientation. 

The After Sight Model 1 has custom hardware that interfaces with the Raspberry Pi V2 model B in the manner that most 'pi hats' do. Currently there is a battery management and power regulation system (low battery detection, external power connected/disconnected detection), an ultrasonic rangefinder operating on the serial port, a 9 degree of freedom IMU operating via I2C, a vibration motor to provide tactile feedback, and a rotary pushbutton knob. 

The detailed BOM on the repository will guide people to sources for the hardware. You will need to produce a double sided PCB (we recommend a professional service for this unless you are an advanced DIY person! I use Alberta Printed Circuits). A number of through hole electronic components are used for circuits that interface the above hardware to the pi. These include resistors, capacitors, a diode, and both an NPN and PNP transistor. 

Some components use 5v, and others use 3.3v. Voltage dividers have been created to downshift 5v signals for the RPI GPIO pins.  

As of February 2016, most of the available space for electronics components has been used up. It is unlikely that there will be major hardware revisions beyond those that have occurred to this stage. 

If you do not want to make your own, you can contact mike.mcwilliams@after-sight.com to make arrangements to have one produced for you. Depending on the evolving situation, Canadians may be eligible to receive a unit free of charge. Foreign interests will likely be required to cover the cost of production and shipping. 

With the increasing capabilities over time, the value obtained from this device is out of proportion to the low cost to produce them.