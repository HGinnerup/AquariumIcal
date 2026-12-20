# AquariumIcal

Run an aquarium from a calendar.
An ESP32 downloads an iCalendar (`.ics`) feed, such as a Google Calendar, and switches lights, CO2, an LED strip and an automatic feeder when the events in it start and end.

The schedule is edited in any calendar app, from a phone or a browser, instead of in code or on timer switches.
Recurring events and one-off changes ("lights on later this Sunday") are made the way any calendar event is.

![A week of the Google Calendar that runs the tank: every day CO2, a morning LED-strip event, Light - Bright from 08:00 to 22:00, an evening LED-strip event from 18:00 to 23:00, and Feed at 19:00](docs/images/calendar-week.png)

![The tank beside a clock: as the clock turns 23:00:00, the tank's light goes off](docs/images/light-off-at-23.gif)

The first image above is a week of the Google Calendar that runs the author's tank; the second shows the tank at 23:00, when the evening `WS2815 - Full white` event ends and the LED strip goes off on the second ([video](docs/images/light-off-at-23.mp4)).
Everything readable on the computer screens in the clip, apart from the clock, is blurred.

![The desktop build's log: events from a test calendar are started and finished on time, and a light event that ends the second the next one begins is finished and started again at once](docs/images/desktop-run.png)

The image above is the desktop build run against a small test calendar.
The light that was already on at start-up is started at once, and CO2 starts and stops on time.
Where one `Light - Bright` event ends the second the next one begins, the end runs before the start, so the light stays on.
The calendar dump at the start of the log is left out, and the run was stopped after its last event.

## What it does

- Each event's title names an action: an event called `CO2` turns the CO2 relay on at its start and off at its end.
- A handler is registered per title, and one handler can drive a relay, a timed relay pulse, a WS2815 LED strip or any C++ function.
- Recurring events (`RRULE`) and time zones are expanded on the device, using the [uICAL](https://github.com/sourcesimian/uICAL) library.
- Firmware updates go over Wi-Fi (Arduino OTA), and the log is mirrored to serial and to a telnet port, so the device can stay mounted at the tank.

The setup in [`src/esp32/main.cpp`](src/esp32/main.cpp) is the author's own tank:

| Calendar event | Handler | Output |
| --- | --- | --- |
| `Light - Bright` | relay | GPIO 32 |
| `CO2` | relay | GPIO 33 |
| `Feed` | relay pulse of 5 seconds | GPIO 14 |
| `WS2815 - Full white` | LED strip colour | 144 WS2815 LEDs on GPIO 26 |
| `SystemReset` | restart the ESP32 | reloads the calendar |

## How it works

1. At boot the ESP32 joins Wi-Fi, sets its clock over NTP, and downloads the calendar over HTTPS, checking the server against a pinned root certificate.
2. [`IcalIterator`](src/common/icalIterator.h) walks the calendar's occurrences from now on, in time order, recurring events included.
3. [`IcalHandler`](src/common/icalHandler.h) keeps a small queue of upcoming start and end moments, sorted by time, and fills it lazily: it never expands more of the calendar than the next event.
4. The main loop runs every moment that is due, sleeps until the next one, and services OTA updates while it waits.
   Events already in progress at boot are started at once, so after a power cut the light comes back on instead of waiting for tomorrow.

What took care to get right:

- **Back-to-back events.** When one event ends at the second the next one starts, ends run before starts, so two back-to-back `Light - Bright` events leave the light on instead of switching it off at the boundary.
  Events with the same start time are ordered by title, so neither is dropped from the queue.
- **Edited recurring events.** uICAL ignored the `UNTIL` limit of a recurrence rule, so a recurring event that had been edited in Google Calendar fired twice.
  The fix is in [the author's fork of uICAL](https://github.com/HGinnerup/uICAL), which this project uses; it was offered upstream as [sourcesimian/uICAL#18](https://github.com/sourcesimian/uICAL/pull/18), which was closed without being merged.
- **Testing without hardware.** The scheduling code builds both for the ESP32 and for the desktop, where the calendar is fetched with `curl` and hardware handlers are replaced by test doubles.
  [GoogleTest](https://github.com/google/googletest) tests cover overlapping, recurring and same-day events against generated calendars and a real exported Google Calendar.

## Requirements

- An ESP32 board; the project targets the ESP32 DevKit V1 (`esp32doit-devkit-v1`).
- Relay modules and, optionally, a WS2815 LED strip, wired to the pins in the table above.
- [PlatformIO](https://platformio.org/), from the command line or the VS Code extension.
- A calendar with an iCalendar link the ESP32 can read without logging in, such as Google Calendar's "Secret address in iCal format".
- For the desktop build and tests: a C++17 compiler and `curl`.

## Setup

1. Copy the example configuration and fill it in:

   ```sh
   cp src/common/config_example.h src/common/config.h
   ```

   `config.h` holds the Wi-Fi name and password, the calendar URL, the time zone, the NTP servers, the hostname and OTA password, and the telnet port.
   It is not ignored by Git: do not commit it.
   Pick your own `OTA_PASSWORD`; anyone who knows it can flash the device from your network.
   The bundled root certificate (Google Trust Services GTS Root R1, valid until 2036) fits a Google Calendar URL; change it if your calendar is served elsewhere.

2. Name your calendar events after the handlers registered in `ical_setup()` in [`src/esp32/main.cpp`](src/esp32/main.cpp), and change the pins and handlers there to match your wiring.

3. Build and flash over USB, then watch the log:

   ```sh
   pio run -e esp32 -t upload
   pio device monitor -e esp32
   ```

4. Later updates can go over Wi-Fi; the hostname, port and password are read from `config.h`:

   ```sh
   pio run -e esp32_ota -t upload
   pio device monitor -e esp32_ota   # the log over telnet, if TELNET_PORT is set
   ```

## Tests

The tests run on the desktop, with no ESP32 attached:

```sh
pio test -e desktop
```

The desktop build also has its own [`main.cpp`](src/desktop/main.cpp): it downloads the calendar in `config.h` with `curl` and logs which events it would start and stop, and when, which checks a schedule before it reaches the tank.

```sh
pio run -e desktop
.pio/build/desktop/program
```

## Limits

- The calendar is downloaded once, at boot.
  Changes reach the device when it restarts; a recurring `SystemReset` event, for example every night, does that automatically.
- An empty or unreachable calendar at boot is not retried: the firmware stops with an error, and the desktop program crashes.
- The pins, handlers and event titles are set in code, so changing them means a new firmware build.
- The firmware uses about 98% of the ESP32's default app partition, which leaves little room for new features without a larger partition scheme.
- [`relayHandlerMaxTimed.h`](src/common/icalEventHandlers/relayHandlerMaxTimed.h) includes `RelayHandler.h`, while the file is `relayHandler.h`: the ESP32 build fails on case-sensitive file systems (Linux) until that include is corrected.
- A port to ESP-IDF has started on the `Switch-framework-to-espressif` branch; `main` uses the Arduino framework.

## About the project

A personal project by Henrik Ginnerup, built in 2025 to run the author's own aquarium.
It brings together embedded C++17 on the ESP32, networking (HTTPS with a pinned certificate, NTP, OTA updates, a telnet log), hardware control of relays and an LED strip, and recurring-event scheduling.
The scheduling logic is kept apart from the hardware so it can be tested on a desktop, and a bug found in the third-party calendar library was fixed in a fork rather than worked around.

## Credits

[uICAL](https://github.com/sourcesimian/uICAL) is by Source Simian, under the MIT licence; this project uses the author's fork for the `UNTIL` fix above.
[FastLED](https://github.com/FastLED/FastLED) drives the LED strip and [AsyncTCP](https://github.com/ESP32Async/AsyncTCP) the telnet server.

## License

[MIT](LICENSE).
