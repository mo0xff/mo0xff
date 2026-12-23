Shipping software into the real world. I'm particularly interested in unmanned aerial vehicles (UAVs) and backend engineering. My goal for 2027 is to move towards forward deployed engineering.

I've built drone software from ground station to firmware, and led a team of senior developers adding features to a B2B payment platform that handled about 30,000 transfers a day.

## Background

- **Work:** 6+ years of backend engineering, mostly payments and microservices (TypeScript, C#), then custom ArduPilot flight modes and MAVLink messages. I now build industrial location-tracking software in C#/C++.
- **MSc Aerial Robotics, University of Bristol (Distinction):** my dissertation was on mapping radiation with a drone that follows the terrain. It won Best Project at Robot Demo Day 2025.
- **Search and rescue drones:** built with a team; 2nd of 8,000+ teams at the national hackathon (2020) and a bronze medal at the Geneva inventions exhibition (2021).

## Merged upstream

### C# · ground station ([Mission Planner](https://github.com/ArduPilot/MissionPlanner))

- [#3955](https://github.com/ArduPilot/MissionPlanner/pull/3955): UK drone operator IDs end in a private key that must not be shared. Mission Planner was sending it to be broadcast over Remote ID; now it sends only the public part.
- [#3902](https://github.com/ArduPilot/MissionPlanner/pull/3902): Renaming a file over MAVFtp worked, but always threw an exception. Now it just works.

### C++ · firmware ([ArduPilot](https://github.com/ArduPilot/ardupilot))

- [#35795](https://github.com/ArduPilot/ardupilot/pull/35795): The NMEA output sent the wrong direction of travel to connected devices: flying east was reported as north. Fixed the firmware, and the emulator test that expected the wrong value.
- [#35640](https://github.com/ArduPilot/ardupilot/pull/35640): Spektrum telemetry reported ESC temperature 100 times too high, and the value overflowed above 65.5 °C. Fixed the scaling.

[All my merged ArduPilot PRs](https://github.com/search?q=org%3AArduPilot+author%3Amo0xff+is%3Apr+is%3Amerged&type=pullrequests)

## Python · simulation

- [ol-pejeta-simulation](https://github.com/mo0xff/ol-pejeta-simulation): MSc coursework that plans a drone route for placing cameras near a rhino enclosure, using A*. It flies the mission in ArduPilot SITL and changes altitude to avoid simulated air traffic.
