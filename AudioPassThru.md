SmartDeviceLink is capable of sending audio captured by the vehicle's microphone to the smart phone for off board or custom processing.

#### EXTENDED_MEDIA_MODE
The EXTENDED_MEDIA_MODE flag can be used to differentiate how SDL behaves during the Audio Pass Thru flow (HMI Integration Guidelines, Section 7.20)

##### Required Libraries
[TODO]

##### Expected audio formats
[TODO]

##### -DEXTENDED_MEDIA_MODE=ON
SDL will read the .waw file from the predefined folder and send OnAudioPassThru to the mobile application

##### -DEXTENDED_MEDIA_MODE=OFF
SDL will read data from the microphone connected to the hardware and send OnAudioPassThru to the mobile application