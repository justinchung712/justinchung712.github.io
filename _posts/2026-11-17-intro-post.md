---
title: "Day 1: Getting Started with Firmware"
last_modified_at: 2026-11-20T14:51:00-08:00
---

Hi! I'm Justin Chung, and I studied computer science during my time as an undergrad student at UCSB.
While working as an AI reviewer nowadays, I recently found myself picking up a newfound interest in firmware and embedded systems engineering.

There are no more assigned homework problems, projects, or exams to act as checkpoints for my growth, which is where this blog comes in!
Not only will I show you the cool things about firmware engineering I'll get to learn about, I'll also be making sure that I'm learning and improving my skills at a solid pace.

I also won't really be worrying too much about my writing style or how sophisticated my writing sounds here — the more important thing is getting to show you all the interesting things about embedded systems, microcontrollers, and all that fun stuff.
This also means absolutely no AI use whatsoever anywhere on this site, for authenticity.
Come along for the ride!

### Here's what went down today:

* Learned some STM32 basics:
  * Obtained an STM32 Nucleo-F446RE
  * Started a project from STM32CubeMX + STM32CubeIDE
  * Blinked the onboard LED and output messages via UART

---

## Key Concepts/Challenges

### UART

> #### Why did I specifically have to use `USART2` out of all the available UART peripherals?

Under the `connectivity` category in STM32CubeMX, `USART1`, `USART2`, `USART3`, `UART4`, `UART5`, and `USART6` were all listed as available UART peripherals. First off, what even is the difference between UART and USART? Well, I learned that UART is strictly asynchronous, while USART can be either synchronous or asynchronous. In my case, I was only really trying to output a simple "The LED is now on/off" message, so I only needed asynchronous capabilities, meaning either UART or USART would work. But that doesn't really help me narrow down the options.

Then I learned that I needed to read [the schematic of my board](https://www.st.com/resource/en/schematic_pack/mb1136-default-c04_schematic.pdf) to understand which UART peripheral to enable. That's because I wanted to read the UART messages via my Mac terminal, which my STM32 board was plugged into via USB. The onboard ST-LINK converts UART signals to USB-readable data, so I needed to figure out which parts of my board are connected to the ST-LINK.

I took a good first look at the schematic only to realize, _"Yeah, I have no idea what the heck I'm looking at."_

But that's okay because it's only day 1! I'll learn how to process this diagram soon. For now, I `Ctrl+F`’d to look for any mention of `UART` or `USART`, and here's what I found:

![UART to ST-LINK](/images/2026-11-17/uart-to-stlink.png){: .align-center}

![UART to Pins](/images/2026-11-17/uart-to-pins.png){: .align-center}

As you can tell from my (not) beautifully artistic annotations, the onboard USART transmitter and receiver are directly connected to the ST-LINK transmitter and receiver. And the USART transmitter + receiver are connected to pins PA2 and PA3 on the Nucleo board, respectively. In CubeMX, these pins had only the `USART2` peripheral available to be configured to them, which is why I specifically had to use `USART2` instead of `USART1`, `UART4`, or any of the other ones. See the pinout diagram of my board below.

<figure class="align-center" style="width: 600px">
  <img src="{{ '/images/2026-11-17/usart2-in-pinout.png' | absolute_url }}" alt="USART2 in Pinout Diagram">
</figure>

> #### What even is baud rate, and why did I have to set it to 115200?

While testing out the UART via the `screen` command on my USB-connected Mac, I was seeing only garbled text show up in my terminal output:

![Garbled UART](/images/2026-11-17/garbled-uart.png){: .align-center}

I discovered that this was because I made the mistake of simply running `screen /dev/cu.usbmodem1203` without specifying the **baud rate**. Baud rate is correlated with the bit rate for a data transmission. When I enabled UART on my STM32, the baud rate was set to 115200 bits per second, but my Mac terminal's `screen` command defaulted to 9600. Since they weren't aligned, the transmitted data showing up on my screen looked like that garbled text. Once I re-ran the command with the specified baud rate (`screen /dev/cu.usbmodem1203 115200`), the output correctly showed up:

![Un-garbled](/images/2026-11-17/ungarbled-uart.png){: .align-center}

<div class="tenor-gif-embed" data-postid="13149998112877672012" data-share-method="host" data-aspect-ratio="1.88636" data-width="100%"><a href="https://tenor.com/view/general-kenobi-obi-wan-star-wars-thats-better-gif-13149998112877672012">General Kenobi Obi Wan GIF</a>from <a href="https://tenor.com/search/general+kenobi-gifs">General Kenobi GIFs</a></div> <script type="text/javascript" async src="https://tenor.com/embed.js"></script>

---

And that was all for today. On Day 2, I'll be learning all about RTOS - what it is, what it's for, and how to configure it on my STM32 NUCLEO-F446RE board. Stay tuned!

J