---
title: "Macropad"
github: "https://github.com/kikiisacat/HC-Macropad"
description: "A macropad with a custom PCB"
created_at: "2026-10-11"
total_time: "14h 16m"
---

# October 12, 2026
<!-- fabricate:entry 2947 -->

PCB Session 1

![](https://fabricate.hackclub-assets.com/845ae708f7e769eb519efc6a5147de9528d5968ac4d73a9a9b4d9fe6f8a4ba60/image-png/Screenshot%202026-10-12%20at%205.09.09%E2%80%AFPM.png)

**Total time spent: 2h 30m**

# October 13, 2026
<!-- fabricate:entry 2946 -->

PCB Session 3, Worked on PCB Wiring

![](https://fabricate.hackclub-assets.com/ea1dbd5fba33d6d12248e3ee9b2e1597a4f5f111a22fc35557e1f497f47e03c1/image-png/Screenshot%202026-10-12%20at%209.10.08%E2%80%AFPM.png)

**Total time spent: 1h 48m**

# October 14, 2026
<!-- fabricate:entry 2945 -->

Finished PCB + CAD

![](https://fabricate.hackclub-assets.com/e530e37d537a50c604b112244ccaeb22dd35bcd50c61d6b7fef9d120b7e2e1cf/image-png/Screenshot%202026-10-13%20at%208.01.12%E2%80%AFPM.png)

**Total time spent: 4h 46m**

# November 13, 2026: Polished the 3D model
<!-- fabricate:entry 2949 -->

I improved the CAD before resubmitting to fabricate in order to meet fabricate's higher standards. Improvements include rounded corners, new colors for all parts, dial caps, and a switchplate mounted under the halfway mark of the switches instead of above the switch.

![](https://fabricate.hackclub-assets.com/dbd278a8bfb7969bc28c1edd268d8c837bbcf474dbcb4f885138f80549e0a70f/image-png/image.png)

**Total time spent: 1h**

# November 13, 2026 (entry 2): Added Firmware
<!-- fabricate:entry 2954 -->

I had to make firmware for the macropad as fabricate requires it. Since the schematic used a MCP23017 to get more keys, I had to add a bunch of code to handle its behavior instead of just a keyboard.json.

![](https://fabricate.hackclub-assets.com/b2ffdcb0f5802073976af11a22810e901dca710d78a54e287ca86015baf7b521/image-png/image.png)

**Total time spent: 1h**

# November 27, 2026: Clarification
<!-- fabricate:entry 4064 -->

I plan to 3D print the keycaps, and I have spare switches at home from the earlier projects. I can also cover most of the parts (such as LEDs, the dials, and diodes) out of pocket since they aren't too expensive, as well as order the PCB myself to save on shipping, which is why I don't have any cart screenshots and the grant amount is 0.

![](https://fabricate.hackclub-assets.com/98f25fa2c144384b97e8f15f751f53f026f3a34c13a76c12d5447dcfce05f695/image-png/image.png)

**Total time spent: 12m**

# November 30, 2026: The build
<!-- fabricate:entry 4282 -->

I started out by sorting through my mouser order and parts at my house and picking out the parts that were needed for this project. Afterwards, I began hand soldering the smaller parts like resistors, capacitors, and RGB lights, which was pretty hard since I didn't have a hot plate, but I was finally able to understand how important flux was. Next, I assmebled the through hole parts like diodes, the XIAO RP2040, and the GPIO expander. While I assembled, my 3D printer was running and printing out the keycaps and case. After soldering everything besides the encoders and switches, an initial firmware flash showed that all the LEDs responded, which was a good sign.

![](https://fabricate.hackclub-assets.com/1269cf8b2a74d10c683d35f378d242198089948cfedaa10efbdf1f23f6ea6725/image-png/image.png)

However, when I went to assemble the OLED, I realized it was physically impossible to solder down the headers because the other side was blocked by the XIAO RP2040, which was impossible to take out with just a single soldering iron. Additionally, when the switchplate was printed out, I realized the OLED window was misaligned. The OLED also was impossible to source because I used the Hackpad footprint and I could not find it online, and because of these three reasons I decided to scrap the OLED. Also, the case 3D model was designed around a PCB where the RP2040 was not on headers, and since it was on headers I had to expand the case height a few millimeters, and I also forgot the USB-C hole on the case so I had to make it on the spot. The previous case I turned in also had triangular supports to hold up the switchplate but after soldering, I realized the switchplate could stand up on its own and the triangles are just getting in the way of me placing it down, so I decided to remove them as well. The old case also had heatset inserts, but I realized it was physically impossible to screw in the screws with the switchplate on, so I scrapped them for "guides" that could fit in the M2 hole and hold the PCB in place.

![](https://fabricate.hackclub-assets.com/007e56f8632e674b0725bd75af002e567646e685f3f2fa31ae380dd941233d81/image-jpeg/IMG_4938.jpeg)

In the end, I was able to make a decent looking macropad with LED functions and functioning dials/switches. I learned how to make basic PCBs, source parts, and how to solder SMD components with an iron from this project, and I also learned how flux fixes all my problems and how to use a solder sucker fast.

**Total time spent: 3h**
