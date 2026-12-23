---
layout: post
title: "LoRaWAN or NB-IoT? Connecting Sensors Across a Farm"
description: "How LoRaWAN and NB-IoT compare for farm and rural sensors, covering range, battery life, coverage and when each makes sense."
author: TechAIML
---

A sensor is only useful if its readings arrive. On a farm, with fields, sheds and patchy mobile signal, getting data back is often harder than measuring it. Two low-power networks are popular answers: LoRaWAN and NB-IoT.

## What they have in common

Both are designed to send small messages, such as a temperature or a tank level, while using very little power. Neither suits video or large files. Both can reach several miles in open country, though buildings, hills and metal all cut that down.

## Where they differ

LoRaWAN needs a gateway. You can join a public one if it is nearby, or install your own, which gives you control but means you look after it.

NB-IoT uses existing mobile networks, so there is no gateway to run. The catch is that it only works where the operator has coverage, and it usually needs a subscription for each device.

Battery life is the other trade-off. One comparison reported that an NB-IoT message used far more energy than a LoRaWAN one, and a university test with the same battery size saw LoRaWAN nodes last around 33 months against about 20 for NB-IoT. Results vary with settings and signal strength, so treat these as a guide only.

## Choosing

If you are far from a mast and want sensors that run for years on a battery, LoRaWAN is often the better fit. If mobile coverage is good and you would rather not manage hardware, NB-IoT is simpler. Many farms will end up using both, plus faster links where needed.

TechAIML works with rural connectivity as part of [our services](/services/).

Start by checking signal where your sensors will actually sit.

## Further reading

- [Choosing the right wireless network technologies for agricultural IoT applications](https://extension.sdstate.edu/choosing-right-wireless-network-technologies-agricultural-internet-things-applications) (South Dakota State University Extension)
- [Reliable and Cost-Efficient IoT Connectivity for Smart Agriculture](https://arxiv.org/abs/2503.11162) (arXiv, 2025)
- [Low-Power Wide-Area Networks: Comparison of LoRaWAN and NB-IoT Performance](https://ieeexplore.ieee.org/document/9778216) (IEEE)
