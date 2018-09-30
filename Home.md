## Ideas

- Add a wireless switch functionality and enable deep sleep. [ESP8266 can go to deep sleep and pull `GPIO16` low when the sleep timer is up](https://www.losant.com/blog/making-the-esp8266-low-powered-with-deep-sleep). Connect GPIO16 to `RESET`.