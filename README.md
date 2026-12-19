# RP2040 Bare-Metal Hardware Validation Lab

<p align="left">
  <strong>English</strong> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Platform](https://img.shields.io/badge/Platform-RP2040-c51a4a?logo=raspberry-pi)
![Language](https://img.shields.io/badge/Language-C%20%2B%20Assembly-00599C?logo=c)
![License](https://img.shields.io/badge/License-MIT-blue)
[![Build](https://github.com/StheffannyNAlves/Uart-baremetal-rp2040/actions/workflows/build.yml/badge.svg)](https://github.com/StheffannyNAlves/Uart-baremetal-rp2040/actions/workflows/build.yml)

> Bare-metal RP2040 technical baseline developed without the Pico SDK as the preparatory phase for an RP2040-based SWD firmware acquisition probe ([Project Dolos — SWD Forensic Extractor](https://github.com/StheffannyNAlves/swd-forensic-extractor)).

---

## Why this repository exists

This repository documents Phase 0 of a larger project: building a Raspberry Pi Pico-based probe to communicate with another RP2040 over SWD, control its execution, and acquire its flash firmware in a controlled and documented manner.

Before implementing that probe, it was necessary to validate the underlying technical foundation. That meant operating the RP2040 strictly bare-metal—with no intermediate libraries and explicit control over boot, memory layout, runtime, clocks, GPIO, and UART.

The goal of this phase was not to build the final tool, but to prove—with functional and electrical evidence—that the microcontroller's core subsystems could be initialized, configured, and observed directly through memory-mapped registers.

In practice, this repository records the consolidation of that baseline: an architectural and hardware-level validation of the RP2040 that serves as the foundation for the next phase of the project.

---

## What was validated

| Subsystem | Implementation | Evidence |
| --- | --- | --- |
| Boot chain | `BootROM → boot2 → Reset_Handler → main()` | Execution confirmed |
| Linker script | Explicit FLASH and RAM layout, VMA/LMA separation | `readelf`, `objdump` |
| Runtime (`crt0`) | Stack setup, `.data` copy, `.bss` zero-init in Assembly | Memory inspection |
| Clock tree | 12 MHz XOSC, manual `clk_ref` and `clk_sys` selection | UART operation |
| GPIO via SIO | Atomic `GPIO_OUT_SET`/`CLR` registers | Observed signal |
| Bare-metal UART | `FUNCSEL`, `IBRD`/`FBRD`, TX/RX FIFOs | Serial terminal + logic analyzer |
| PADS | Pull-up, Schmitt trigger, floating line mitigation | Logic capture |

---

## Validated architecture

### Boot flow

```text
BootROM (internal ROM)
  └→ boot2 (256 bytes at 0x10000000 — second stage)
       └→ Reset_Handler (Assembly crt0)
            ├── initializes stack pointer
            ├── copies .data from FLASH to RAM
            ├── zero-initializes .bss
            └→ main()
```

### Memory model

```text
FLASH (0x10000000)
├── 0x10000000  .boot2       (256 bytes — injected via .incbin)
└── 0x10000100  .text        (code — executed in place from FLASH)
                .rodata      (constants)
                .data (LMA)  (mutable data — stored in FLASH)

RAM (0x20000000)
├── .data (VMA)   (copied from FLASH by crt0)
├── .bss          (zeroed by crt0)
└── stack         (grows downward)
```

The separation between **VMA** (execution address) and **LMA** (load/storage address in the image) was verified by inspecting the ELF sections with `readelf -S` and confirming that `crt0` properly copied `.data` to RAM before calling `main()`.

### Clock tree

```text
XOSC (12 MHz external crystal)
  └→ clk_ref  (manually selected via CLKSRC)
       └→ clk_sys (routed to peripherals)
```

XOSC stabilization is explicitly polled via the `STABLE` status bit before proceeding; without this wait, the UART would run on an inaccurate clock and produce corrupted frames.

---

## Project structure

```text
Uart-baremetal-rp2040/
├── src/
│   ├── start.s          ← Reset_Handler: minimal crt0 in Assembly
│   ├── main.c           ← application: clock tree, GPIO, UART
│   └── boot2_final.S    ← second-stage boot (injected via .incbin)
├── linker/
│   └── memmap.ld        ← linker script: sections, symbols, VMA/LMA
├── tools/
│   ├── boot2.bin        ← precompiled boot2 binary
│   └── uf2conv.py       ← BIN → UF2 converter
├── docs/
│   ├── uart-echo.gif    ← evidence 1: interactive serial communication
│   ├── uart-waveform.png ← evidence 2: TX/RX logic analyzer capture
│   └── testecomloopback.png ← evidence 3: physical loopback test
└── .github/workflows/   ← automated build CI pipeline
```

---

## Building from source

### Requirements

| Tool | Tested version |
| --- | --- |
| `arm-none-eabi-gcc` | 13.2 |
| `cmake` | ≥ 3.13 |
| `ninja` | any |
| `python3` | ≥ 3.8 |

### Build

```bash
git clone https://github.com/StheffannyNAlves/Uart-baremetal-rp2040.git
cd Uart-baremetal-rp2040

cmake -S . -B build -G Ninja
cmake --build build --verbose
```

### Generated artifacts

```text
build/
├── firmware.elf   ← inspect with readelf / objdump
├── firmware.bin   ← raw binary image
└── firmware.uf2   ← drag-and-drop image for Pico BOOTSEL mode
```

### Converting to UF2

```bash
python3 tools/uf2conv.py -c build/firmware.bin -b 0x10000000 -f 0xe48bff56 -o build/firmware.uf2
```

### Serial testing

```bash
# Linux
picocom -b 115200 /dev/ttyUSB0

# List available serial ports
ls /dev/ttyUSB* /dev/ttyACM*
```

---

## Validation methodology

Validation was carried out incrementally, isolating each subsystem before integrating it with the next.

### Strategy

```text
1. Static ELF inspection (readelf, objdump)
     └→ verify sections, addresses, and symbols
2. Memory layout validation
     └→ verify VMA/LMA alignment with the linker script
3. UART TX test (TX → terminal)
     └→ verify baud rate and frame integrity
4. UART RX test (RX without loopback)
     └→ verify clean idle-high line after PADS configuration
5. Physical loopback test (TX → RX)
     └→ isolate FIFOs and verify timing integrity
6. Logic analyzer capture
     └→ verify start bit, data bits, stop bit, and bit timing
```

---

## Experimental evidence

### Evidence 1 — Interactive serial communication

The RP2040 running bare-metal firmware in echo mode, connected to an external terminal via `picocom`. The string `UART` appears on the terminal, confirming that the chip booted cleanly, configured the UART peripheral, and transmitted data through direct FIFO register access.

**Configuration:** `115200 8N1`, no flow control, no physical loopback.

![Interactive serial communication validation](./docs/uart-echo.gif)

---

### Evidence 2 — Wire-level signal integrity

Direct TX and RX capture with a Hantek 6022BL logic analyzer (DSView), without physical loopback and without an external driver on the RX line. The DSView UART protocol decoder decodes the transmitted bytes and confirms:

- start bit, 8 data bits, and stop bit consistent with `8N1`
- TX operating at the expected baud rate
- RX stabilized at logic high after enabling pull-up and Schmitt trigger in the PADS registers

> **Note:** the RX line floated before PADS configuration, causing garbage bytes to be received. Fixing this required enabling the internal pull-up and Schmitt trigger directly through `PADS_BANK0` registers, with no SDK.

![Logic analyzer capture of TX and RX lines](./docs/uart-waveform.png)

---

### Evidence 3 — FIFO validation via physical loopback

TX wired directly to RX. The RP2040 transmitted `"Sthe\r\n"` and verified local reception byte by byte. The capture confirms:

- consistent mirroring between TX and RX with minimal delay
- simultaneous TX and RX FIFO operation without dropped bytes
- bit timing consistent with `115200 8N1`
- identical decoded bytes on TX and RX matching the transmitted string

![UART physical loopback capture](./docs/testecomloopback.png)

---

## Identified limitations

### UART throughput bottleneck

An `8N1` frame uses 10 physical bits per payload byte. At `115200 bps`:

```text
effective throughput = 115200 / 10 = 11,520 bytes/s ≈ 11.25 KB/s
time for 2 MB        = 2,097,152 / 11,520 ≈ 182 seconds (~3 minutes)
```

This is **3× slower than the 60-second target** for forensic flash acquisition. In addition:

- UART is more susceptible to noise over longer cables
- there is no suitable native flow control for high-volume transfers
- software-managed handshaking adds latency overhead

### Conclusion

UART worked well as a diagnostic and validation channel, but it is unsuitable as the primary transport for the final forensic acquisition goal (2 MB in under 60 seconds).

---

## Lessons learned and architectural impact

Every decision in the main project's hybrid architecture stems directly from this phase.

**Atomic SIO registers:** validated here with GPIO and UART. The same principle applies to SWD in the main project—using `GPIO_OUT_SET`/`CLR` rather than `gpio_put()` because read-modify-write sequences are unsafe in interrupt-driven contexts.

**SDK vs. bare-metal boundary:** the Pico SDK was deliberately excluded here to understand what happens underneath. With that clarity, the split in the main project became straightforward: SDK for USB transport (non-real-time), bare-metal register access for SWD pins (microsecond-sensitive timing).

**UART for diagnostics, USB for transport:** the throughput calculation above provides the quantitative justification for adopting TinyUSB CDC in the main project rather than making an arbitrary choice.

---

## Relationship with the main project

This repository is **Phase 0** of a two-project sequence:

```text
Uart-baremetal-rp2040 (this repository — completed)
 ↳ Goal: Map RP2040 hardware internals and validate direct register manipulation (SIO) without SDK abstractions.
 ↳ Outcome: Consolidated technical baseline (atomic I/O and timing control) enabling the forensic probe project.

swd-forensic-extractor (Project Dolos — Bare-Metal Forensic Probe, in development)
 ↳ Goal: Acquire firmware over SWD with verifiable data traceability, without relying on generic debug libraries.
 ↳ Planned architecture: Manual SWD physical layer (ARM Assembly bit-banging), static O(1) error-policy LUT (no heap), and host-mirrored FSM.
 ↳ Planned traceability & validation: Safe-Read policy, incremental per-block (64 KB) SHA-256 hashing, and structured session logging.
 ↳ Target outcome: An auditable, controlled firmware extraction probe built on the Phase 0 baseline.
```

→ **[View main project: Project Dolos](https://github.com/StheffannyNAlves/swd-forensic-extractor)**

---

## References

- [RP2040 Datasheet](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf) — §2.3.1 (SIO), §2.15 (Clocks), §4.2 (UART), §4.7 (Watchdog)
- [ARMv6-M Architecture Reference Manual](https://developer.arm.com/documentation/ddi0419/latest) — reset vector, memory model
- [GNU LD Manual](https://sourceware.org/binutils/docs/ld/) — linker scripts, VMA/LMA, sections

---

*Developed by [Stheffanny N. Alves](https://github.com/StheffannyNAlves)*
