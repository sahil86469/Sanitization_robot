# Sensor-Driven Sanitizing Robot Prototype

An Arduino mobile-robot project combining ultrasonic obstacle sensing with IR-triggered spraying and a chassis carrying the tank and electronics.

## Project approach

An Arduino UNO R3 reads ultrasonic distance information for basic reactive avoidance and an IR input for spray-range triggering. The project documentation describes circuit simulation in Tinkercad and mechanical design work in SolidWorks.

The engineering focus is integrating sensing, control and the physical payload. No disinfection efficacy or reliable navigation in occupied spaces is established.

## Supporting files

| File | What it provides |
|---|---|
| [Project report](Sanitiztion_robot_report.pdf) | Design and implementation background |
| [Project presentation](TEAM%2007%20DP%20PPT%20OCT%202021.pptx) | Supporting project slides |
| [Circuit screenshot](tinkercad.png) | Tinkercad circuit view |
| [Prototype photograph](Screenshot%202021-10-04%20233316.jpg) | Physical project image |

![Circuit simulation](tinkercad.png)

## Reviewing the project

Read the report alongside the presentation and photographs. The repository currently contains documentation/media rather than an Arduino source sketch or a complete buildable CAD package. There is no firmware installation command to run from this snapshot.

## Results and limitations

The supporting records describe a physical prototype and basic sensor-driven behaviour. Coverage, spray dose, pathogen reduction and safe operation near people were not independently evaluated for this publication. Historical video links and images are preserved in the previous README.

## Future development

Add the actual firmware, final circuit schematic, selected parts and repeatable navigation/spray tests, with measured outcomes kept separate from the intended sanitizing application.

## Author

[Sahil Ahamed Shaik](https://github.com/sahil86469) · [Robotics portfolio](https://sahil86469.github.io/)

[Previous README and original media links](README.previous.md) are retained for reference. Historical claims and instructions have not been revalidated.
