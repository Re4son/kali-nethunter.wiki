Beginning a checklist for testing new devices:

[_] Does it boot?

[_] Did applications install and do they work?

	-Android VNC
	-BlueNMEA
	-DriveDroid
	-Hacker's Keyboard
	-Kali Nethunter Application
	-RF Analyzer
	-SuperSU (This is installed separately)
	-Terminal Emulator	

[_] Check Settings > About Phone > Kernel Version - Does it say Kali?

[_] Launch Kali Nethunter Application

	[_] HID Keyboard Attack
		- Can you update/write to config file
		- Does it work?
	[_] 

[_] Launcher Kali terminal shell

	- Metasploit
		[_] Run commands: service postgresql start && service metasploit start
			- Did it generate username/database?
		[_] Run command: msfconsole
			- Be patient, this can take 10 minutes or longer

	- Social Engineering Toolkit
		[_] 

[_] External WiFi support

	[_] Plugin device, run commands: ifconig wlan1 up && wifite
		- Does wifite see wlan1?
	[_] Run commands (assume wlan1 up): airmon-ng start wlan1 && airodump-ng mon0
		- Check for errors
	[_] Run kalimenu > Wireless attacks > kismet

[_] Kalimenu
