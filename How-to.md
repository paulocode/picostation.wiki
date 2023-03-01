- Assemble [PCB](https://github.com/paulocode/picostation_pcb)

- Solder <a href="https://github.com/x-station/xstation-releases">Xstation QSB</a> (including pin lifting) or <a href="https://mmmonkey.co.uk/xstation-sony-playstation-install-notes-and-pinout/">Slow Solder Board</a>

- Double / triple check <a href="https://mmmonkey.co.uk/xstation-sony-playstation-install-notes-and-pinout/">each connection</a>, from the alt-point to the FFC connector point on the picostation board, <a href="https://ibb.co/mDNDc8C">PCB pinout</a>

- <a href="https://shawnhymel.com/2096/how-to-set-up-raspberry-pi-pico-c-c-toolchain-on-windows-with-vs-code/">Compile</a> code, or use latest <a href="https://github.com/paulocode/picostation/releases">release</a>

- Upload picostation.uf2 to your Raspberry Pi Pico (press Bootsel while you plug usb cable)

- Drop your bin/cue files in the root of your SD Card (named UNIROM.bin / UNIROM.cue | UNIROM.cue must point to UNIROM.bin)

- Insert SD Card into PCB

- Close the lid

- Boot your PS1, Enjoy