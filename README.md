# nora-hal-dspic33ak-timer

**NORA-HAL** — *Native On-chip Resource Assistant*

Small, readable Timer HAL for Microchip dsPIC33AK devices with the validated Timer1,
Timer2, and interrupt-register layout — part of **NORA-HAL**, a HAL family whose public
API is namespaced `nora_*` / `NORA_*`.

> Want to run it on hardware first?
> Start with [dspic33ak-hal-starter](https://github.com/sulaolab/dspic33ak-hal-starter),
> which vendors validated snapshots of the NORA-HAL repositories and
> provides a ready-to-build MPLAB X project for the dsPIC33AK Curiosity board.

> **This repository is a published snapshot, not the development tree.** Every
> file under `src/` is byte-identical to its counterpart in
> `dspic33ak-hal-starter`, which is in turn byte-identical to the audio-board
> project that runs these sources on hardware. Fixes flow *into* here from that
> validated tree — see [docs/nora_migration.md](docs/nora_migration.md).

This repository provides:

- a Timer1-based 1 ms monotonic tick HAL for timeout and heartbeat sources
- a Timer2-based 32-bit free-running high-resolution counter for profiling and
  short interval measurement

The goal is not to create a full timer framework, but to provide compact,
explicit, easy-to-review timer building blocks for evaluation, FAE demos, and
early software architecture experiments.

## Naming

The public API is `nora_*` / `NORA_*`. It replaces the `dspic33ak_*` /
`DSPIC33AK_*` namespace this repository used before 2026-08, and **there are no
compatibility aliases** — a consumer moving to this version renames its call
sites. For this module the rename is the *only* change to the code:
reverse-normalising the new sources reproduces the previous ones byte for byte,
so no signature, no behaviour and no register access differs.

The chip name survives in exactly two places, both deliberate:

* **Implementation file names** carry a backend tag: `nora_tick_timer_dspic33ak.c`
  is the dsPIC33AK backend of the processor-neutral `nora_tick_timer.h`. A second
  processor would add `nora_tick_timer_<tag>.c` beside it, not a second header.
* **Backend-private identifiers** inside those files (register-layer macros and
  statics), which no caller sees.

The tag is `_dspic33ak`, the device family this backend actually drives — not
`_dspic33a`, which is the *core* family name (dsPIC33A) and one level too
coarse. A dsPIC33CK backend would be tagged `_dspic33ck`: a different silicon
family (dsPIC33**C**), and never abbreviated to `_dspic33c`. On dsPIC33CK there
is no Timer1/Timer2 to drive at all — that family's timing comes from SCCP/MCCP —
so a CK backend of this module would be a different implementation behind the
same two headers.

## Status

### Original module validation

This is the validation the timer *logic* rests on. It was taken on the pre-NORA
`dspic33ak_*` API; the NORA refresh renamed identifiers without changing behaviour,
so it still applies byte-for-byte.

Validation target:

- Device: dsPIC33AK512MPS512
- Compiler: XC-DSC v3.31.01
- DFP: Microchip dsPIC33AK-MP DFP 1.3.185 or compatible
- Validation project: `dspic33ak-hal-starter`
- Validation branch: `hal-timer-integration`
- Validation commit: `8feb1e82ca61073a6d81397e2c9095e3ea83fafe`
- Standalone compile check:
  - `src/nora_tick_timer_dspic33ak.c` compiles for `33AK512MPS512` and
    `33AK128MC106`
  - `src/nora_high_res_timer_dspic33ak.c` compiles for `33AK512MPS512` and
    `33AK128MC106`

Integration regression checks in `dspic33ak-hal-starter`:

- 1 Hz heartbeat continued to run
- UART startup log continued to run
- I2C scan and I2C loopback continued to run
- CAN internal loopback / live timeout path continued to run
- RGB LED / switch demo continued to run
- Timer1 vector was application-owned and forwarded to the HAL handler
- Timer2 high-resolution counter initialized, advanced, and passed a 100 MHz
  conversion sanity check

Functional integration was validated. Absolute tick accuracy has not yet been
independently characterized with oscilloscope or logic-analyzer measurement.

### NORA refresh regression validation

The NORA rename added no logic, so the check that matters is that nothing regressed.
`dspic33ak-hal-starter` `docs/nora_hal_migration_analysis.md` §11e records a PASS run
of all 11 NORA-ised modules on PKOB4 `020085204RYN000057` (dsPIC33AK512MPS512, Device
ID `0xa77c`) on 2026-08-09.

Scope, stated plainly: the tick timer is what every timeout in that run is measured
against (I2C scan, console, CAN), and the 1 Hz heartbeat is the tick timer counting;
the high-resolution timer is used for profiling. Neither has a dedicated accuracy
measurement in that run, so the sentence above about oscilloscope characterisation
still stands. There is no build or test in this repository — it is sources only; see
[docs/nora_migration.md](docs/nora_migration.md) for the blob hashes.

## Supported Devices

Hardware validated:

- dsPIC33AK512MPS512

Register-level compatibility reviewed and compile checked:

- dsPIC33AK128MC106

`dsPIC33AK128MC106` is expected to be compatible by Timer1/Timer2 register
symmetry, but should be listed as hardware-validated only after a final HAL build
is tested on that target.

Other dsPIC33AK devices may require verification of the Timer1, Timer2, and
interrupt-symbol layout, especially `T1CON` / `TMR1` / `PR1`, `_T1IF`,
`_T1IE`, `_T1IP`, `T2CON` / `TMR2` / `PR2`, `_T2IF`, and `_T2IE`.

## Design Policy

This HAL is intentionally small.

- Timer clock frequencies are supplied by the caller.
- Clock tree and PLL setup are outside this HAL.
- The application owns interrupt vectors.
- The HAL owns Timer1 registers after successful tick timer init.
- The HAL owns Timer2 registers after successful high-resolution timer init.
- No busy-wait delay API is provided.
- No RTOS or scheduler dependency exists.
- No dynamic memory allocation is used.
- No XC-DSC / DFP bitfield types are exposed in the public API.

## Scope

In scope:

- Timer1-based 1 ms monotonic tick
- Timer2-based 32-bit free-running high-resolution counter
- Timeout callback source for other HALs and application code
- Short interval measurement and profiling with raw Timer2 counts
- Configurable Timer1 input clock
- Configurable Timer2 input clock
- Configurable Timer1 interrupt priority
- Default Timer1 interrupt priority macro
- Init / deinit
- Presence and initialized-state queries
- Application-owned interrupt forwarding for Timer1

Out of scope:

- RTOS software timers
- Busy-wait delay functions
- Capture / compare / PWM
- External pulse counting
- Gated timer mode
- Callback scheduler
- Generic multi-instance timer abstraction

## Files

```text
src/
  nora_tick_timer_dspic33ak.c
  nora_tick_timer.h
  nora_high_res_timer_dspic33ak.c
  nora_high_res_timer.h
docs/
  tick_timer_hal_design.md
  high_res_timer_hal_design.md
```

## Integration

1. Add the needed `src/*.c` files to the project.
2. Add `src/` to the compiler include path.
3. Include the required public header.
4. Supply the actual timer input clock in `timer_clk_hz`.
5. Define `_T1Interrupt()` in the application and forward it to
   `nora_tick_timer_irq_handler()` when using the tick timer.

## Basic Usage

The board/application code brings up the clock tree, then passes the actual
Timer1 input clock to the tick HAL:

```c
#include <xc.h>

#include "nora_tick_timer.h"

const nora_tick_timer_config_t tick_timer_config = {
    .timer_clk_hz = 100000000u,
    .irq_priority = NORA_TICK_TIMER_DEFAULT_IRQ_PRIORITY,
    .run_in_idle = false,
};

if (nora_tick_timer_init(&tick_timer_config) != NORA_TICK_TIMER_OK) {
    while (1) {
        Nop();
    }
}
```

`NORA_TICK_TIMER_DEFAULT_IRQ_PRIORITY` is a recommended convenience value
for the 1 ms tick. It is not a hardware requirement; applications can pass any
valid priority from 1 through 7 when their interrupt ordering requires it.

The application owns the Timer1 interrupt vector and forwards it to the HAL:

```c
void __attribute__((interrupt, context)) _T1Interrupt(void)
{
    nora_tick_timer_irq_handler();
}
```

Timeout users can pass the getter directly:

```c
.get_ms = nora_tick_timer_get_ms,
```

Use unsigned-difference timing for wraparound-safe intervals:

```c
uint32_t now = nora_tick_timer_get_ms();
if ((uint32_t)(now - previous) >= interval_ms) {
    previous = now;
}
```

The high-resolution counter is initialized separately:

```c
#include <xc.h>

#include "nora_high_res_timer.h"

const nora_high_res_timer_config_t high_res_timer_config = {
    .timer_clk_hz = 100000000u,
    .run_in_idle = false,
};

if (nora_high_res_timer_init(&high_res_timer_config) !=
    NORA_HIGH_RES_TIMER_OK) {
    while (1) {
        Nop();
    }
}
```

For ISR profiling, store raw counts in the ISR and convert later:

```c
/* ISR or measured path */
uint32_t start_count = nora_high_res_timer_get_count();

/* measured work */

uint32_t elapsed_count =
    nora_high_res_timer_elapsed_count(start_count);

/* Foreground/status path */
uint32_t elapsed_us_x10 =
    nora_high_res_timer_count_to_us_x10(elapsed_count);
```

## API Summary

Tick timer:

- `NORA_TICK_TIMER_DEFAULT_IRQ_PRIORITY` - recommended convenience value
  for `nora_tick_timer_config_t.irq_priority`.
- `nora_tick_timer_init()` - validate config, select prescaler, configure
  Timer1, clear the counter, enable the interrupt, and start Timer1.
- `nora_tick_timer_deinit()` - disable the interrupt, stop Timer1, clear
  Timer1 registers, clear the millisecond counter, and mark the HAL
  uninitialized.
- `nora_tick_timer_is_present()` - return whether the required Timer1 SFRs
  and interrupt symbols are present at compile time.
- `nora_tick_timer_is_initialized()` - return the internal initialized
  state.
- `nora_tick_timer_get_ms()` - return the current millisecond counter, or
  0 before successful init and after deinit.
- `nora_tick_timer_irq_handler()` - clear the Timer1 interrupt flag and
  increment the millisecond counter.

High-resolution timer:

- `nora_high_res_timer_init()` - configure Timer2 as a 32-bit free-running
  counter and start it.
- `nora_high_res_timer_deinit()` - stop Timer2, clear Timer2 registers, and
  mark the HAL uninitialized.
- `nora_high_res_timer_is_present()` - return whether the required Timer2
  SFRs and interrupt symbols are present at compile time.
- `nora_high_res_timer_is_initialized()` - return the internal initialized
  state.
- `nora_high_res_timer_get_count()` - return the raw Timer2 count, or 0
  before successful init and after deinit.
- `nora_high_res_timer_elapsed_count()` - return wraparound-safe raw count
  elapsed from a saved start count.
- `nora_high_res_timer_count_to_us()` - convert raw counts to integer
  microseconds, saturating to `UINT32_MAX` on overflow.
- `nora_high_res_timer_count_to_us_x10()` - convert raw counts to 0.1 us
  units, saturating to `UINT32_MAX` on overflow.
- `nora_high_res_timer_elapsed_us()` - return elapsed time from a saved
  count in integer microseconds.
- `nora_high_res_timer_elapsed_us_x10()` - return elapsed time from a saved
  count in 0.1 us units.

## Timer Ownership

Timer1 is reserved by the tick HAL after successful init.

The HAL does not define `_T1Interrupt()`. Consumer projects must provide the
interrupt vector and call `nora_tick_timer_irq_handler()` from it.

Timer2 is reserved by the high-resolution timer HAL after successful init. This
HAL does not enable Timer2 interrupts and does not define `_T2Interrupt()`.

## Timer1 Prescaler and Period Calculation

The tick HAL targets a fixed 1 kHz interrupt rate so that each counter increment
represents approximately 1 ms. The period is exact when the supplied Timer1
clock is evenly divisible by 1000.

Prescaler candidates are checked in this order:

```text
1:1, 1:8, 1:64, 1:256
```

The first candidate whose rounded count fits in the 32-bit `PR1` range is used:

```text
counts = round(timer_clk_hz / (prescaler * 1000))
PR1 = counts - 1
```

At 100 MHz Timer1 input:

```text
prescaler = 1:1
TCKPS = 0b00
PR1 = 99999
```

## Timer2 High-Resolution Counter

The high-resolution HAL configures Timer2 as an interrupt-free 32-bit
free-running counter:

```text
TCKPS = 0b00
PR2 = 0xFFFFFFFF
```

At 100 MHz Timer2 input, one count is 10 ns and a full 32-bit cycle is about
42.95 seconds.

Conversion helpers use 64-bit division. Results are truncated to the requested
unit and saturate to `UINT32_MAX` if the converted value does not fit in
`uint32_t`. Interrupt code should normally store raw counts and convert them
later in foreground/status code.

## Known Follow-Up

Before declaring the standalone repository production-ready, define the tick
error policy for input clocks that cannot generate an exact 1 ms period. The
current hal-starter validation uses 100 MHz Timer1 input, where the generated
period is exact.

## Notes

- This repository does not include Microchip DFP header files.
- This HAL is the timer layer only; clock setup belongs to the board/application.
- CMSIS or RTOS timer wrappers, if needed later, should live in separate layers.

## License

MIT No Attribution License (MIT-0). See [LICENSE](LICENSE).

Attribution is appreciated but not required.
