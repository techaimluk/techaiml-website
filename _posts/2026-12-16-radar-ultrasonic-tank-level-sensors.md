---
layout: post
title: "Radar or Ultrasonic? Choosing a Tank Level Sensor"
description: "How radar and ultrasonic level sensors measure what is in a tank, where each one works best, and how remote alerts help prevent overfills."
author: TechAIML
---

Water, slurry, fuel and liquid feed all raise the same question: how full is the tank? Climbing up to look takes time and is easy to forget. A non-contact level sensor can check for you and report back.

## Same idea, different signal

Both types sit above the liquid, send a pulse down and time the echo. Ultrasonic sensors use sound, while radar uses microwaves.

The speed of sound changes with air temperature and with any vapour in the tank, so ultrasonic readings can drift unless they are corrected. Steam and condensation can also cause false readings. Radar is largely unaffected by these conditions, but it often costs more and still needs careful set-up. Thick foam can trouble both.

As a rule of thumb, ultrasonic suits simple, stable jobs such as a water tank. Radar is worth considering where there is vapour, condensation or large temperature swings.

## Turning a level into an alert

A reading is most useful when it reaches someone in time. Low-power radio networks such as LoRaWAN can carry small messages over long distances. In one Australian study, a radar sensor in a sewer manhole reported over LoRaWAN. A separate signal survey in the same study found that fewer messages arrived at the longest distances, so test coverage first.

Slurry is a good example. In England, steel and concrete stores need at least 300 mm of freeboard (the gap between the slurry and the top), and earth-banked stores at least 750 mm. An alert that triggers before the slurry reaches that limit gives you time to act. It supports regular inspections rather than replacing them.

TechAIML works with water-level sensing and rural connectivity as part of [our services](/services/).

Start with the tank that would cause the most trouble if it ran dry or overflowed.

## Further reading

- [80 GHz radar vs ultrasonic level measurement](https://www.vega.com/company/blog/2019/80-ghz-radar-vs-ultrasonic) (VEGA)
- [Implementation of an IoT Based Radar Sensor Network for Wastewater Management](https://doi.org/10.3390/s19020254) (Sensors, 2019)
- [Storing silage, slurry and agricultural fuel oil](https://www.gov.uk/guidance/storing-silage-slurry-and-agricultural-fuel-oil) (GOV.UK)
