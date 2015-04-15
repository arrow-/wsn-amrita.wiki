WSN@Amrita
==========
This project was started in Dec 2014 to provide a software abstraction over the Arduino and XBee for performing <acronym title="Wireless Sensor Networks"><span class="caps">WSN</span></acronym> Research. The libraries are based on the [Arduino](https://github.com/arduino/) project. We have also developed a [General Purpose Serial-Monitor] in python for debugging and interactions.

We provide a very primitive abstraction, there are very few features, hence it is very lightweight. We believe the abstraction should not get in the way of using the hardware. The programmer should still have (almost) full access to the hardware. So only those modules which are absolutely required in the WSN domain are provided,
* **Timer** (using `TIMER2`)
* **Serial** Communication (USART, to simplify use of the XBee and user defined network protocol)

The following are under construction,
* **Scheduler**, simplifies use of the timer-module.
* **Robust-Serial**, provides error-checking, and options for correction.

Future Plans
------------
Once the abstraction is complete, we will use these boards to practically test various algorithms on networking, localisation, etc. that have only been simulated on NS2 or other WSN - specific simulators.

***
###Notes
The only parameter that cannot be soundly monitored is 'Power Consumption'. This is the trade-off we made to build a low-cost sensor network. See the [Why Arduino?] page.

The library has been tested on ATmega8 and ATmega128 based Arduino Boards, though in theory *(ie, in the code)* we support all boards. See the [Supported Boards] page.

