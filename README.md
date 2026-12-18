# FPGA-Based SSD1306 OLED Interface

**Tang Nano 4K · Verilog HDL · I²C · 128 × 64 monochrome display**

This project implements a hardware-driven OLED interface using two Verilog modules. An OLED sequencing state machine initializes the SSD1306 and streams a predefined bitmap to its display memory through a custom serial transmitter. No microcontroller or soft-core CPU is required.

## Architecture

```mermaid
flowchart LR
    CLK[27 MHz clock] --> OLED
    subgraph FPGA[Tang Nano 4K]
      ROM[Zero data / constant bitmap ROM] --> OLED[OLED sequencer]
      OLED -->|Start, DCn, DATA| I2C[I2C transmitter]
      I2C -->|Busy| OLED
      OLED --> FPS[FPS indicator]
    end
    I2C -->|SCL, SDA| SSD[SSD1306]
    SSD --> PANEL[128 x 64 panel]
```

## Source files

| File | Module | Responsibility |
|---|---|---|
| [oled.v](oled.v) | OLED | Top-level controller, startup delay, command sequencing, bitmap selection and page/column counters |
| [i2c.v](i2c.v) | I2C | Byte serialization, clock timing, transaction state machine and busy handshake |
| [LICENSE](LICENSE) | — | MIT license |

The current RTL displays stored bitmap data; it does not implement a runtime font engine, Bresenham drawing engine or writable framebuffer.

## Hardware setup

| Component | Requirement |
|---|---|
| FPGA board | Sipeed Tang Nano 4K |
| Display | SSD1306 128 × 64 I²C OLED module, 7-bit address 0x3C |
| Clock | 27 MHz |
| Tools | Gowin EDA and Gowin Programmer |

The original wiring documentation specifies the following assignments. Verify them against the board schematic, I/O bank voltage and your Gowin constraints before programming.

| FPGA signal | OLED connection | Proposed FPGA pin |
|---|---|---|
| SDA | SDA | 39 |
| SCL | SCL | 40 |
| Power | VCC | 3.3 V, if supported by the module |
| Ground | GND | GND |

Use a common ground and ensure the module's bus pull-ups do not exceed the FPGA I/O voltage. The present transmitter uses actively driven outputs rather than compliant open-drain signaling; see limitations below.

## RTL interface

### OLED (top level)

| Port | Direction | Function |
|---|---|---|
| clk | Input | 27 MHz system clock |
| SCL | Output | Serial clock |
| SDA | Output | Serial data |
| FPS | Output | Frame-boundary indicator; not a numeric FPS measurement |

### I2C

| Port | Direction | Function |
|---|---|---|
| clk | Input | System clock |
| start | Input | Request one transaction when idle |
| DCn | Input | 0 = command, 1 = display data |
| Data[7:0] | Input | Payload byte |
| busy | Output | Transaction in progress |
| scl, sda | Output | Serial bus signals |

The transmitter captures the payload and DCn when accepting a request. The OLED sequencer waits for Busy to clear before issuing the next request.

## OLED initialization and refresh

At 27 MHz, the initial counter of 4,050,000 cycles provides approximately 150 ms of startup delay. The sequencer then sends the following bytes in order:

| Bytes | Purpose |
|---|---|
| AF | Display on |
| A6 | Normal display |
| 20, 02 | Select page addressing mode |
| 8D, 14 | Enable charge pump |
| 00, 10 | Set column address to zero |
| B0 + page | Select display page |

This is the sequence present in the RTL, not a comprehensive SSD1306 initialization recommendation.

The controller sends the low byte and then the high byte of each 16-bit memory word. After 128 bytes it advances the page counter. The 8-bit word address selects 256 words from each memory source: an all-zero source and a 4096-bit constant bitmap. Together they supply 1024 bytes per full display traversal.

## Display memory organization

The SSD1306 GDDRAM contains 1024 bytes arranged into eight pages of 128 columns. Each byte represents eight vertically adjacent pixels.

```text
             Column 0                 Column 127
Page 0       [8 pixels] ............. [8 pixels]  rows  0–7
Page 1       [8 pixels] ............. [8 pixels]  rows  8–15
  ...
Page 7       [8 pixels] ............. [8 pixels]  rows 56–63
```

## Serial transaction

```mermaid
flowchart LR
    IDLE[IDEL] --> START
    START --> ADDR
    ADDR --> CBYTE
    CBYTE --> DATA
    DATA --> STOP
    STOP --> IDLE
```

Each request sends three bytes, most significant bit first:

```text
START | 0x78 | ninth clock | control | ninth clock | payload | ninth clock | STOP
```

- 0x78 is the write address byte corresponding to the 7-bit address 0x3C.
- The implemented command control byte is 0x80; the data control byte is 0x40.
- T_WAIT = 135 corresponds to 5 µs at 27 MHz, targeting approximately 100 kHz SCL. Exact timing depends on FSM overhead.
- START is SDA falling while SCL is high; STOP is SDA rising while SCL is high.

## Build and program

1. Clone the repository: `git clone https://github.com/z-tejaswi/OLED-Interfacing.git`.
2. Create a Gowin EDA project for the exact Tang Nano 4K device fitted to your board.
3. Add oled.v and i2c.v as Verilog sources and select OLED as the top module.
4. Create or verify physical constraints for clk, SCL, SDA and FPS. Use the board schematic for the oscillator and any FPS test pin.
5. Add a 27 MHz clock timing constraint (approximately 37.037 ns period).
6. Run synthesis and place-and-route, inspect timing and I/O reports, and generate the bitstream.
7. Program the board using Gowin Programmer and inspect the display and bus signals.

## Verification checklist

These are proposed checks, not reported test results.

- Simulate the startup delay and command sequence.
- Check the Start/Busy handshake and transmitted byte order.
- Confirm page transitions every 128 payload bytes and address wrap after 256 words.
- Inspect SCL/SDA using a logic analyzer; verify address, control bytes and STOP timing.
- Check display orientation and bitmap mapping on hardware.

## Known limitations

The current I2C module drives SDA low during the ninth clock instead of releasing it and sampling the receiver's ACK. It therefore cannot detect NACK or confirm successful reception. SDA and SCL are output-only, so open-drain behavior, clock stretching and arbitration are not implemented. Both modules rely on initial register values; explicit reset logic is commented out. The bitmap is fixed at synthesis time. No measured refresh rate, resource utilization or timing closure is claimed here.

## Future work

- Implement open-drain SDA/SCL and ACK/NACK handling with error reporting.
- Add explicit reset and a parameterized clock divider and slave address.
- Add self-checking testbenches and board-specific constraints.
- Introduce burst writes to reduce per-byte protocol overhead.
- Implement a writable framebuffer, font ROM and hardware graphics primitives.
- Publish hardware measurements, synthesis utilization and timing reports.

## References

- [Sipeed Tang Nano 4K documentation](https://wiki.sipeed.com/hardware/en/tang/Tang-Nano-4K/Nano-4K.html)
- [NXP I²C-bus specification (UM10204)](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- Solomon Systech SSD1306 controller datasheet.

## Author and license

Tejaswi Sahu — FPGA and embedded systems project.

Released under the [MIT License](LICENSE).
