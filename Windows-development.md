# Indítás

1. Checkout a githubról, ebben elvileg lesz egy scenes könyvtár, és azon belül egy SimPhidget könyvtár, itt kell elindítani az 126999_SPL Abdominal Atlas.mrml állományt.
Amikor fut a slicer és be van dugva az eszköz az usb-n, akkor lehet indítani a plustoolkit launcheren a szervert. 

# Installing 
1. Install the 3DSlicer nightly build binaries from the [website](https://www.slicer.org/)
2. Follow the [instructions on the Plus page](https://app.assembla.com/spaces/plus/wiki/Windows_Build_Instructions) to install dependencies and build Plus from source. Follow the instructions to the letter - common error messages and their resolution is also present on the linked page.

Build options specifico to SONOVIR-UStrainer
In Cmake (Build Process, Step 5 in the Windows Build Instructions PlusToolkit wiki) enable the following hardware devices for this project:
PLUS_USE_PHIDGET_SPATIAL_TRACKER
PLUS_USE_INTELREALSENSE

Generate the project, go the build directory, load the project into Visual Studio (<BuildFolder>\PlusBuild.sln, and try compiling it. It should compile (and it should skip 7 projects). There can be a lot reasons for the compilation to fail - but they usually have something to do with wrong Qt version or folder setup in cmake. Be careful - if have a 64bit QT installed with a 32 bit VS, then cmake will generate the solution file without a problem, but compilation will fail (and also the error messages will be somewhat cryptic - it won't really say that you have the wrong version of QT installed).

3. Clone the [SONOVIR-UStrainer](https://github.com/ABC-iRobotics/SONOVIR-UStrainer/) repository to your desktop.


[additional build and run information comes here]

#What is in the repo

There in the trainer git repo the application can be found in the scenes directory.
The three subfolders within are
 - ResliceIntelRealSense
 - ReslicePhidget
 - SimPhidget
 
ResliceIntelRealSense is a work in progress in a different direction: it uses the Intel RealSense SR300 camera as a tracker. This product line is currently not developed.

ReslicePhidget uses the 3D reslicer module in Slicer. It reslices a recorded 3D ultrasound model. This could be used to record any ultrasound and then use that for the training. The upside is that it is a real ultrasound, the downside is that it can only show what has been recorded earlier (as opposed to the simulated US).

SimPhidget is the currently developed application that uses the Sonovir ultrasound head and simulates the ultrasound using the body atlas loaded into Slicer.

#Naming the parts

SimPhidget uses the folloing resources

Tracker device - tracks the movement of the US Probe. Currently the project supports the PhidgetSpatial marg sensor (orientation only) and the Sonovir US sensor (position and orientation). But any other tracker can be added by modifying the xml configuration file.

PlusToolkit - gathers the signal from the tracker, and the additional position information and atlas data from Slicer and creates the simulated ultrasound image from these data, and sends it back to Slicer for presentation.

3DSlicer - sends the atalas data and additional probe position information to PlusToolkit, receives the simulated ultrasound image from the PlusToolkit. In the SimPhidget scene 3DSlicer is both a client and a server.


#Execution - using the SonovirUltrasound Probe
To run SimPhidget with the Sonovir Ultrasound probe (the one developed at OE) the following has to be performed

1. Connect the tracker computer. In Windows 7 it should work automatically, in Windows 8 or later the chip requires an additional driver

(
http://leftbraintinkering.blogspot.hu/2013/05/usb-to-serial-prolific-2303-device.html and https://drive.google.com/open?id=0B_HybwuTfXlSVUpWbXJOQXFiTDA&authuser=0 ) 

1.1. Check whether the device is actually seen by the computer and find out the COM port number it is connected to - for this task the best is to use a USB monitor software - one option would be to install the Arduino IDE (https://www.arduino.cc/en/Main/Software), in which there is s Serial Monitor under the Tools menu. If the device is seen than tha port name (like COM28) is shown, and after selecting it the monitor can be started and the communication from the probe is seen automatically. Set the BAUD rate for 115000. 
The data that should be seen is something like

 NO * * * *

or 

 OK 198.25 1.94 86.50 * 

repeating at every few milliseconds.

2. Set the current COM port number in the configuration file for PlusToolkit

<INSTALL_DIR>\SONOVIR-UStrainer\scenes\SimPhidget\PlusDeviceSet_SonovirUS_SONOVIRDevice_SimUs.xml

In the section:

    <Device 
      Id="OrientationDevice"
      Type="Sonovir"
      SerialPort="4"
      BaudRate="115200"
      ToolReferenceFrame="OriSwd"
      RFIDCoordinatesConfigFileName="C:\D\SONOVIR-UStrainer\scenes\SimPhidget\rfidCoordinatesLookupTable.csv">
      <DataSources>
        <DataSource Type="Tool" Id="OriSensor" PortName="OrientationSensor" />
      </DataSources>
      <OutputChannels>
        <OutputChannel Id="ProbeOrientationTrackerStream">
          <DataSource Id="OriSensor"/>
        </OutputChannel>
      </OutputChannels>
    </Device>

Set the correct value for the SerialPort attribute. This number may change from time to time, this step should be repeated before each session. Automatic probing of the com port would be helpful here.

Also make sure that the RFIDCoordinatesConfigFileName points to a valid coordinate lookup table.

3. Start the 3DSlicer scene by executing 126999_SPL Abdominal Atlas.mrml (or open this scene from the running 3DSlicer)

4. Start the PlusToolkit
 Select the right configuration file (the one where you have made the modifications about the com port), click on start server

5. Enjoy
If everything works fine you should see the simulated ultrasound and the virtual probe should move around when the real probe is moved.




---------------

Meeting minutes (2016.12.08)

1. Az email csatolmányát a dev/Plusbuild-bin/PlusLib/src/PlusLibDataCollection/SonovirTracker mappába csomagoljuk ki
( csak a CMakeList.txt ben lévő módosításokat kell bemásolni, a vtkPlusDeviceFactory fájlt másolni a PlusLibDataCollection-be. Ezt nem kell felülirni csak a változásokat kell beilleszteni

Sonovir kulcsszóval
vtkSonovirTracker.h

Fájl csere volt egy az egyben
vtkPlusGenericSerialDevice header és cpp is
 )

2. A VS-ben kell beilleszteni két fájl-t.
PlusLib sln ben a DataCollection/Common projektbe

3. Build sln.

4. A leforditott a PlusBuild-bin/bin/Debug/PlusServerLauncher-t kell elinditani

5. Kellenek FTDI és Arduino driverek is erről a wiki oldalról 


