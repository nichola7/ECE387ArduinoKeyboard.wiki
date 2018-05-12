

So we got to work, we made a list of materials and links as to where they could be found follows:
* Mechanical Typewriter - https://www.etsy.com/listing/602250415/royal-signet-travel-typewriter-slate?ga_order=most_relevant&ga_search_type=all&ga_view_type=gallery&ga_search_query=typewriter&ref=sr_gallery-1-5 
* Cheap, small pressure (push, pressure, electrical) sensors
https://www.mouser.com/ProductDetail/E-Switch/TL3315NF160Q/?qs=g35H13458KYnqQM3bqfPbw%3D%3D&gclid=Cj0KCQjw5LbWBRDCARIsALAbcOcsFM6XfXvo-tWs-WO2J7SaguA14wsfiRVZE4xPz7cnOsaqyWrBpxYaAqjyEALw_wcB 
* Push buttons 
https://www.mouser.com/ProductDetail/Omron/B3F-1022/?qs=lK7M36XCk6JBUOzKN5Afvg%3D%3D&gclid=EAIaIQobChMIuebDt_2y2gIViK_ICh2jhQ1vEAkYAyABEgLOFPD_BwE
* Use raspberry pi 3 https://www.amazon.com/Raspberry-Pi-RASPBERRYPI3-MODB-1GB-Model-Motherboard/dp/B01CD5VC92
* Arduino with enough pins (Mega) https://www.amazon.com/Elegoo-EL-CB-003-ATmega2560-ATMEGA16U2-Arduino/dp/B01H4ZLZLQ/ref=sr_1_3?ie=UTF8&qid=1526058970&sr=8-3&keywords=mega+arduino 

We were already in the possession of the Raspberry Pi 3 and Arduino mega. We needed to order the pressure sensors and typewriter to start. The goal was to solder the pressure sensors to wires that would overlay on top of the typewriter and serve as buttons while typing. The goal was to have the wires run upwards toward the mechanical arms of the typewriter and come down one side. The wires would connect to the Arduino Mega which would then interface with the Raspberry Pi 3 so that the typewriter could be connected to a computer as a peripheral. A written diagram follows:

We started to work on that design, however the components, specifically the wires and buttons that we were using were not study enough to handle typing and unable to handle the setup we created. So the typewriter aspect was unable to continue.

So we got creative. Using many push buttons, wires, and breadboards we created a keyboard ourselves using this Arduino [tutorial](https://www.arduino.cc/en/Tutorial/Button) Accessed 5/5/2018.
In order to save a wire being used we additionally used the Arduino Mega's functionality of INPUT_PULLUP Mode. This allows for internal resistors on the Arduino Mega to be used so we did not have to add a resistor to the button, just power and a ground. A Diagram on how that system follows as well as a link to the INPUT_PULLUP [tutorial](https://www.arduino.cc/en/Tutorial/InputPullupSerial) Accessed 5/6/2018. The image is replicated approximately 40 times for each button on our keyboard. 

![](https://www.arduino.cc/en/uploads/Tutorial/inputPullupButton.png)

***
We then built the keyboard. Using that tutorial we created a keyboard that connected to Arduino. We then started the work on the Raspberry Pi elements to get a wireless functionality to that keyboard. 

Originally we wanted the keyboard to communicate with the client computer using bluetooth. We thought that rather than use a wireless LAN connection, bluetooth would allow you to use the keyboard anywhere and we assumed that there would be less latency issues. Our original idea was to use the python socket library to communicate between the raspberry pi and client computer using bluetooth. We quickly discovered that python sockets are only supported by Linux and would not work on Windows or MAC OS machines. We then tried using different libraries such as PyBluez and lightblue but ran into similar cross platform communication issues. We then decided to try using normal python sockets and wireless LAN to connect the keyboard and computer even though we were concerned about latency issues. To our surprise the latency was rather low, barley noticeable at the beginning. We were then able to decrease the latency to a point where it seems unnoticeable by highly simplifying to program. This extreme simplification does come at a cost, the keys tend to by hyper sensitive and sometimes will read in a character multiple times if the user holds down the button for too long. 