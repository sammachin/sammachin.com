---
author: sammachin
date: 2026-12-10 00:00:00+00:00
draft: true
title: E-paper dashboards with Node-RED, OpenDisplay and an Inky Frame
type: post
url: /posts/nodered-opendisplay-inky/
tags:
- node-red
- e-paper
- opendisplay
---

A couple of years ago I bought a Pimoroni Inky Frame with the idea of using it as a dashboard display for Node-RED. It's been lying around more or less unused ever since.

Then I saw the announcement that [OpenDisplay has joined the Open Home Foundation](https://www.openhomefoundation.org/blog/a-new-home-for-opendisplay/). [OpenDisplay](https://opendisplay.org) is an open protocol for e-paper displays. A display advertises itself over Bluetooth (and optionally WiFi), says what size it is and which colours it can show, and accepts a frame of pixels to draw. That filled in a lot of the gaps that had stopped me doing anything with the Inky: a standard way to find a display, ask it what it can do and send it an image, rather than writing all of that myself.

So I've ended up with two small projects that work together: a set of Node-RED nodes that draw an image and send it to any OpenDisplay display, and some MicroPython that turns the Inky Frame into an OpenDisplay display those nodes can talk to.

![The charts dashboard example on a 5.7" Inky Frame](/images/opendisplay/inky-frame-dashboard.jpg)

Home Assistant has an OpenDisplay integration, and there's a Python CLI, but I wanted to drive mine from Node-RED.

## node-red-opendisplay

[@sammachin/node-red-opendisplay](https://github.com/sammachin/node-red-opendisplay) adds three nodes:

- **opendisplay-device** is a config node for a display. Hit **Scan** to find it, then **Read settings from display** to pull in its resolution, colours and rotation.
- **render** takes an HTML template, fills it with values from `msg` using Mustache (`{{payload.temp}}`), renders it at the display's size, reduces it to the panel's colours and packs the frame. There's a **Preview** button in the editor so you can see what you'll get without waiting for an e-paper refresh.
- **send** uploads the frame and waits for the display to finish refreshing.

So the typical flow is just `inject → render → send`.

![A simple template on a 6-colour panel](/images/opendisplay/example-spectra6.png)

Laying out a screen in HTML is a lot nicer than pushing pixels around. By default the render node uses Satori, which is pure JS/WASM, so it runs fine on a Raspberry Pi and renders an 800x480 screen in about 150 ms. It only supports a subset of CSS (flexbox, no grid), so if you want the full thing you can switch to headless Chromium via puppeteer.

### Charts and gauges

Most things I want on a display are numbers, so the render node has chart helpers built in. They're Mustache sections that take JSON options and output SVG, so you don't need a function node to do the maths:

```html
{{#chart.gauge}}{"value": {{payload.temperature}}, "min": 0, "max": 40, "unit": "°"}{{/chart.gauge}}
{{#chart.sparkline}}{"values": "@payload.history", "width": 270, "height": 140}{{/chart.sparkline}}
```

There are gauges, rings, progress bars, bar charts and sparklines, and you can colour a value by range with `zones` (blue when it's cold, red when it's hot, and so on).

![A dashboard using every chart helper](/images/opendisplay/dashboard-example.png)

### Colours

E-paper panels only have a handful of inks, so for crisp output stick to pure black, white, red, yellow, blue and green. Anything else goes to the nearest ink or gets dithered (Floyd–Steinberg, Atkinson or Stucki). It handles black/white, BWR, BWY, BWRY, Spectra 6, 7-colour ACeP and greyscale panels.

### Bluetooth or WiFi

The nodes can send over Bluetooth (using noble) or, for displays that run the LAN server, over WiFi on TCP port 2446. WiFi uses ~4 KB chunks instead of ~230 byte ones, so it's a lot faster, and there's a **Scan network** button that finds displays over mDNS.

## inky-opendisplay

Most OpenDisplay hardware runs dedicated firmware. The Inky Frame is a Raspberry Pi Pico W with a 7-colour e-paper panel, five buttons with LEDs, and a real-time clock that can power the board back on, so it has everything it needs to speak the protocol in MicroPython.

[inky-opendisplay](https://github.com/sammachin/inky-opendisplay) is a MicroPython app that makes an Inky Frame behave as an OpenDisplay display. It runs on Pimoroni's stock Inky Frame MicroPython firmware, so there's nothing to compile: edit `od_settings.py` with your panel size and WiFi details, copy the `.py` files to the board, and reset it. The REPL prints its Bluetooth name (`OD` followed by six hex digits) and its IP address.

It supports:

- **Bluetooth**, advertising the way Home Assistant and the opendisplay.org web tools expect.
- **WiFi**, on port 2446, with mDNS announcements so Home Assistant and Node-RED can find it.
- **The 5.7" panel**, and the 7.3" 7-colour and Spectra 6 panels (the 7.3" ones are only tested in a simulator so far).
- **Battery and sleep**: it reports the battery voltage, and on battery it can power itself off and let the clock wake it up again a set number of minutes later.
- **Buttons and LEDs**: the five buttons show up in Home Assistant as event entities, and the button LEDs can be flashed by the host.

I've tested Bluetooth, WiFi and mDNS on a 5.7" frame. Battery, sleep, buttons and LEDs pass the simulator tests but still need a proper run on hardware, so treat those as experimental for now.

A couple of quirks are worth knowing about. The 5.7" panel takes about 32 seconds to refresh, and the app keeps Bluetooth and WiFi responding while it does. Uploads to the Inky are uncompressed (134 KB for a 5.7" frame), which is hundreds of chunks over Bluetooth, so use WiFi if you can.

## Putting them together

Once the Inky Frame is running and on your WiFi:

1. Install `@sammachin/node-red-opendisplay` from the palette manager.
2. Add an **opendisplay-device** config node, choose **WiFi / LAN**, and press **Scan network**. The Inky should show up as `OD……`. Then press **Read settings from display** to fill in the size and colours (600x448, 7-colour for the 5.7").
3. Import the `charts-dashboard` example (Menu → Import → Examples). It's already sized for 600x448, and it's what's on the frame in the photo at the top.
4. Point the render and send nodes at your display and deploy.

From there you can swap the example's sample data for whatever you have in Node-RED already: sensor readings, energy prices, train departures, the weather, your calendar. Put an inject node on a timer and the frame updates itself.

If you're running the Inky on battery with sleep turned on, it won't be listening most of the time, so an upload sent while it's off will just fail. You need to send while it's awake: it wakes every `SLEEP_MINUTES` and stays up for `WAKE_SECONDS` after each wake, which gives Node-RED a window to render and send. On USB power it never sleeps, so you can push whenever you like.

## Links

- [node-red-opendisplay on GitHub](https://github.com/sammachin/node-red-opendisplay)
- [inky-opendisplay on GitHub](https://github.com/sammachin/inky-opendisplay)
- [OpenDisplay](https://opendisplay.org)
