# 32 × 12-Bit 6T SRAM in 65 nm CMOS

Transistor-level design, verification, and physical layout of a **384-bit SRAM macro** in Cadence Virtuoso.

## Architecture

- 6T SRAM bit cell
- 32 × 12 memory-cell array
- Row and column decoders
- Write driver
- Latch-type sense amplifier
- Read/write test benches and physical layout

## Verification

- Confirmed functional write-0, write-1, read-0, and read-1 behavior.
- Evaluated the butterfly curve and static noise margin against the reported minimum target.
- Measured delay and power for each read/write operation.
- Completed a full macro layout with a reported area of **4,909.98 µm²**.

## Reported cell-level measurements

| Operation | Delay | Power |
|---|---:|---:|
| Read 1 | 30.4 ps | 146 µW |
| Read 0 | 45 ps | 146 µW |
| Write 1 | 39.4 ps | 72.6 µW |
| Write 0 | 36 ps | 78 µW |

## Repository contents

- [`Design of a 32×12 bits 6T SRAM.pdf`](Design%20of%20a%2032%C3%9712%20bits%206T%20SRAM.pdf) — design report and results
- [`Asic_project.zip`](Asic_project.zip) — Cadence project database

## Technology

`Cadence Virtuoso` · `SRAM` · `65 nm CMOS` · `Memory Design` · `Physical Layout`

