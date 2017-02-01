# Summary 
This project is my private home automation project. It starts several years ago with NETMF devices like _FEZ Panda II_ or _G120_. After several years of developing (and also live usage) a contest at _hackster.io_ came up and I decided to create a documentation for the entire project. And I also decided to publish the source code to GitHub. Now the code is running on a Raspberry Pi 2 with Windows 10 IoT Core and the project is updated from time to time. But in the end, this project is a real home automation project which is in daily use at my home and also a few others. 

# Private code
Due to the fact that this project is my private project it also contains my private configuration. This configuration is not usable for anyone else but me. But it allows understanding how the configuration in code is done. This means that the projects _HA4IoT.Controller.Main_ and _HA4IoT.Controller.Cellar_ are only for documentation and will not run on any other Pi than my one. 

# Building the project
The repository contains all the code which is required to run the applications. Also, some deployment and setup scripts are included. To build the solution there are two relevant build configurations:
* ARM (for Raspberry Pi)
* x86 (for local WPF based controller)
* Any CPU (for other projects)
Depending on the target machine the proper build configuration must be activated.

# Starting the controller
The "Controller" is the application which is being executed and performs all actions, hosts the HTML based application etc. This project contains two important controllers. The most important one is the _HA4IoT.Controller.Default_. This controller must be executed at the Raspberry Pi. It is only an empty controller without any device configuration. This controller is the entry point for custom installations. That means that this controller must be extended according to installed devices etc. My personal controllers are a good entry point for this and showing how configuration etc. is done properly. I also recommend to create a branch and then start rewriting the default controller code. At this time there is no other way to configure the hardware. This is also a low priority at the moment (contributors are welcome) but in a very far future the entire configuration will be defined in an XML file or similar.

If the code should only be tested a better solution is to use the project _HA4IoT.Controller.Local_. This controller is based on WPF and can be executed on the local PC. Then the I2C bus etc. is emulated. This allows implementation of new features without the need to deploy them and kill the real controller which is mandatory and should not be "Off" at any time. The local controller also shows the log in a text box and has some virtual lamps and buttons which are shown in the UI. This controller can only run if the build configuration is set to "x86".

It is also possible to see the logs from the controller which is running at the Raspberry Pi using the LogViewer. This application receives the UDP traces messages and shows them in a console. The appropriate port must be opened manually in the windows firewall.

# Deploying
Both kinds of controllers can be started by hitting F5. But in the case of the Raspberry Pi 2 the target device must be set correct. So in the project settings the target must be set to "Remote Machine" and the IP or host name must be specified. It is also possible to use the "Deploy" menu but then the controller must be started manually using the configuration UI from Windows 10 itself. 

There is also an app available in this project. The app is based on HTML and is hosted at the controller. But it is not deployed automatically. To do this a script with the name "Deploy.ps1" is part of the solution. The IP addresses are my personal ones. For a different installation, this addresses must be replaced. After every deployment of the controller service, the web app must be deployed too because it is deleted while the deployment process of the controller. Before the deployment of the web app is possible the SMB path of the Pi must be opened and credentials must be specified using Windows Explorer. Then the script is able to access the share and upload all files.

After deployment of the web app it can be opened with the URL _http://[pi-address]/App/Index.html_. The "Index.html" is mandatory.

The controller has no UI when it runs on the Raspberry Pi. It is a headless application. It is also possible to setup Windows 10 to run in headless mode to free up resources but this is not mandatory.

# App
TBD 

# I2C Bus (draft)
* The I2C bus is not designed for long cables.
* As per official datasheet use twisted pair cables for SDA+GND and SCL+GND.
* Use a cable with shielding (connected with PE).
* Add an I2C level shifter directly after the Pi and shift level to 5V.
* Add a level shifter in the middle of the bus to create segments (if required and lots of devices are used).
* Add 10k pull-up (to 5V) at the end (after last device which is not Pi) of the bus. One for SDA and one for SCL.
* The HA4IoT services use 100 Hz speed. This es enough for home automation. If slave devices can be configured set them to 100 Hz too.
* Place the bus whire physically not in near distance to high power cables (a longer bus is better than crossing high power cables).
* Only use the bus inside of the power cabinet. If you have I2C sensors in rooms find a different approach like I2C Transceiver or TCP bridge with Arduinos etc.
* Use the interrupts whenever possible. Polling the bus can cause false detections and cause slow response time and may miss a pressed button for example
* Use a braid cable when possibe
* Place all I2C boards near together to keep the bus short.

# Original documentation
The original but outdated documentation with pictures etc. is here: 
[https://www.hackster.io/cyborg-titanium-14/ck-homeautomation ](https://www.hackster.io/cyborg-titanium-14/ck-homeautomation )