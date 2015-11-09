# Welcome to the dynamic-j5-rpi wiki - add your adventures here!

## Installation Tips

### Raspberry Pi 2 - Rasbian Jessie

### Testing (before you've built your T2000)
1. Ensure you are running at least GCC 4.8
2. Git Clone the dynamic-j5-rpi to your home directory (~/)
3. For testing, run sudo node main.js (The WiringPi components need sudo)
4. Script will fail, however, meshblu.json will be created.
5. Add Raspberry Pi Connector in Octoblu Designer, use Claim Existing thing and use UUID and Token from meshblu.json, located in ~/dynamic-j5-rpi/meshblu.json
6. Add a test component, as it seems to need at least one component for main.js not to fail:
7. `Name: TestLED`
8. `Action: digitalWrite`
9. `Pin:13`
10. start script again (sudo node main.js).
11. Your Raspberry Pi connector in the Octoblu designer should now be alive.
12. Add other components as needed (usual health and safety rules apply).

### Notes:
- You can probably get the script to run at boot time by updating rc.local
- The WiringPi website is well worth a read, in particular: http://wiringpi.com/pins/special-pin-functions/
- For a hello world blink LED test: http://wiringpi.com/examples/blink/ replace the code with a simple Octoblu flow.


