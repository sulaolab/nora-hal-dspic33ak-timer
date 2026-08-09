# NORA migration — where these sources come from (2026-08-09)

This repository used to be the place the Timer HAL was edited. It is not any more.
Since the NORA migration it is a **published snapshot**: `src/` is filled from
the tree that is actually built and run on hardware, and this file records which
tree, which commit, and how the equality was checked.

## The chain

```
dsp-sonora audio board project        the tree that runs on hardware
  main = 91adb63
        |  vendored, byte-for-byte
        v
sulaolab/dspic33ak-hal-starter        MPLAB X project, 11 HAL modules
  refactor/nora-hal = b70982d
        |  published, byte-for-byte
        v
sulaolab/nora-hal-dspic33ak-timer     this repository
```

Direction matters: it used to run the other way (the starter vendored *from* the
standalone repos). It was reversed because only the board project exercises the
code on silicon, so it is the only place a fix can be validated before it is
published. A fix made here and not upstream would be a fork.

## What the two commits did

| commit | what |
|---|---|
| `e218a12` | **rename only** — 4 files, all detected as R100 (100 % similarity). No byte of content changed, so the rename is reviewable on its own. |
| `280168c` | **content refresh** — the 4 renamed files plus `src/README.md` replaced with the starter's bytes. |

### The rename mapping

| before | after | why |
|---|---|---|
| `src/dspic33ak_tick_timer.h` | `src/nora_tick_timer.h` | public header: no chip in the name |
| `src/dspic33ak_tick_timer.c` | `src/nora_tick_timer_dspic33ak.c` | backend: tagged |
| `src/dspic33ak_high_res_timer.h` | `src/nora_high_res_timer.h` | public header: no chip in the name |
| `src/dspic33ak_high_res_timer.c` | `src/nora_high_res_timer_dspic33ak.c` | backend: tagged |
| `src/README.md` | *(unchanged)* | prose; identifiers inside were updated |

The tag is `_dspic33ak`, not `_dspic33a`. `dsPIC33A` is the *core* family name;
these files drive dsPIC33AK Timer1/Timer2 SFRs. A dsPIC33CK backend would be
`_dspic33ck` — a different silicon family (dsPIC33**C**), never shortened to
`_dspic33c`. Note that dsPIC33CK has no Timer1/Timer2 to drive at all (its timing
comes from SCCP/MCCP), so a CK backend of this module would be a genuinely
different implementation behind these same two headers. That is exactly the split
the naming is meant to make possible.

## Proof of identity with the upstream tree

Git blob hashes, this repository at `280168c` vs `dspic33ak-hal-starter` at
`b70982d`. Identical hash = identical bytes; git normalises EOLs into the blob on
both sides, so the CRLF working trees do not disturb the comparison.

| file | blob | bytes |
|---|---|---|
| `src/README.md` | `847eb25508c5` | 3846 |
| `nora_high_res_timer.h` | `10f865f4286b` | 2403 |
| `nora_high_res_timer_dspic33ak.c` | `07057be84a5f` | 3618 |
| `nora_tick_timer.h` | `5188de7a7330` | 1681 |
| `nora_tick_timer_dspic33ak.c` | `963f739e965e` | 4011 |

**5 of 5 identical.**

## What actually changed in the content refresh

Method: take each new file, reverse the naming (`nora_` → `dspic33ak_`,
`NORA_` → `DSPIC33AK_`, and strip the `_dspic33ak` backend tag from the file
names), and diff against the pre-rename blob. Whatever is left is *not* naming.

| file | +added | −removed | non-comment |
|---|---|---|---|
| `src/README.md` | 2 | 2 | +2 / −2 |
| `nora_high_res_timer.h` | — | — | pure rename |
| `nora_high_res_timer_dspic33ak.c` | — | — | pure rename |
| `nora_tick_timer.h` | — | — | pure rename |
| `nora_tick_timer_dspic33ak.c` | — | — | pure rename |

**All four source files reverse-normalise to their predecessors byte for byte:
4 of 4 pure rename.** For the code this migration is a rename and only a rename —
no signature, no behaviour, no register access, not one line of logic differs.

The 4 residue lines are all in `src/README.md`, and they are prose: the file
mentions the module's own file names, which the backend tag changed in a way the
`nora_`/`NORA_` substitution alone does not produce.

## Hardware evidence

There is no build or test in this repository — it is sources only. The evidence is
the upstream project's: `dspic33ak-hal-starter`
`docs/nora_hal_migration_analysis.md` §11e records a PASS run of all 11 NORA-ised
modules on PKOB4 `020085204RYN000057` (dsPIC33AK512MPS512, Device ID `0xa77c`) on
2026-08-09.

Scope, stated plainly: the tick timer is what every timeout in that run is
measured against (I2C scan, console, CAN), and the 1 Hz heartbeat is the tick
timer counting; the high-resolution timer is used for profiling. Neither has a
dedicated accuracy measurement in that run — absolute tick accuracy still has no
oscilloscope characterisation, as the README's Status section says. Since the
bytes are identical to the version this repository published before, the run is a
regression check on the rename rather than new validation of the timer logic.

## Consumer impact

* The public namespace changed from `dspic33ak_*` / `DSPIC33AK_*` to `nora_*` /
  `NORA_*` and **no compatibility aliases were added**. Call sites must be
  renamed; the substitution is purely textual.
* The `#include` names changed — see the rename mapping above.
* Nothing else. A consumer that applies the two textual substitutions and the
  new include names is done.
