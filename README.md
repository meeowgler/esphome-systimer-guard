# systimer_guard for ESPHome

An ESPHome external component that works around the ESP32-C6 SYSTIMER fault described in
[espressif/esp-idf#19036](https://github.com/espressif/esp-idf/issues/19036): on some chips,
the counter behind `esp_timer` (SYSTIMER counter 0) suddenly loses minutes to hours, and its
snapshot handshake can wedge.

**Status: experimental.** It has corrected 34 real events on 3 boards so far (see [Results](#results)).
Use it only if your C6 boards show the symptoms below, and please report how it behaves.

## Related work

[danjurgens/esp32c6-systimer-backstep](https://github.com/danjurgens/esp32c6-systimer-backstep)
(GPL-3.0) is where this fault was pinned down: a bare ESP-IDF reproducer, the register-level
analysis showing the bit-clear signature, a ledger of verified events, and its own ESPHome
`clock_guard` and `loop_watchdog` components, which have absorbed real events in production
since September 2026. **If you want the established option, use that one.**

This component was written independently, and was called `clock_guard` until 25 October 2026;
it was renamed to avoid confusion with danjurgens' component of that name. The main
differences: it compares the two SYSTIMER hardware counters directly, every 1 ms, with
interrupts off, rather than `esp_timer` against the FreeRTOS tick count; its counters reset at
boot instead of persisting in NVS; and it has no correction cap, since a backward step can
never be larger than the counter's own value.

## Results

- **25 October 2026, first real event:** on the board that had stalled most (20 times in 17
  days), `esp_timer` lost 2667.577 s (44.5 min). That is exactly bits 28, 29, 30, 31, 32 and 35
  of the 16 MHz counter cleared at once. The guard put the time back within its 1 ms check, and
  the board's 60-second uptime reports carried on without a gap; before the guard, the same
  fault silenced the board for the time lost. Counter 1 did not move backward.
- **26 October 2026:** the same board lost 1149.239 s (19.2 min), bits 27, 30 and 34.
  Corrected with no gap.
- **27 October 2026:** a board that had never shown a stall lost 4.079 s, bits 18 and 21 to 25.
  Events this small were invisible before: a few seconds' silence in a 60-second report never
  looked like a stall.
- **27 October 2026, Wi-Fi power saving off:** to see whether modem sleep sets the fault off, the
  worst board was switched to `power_save_mode: NONE`. Seven and a half hours later it lost
  1166.016 s (19.4 min), bits 27, 28, 30 and 34, corrected with no gap. A diagnostic sensor
  reading `esp_wifi_get_ps()` confirmed on 28 October that the driver keeps NONE with Bluetooth
  running (ESPHome logs a refused setting only at verbose level, so this needed checking). So on
  this board modem sleep is not the trigger; turning it off only avoids the Wi-Fi hang described
  under [Limits](#limits).
- **30 October 2026:** a third board, which had stalled once before the guard, lost 205.521 s,
  bits 26, 30 and 31. The worst board lost 71.303 s (bits 26 and 30), and the 27 October board
  0.491 s (bits 19 to 22).
- **31 October 2026, the largest so far:** the worst board lost 244813.13 s (68.0 hours), bits
  36, 39, 40 and 41. Without the guard it would have gone quiet for almost three days. Going by
  its uptime at the time (about 253,600 s), bit 37 was also set and survived, so this was not a
  whole bit group cleared. That is worked out from the loss, not from a raw capture.
- **2 November 2026:** the worst board had five events, of about 4.20 s, 2998.91 s, 2.92 s,
  2.09 s and 1858.06 s. Their bits can't be named: these losses come from the `time_recovered`
  total, a 32-bit float that only resolves about 0.02 s once it passes 245,000 s. The
  `last_event` sensor records exact raw values instead.
- **Below bit 26:** the 4.079 s and 0.491 s events lie entirely below bit 26, outside the two
  bit groups (26 to 35 and 36 to 51) seen in the raw captures on the upstream issue.
- **Since 3 November 2026** the worst board runs with `load_canary` and `last_event` (see
  [Options](#options)), to record raw values for the upstream issue.
- **4 November 2026, first raw captures, all on the worst board.** Counter 0 lost time three
  times. The load registers held the canary each time, and none of its bits turned up:
  - 67.109 s: only bit 30 cleared; bits 27, 33, 34 and 35 in the same group stayed set.
  - 1547.698 s: bits 26 to 35 all cleared (26, 30, 31, 32 and 34 were set).
  - 4261.413 s: bits 26 to 35 all cleared (29 to 35 were set).

  Had the 26-to-35 group been loaded from the load registers, it would have come back with the
  canary's bits 26, 29, 31, 32 and 34 set. It came back zero, so these were clears, not
  spurious loads, and the first was not a whole group.
- **4 November 2026, counter 1 loses time too.** Two captures first logged as `ahead` (35 ms
  and 94 ms) were counter 1 losing time, not counter 0 jumping forward. When counter 1 loses
  time, the FreeRTOS tick waits for it to count back up to its next alarm, so between two checks
  counter 1 still moves 1 ms while counter 0 moves the real time; counter 1 never looks as if it
  went backward. The first lost exactly bits 15 and 19 (557,056 ticks, to within 80 ticks); the
  second about 94 ms, which fits bits 0 to 20 cleared. Since 4 November the guard reads the RTC
  timer as a third clock to tell the two cases apart, and counts these as tick counter jumps.
- **5 November 2026, all on the worst board.** Counter 0 lost time five times. Four were whole
  groups: 2118.124 s, 2755.658 s, 1975.517 s and 2378.170 s, each with bits 26 to 35 all
  cleared and the canary absent. The fifth, 1.049 s, cleared only bit 24: the first raw capture
  of an event below bit 26. Counter 1 lost 66 ms, 123 ms and 46 ms, and the RTC check named
  all three correctly (the RTC timer measured 66.7, 124.0 and 46.6 ms between the two checks).
- **6 and 7 November 2026, worst board.** Counter 0 lost 1577.058 s and 880.804 s (bits 26 to 35
  all cleared), 553.648 s (only bits 28 and 33 cleared; 27, 29, 32 and 34 stayed set) and
  158913.790 s, 44.1 hours, with bits 36 to 51 all cleared. That last one is the first canary
  capture in the upper group: the canary would have set bits 37, 39, 40, 42, 45, 47, 48 and 50
  there, and they came back zero. Counter 1 lost 160 ms, 35 ms, 3 ms and 160 ms.
- **Counter 1 confirmed independently.** On 8 November danjurgens reported a 35 ms counter 1
  loss on his testbed, caught by a GPTimer witness on the crystal while counter 0 stayed in step.
- **8 to 11 November 2026, worst board.** Counter 0 lost time 8 more times. Seven were captured:
  five whole clears of bits 26 to 35, one of bit 26 alone (4.194 s) and a second of bit 24 alone
  (1.049 s). Counter 1 lost time 10 more times, from 33 to 256 ms.
- **Wi-Fi transmit power is the trigger on our worst board.** On the upstream issue caiobrm
  found that affected C6FH4 boards fail within minutes at the default 20 dBm (runs first
  reported as 21 dBm were capped at 20 by the driver) and stay clean at 15 dBm. At 20 dBm our
  worst board lost time 33 times in 6.2 days (16 on counter 0, 17 on counter 1). Set to 15 dBm
  (`output_power: 15dB` under `wifi:`) on 11 November, with nothing else changed, it ran 74
  hours with none, where about 16 were due. Bluetooth reception didn't change.
- **To 14 November 2026:** 34 real events on counter 0 on 3 of 12 boards since the guard went on
  all of them on 25 October, all corrected; 30 were on the worst board. Counter 1 lost time 19
  times, all on the worst board. None since its transmit power was lowered. No stalls and no
  snapshot recoveries.
- **To 21 November 2026, all 12 boards at 15 dBm.** The worst board ran 10 days at 15 dBm with
  no events on either counter, where about 50 were due at its old rate. The other 11 boards
  moved to 15 dBm on 15 November and had none in 6 days, though they were rarely hit at 20 dBm
  either (one event between them from 5 to 15 November). Devices heard across the fleet went
  down about 2%. The canary test ended on 17 November; the canary never showed up in counter 0.

  The raw captures (counter values in 16 MHz ticks):

  ```
  lost 67.109 s;   u0 0x0001e49ebf020 -> 0x0001e09ec2ea0; u1 0x0001e49eb6b95 -> 0x0001e49ebaa15; load 0x5a5a5a5a5a5a5
  lost 1547.698 s; u0 0x00055c4acf705 -> 0x0005000ad356a; u1 0x00055c4ac7329 -> 0x00055c4acb196; load 0x5a5a5a5a5a5a5
  lost 4261.413 s; u0 0x0008fe3bc4452 -> 0x0008003bc826f; u1 0x0008fe3bbc1bc -> 0x0008fe3bc0016; load 0x5a5a5a5a5a5a5
  ahead 0.035 s;   u0 0x000ef9fe908a1 -> 0x000ef9ff1c789; u1 0x000ef9fe88795 -> 0x000ef9fe8c62d; load 0x5a5a5a5a5a5a5
  ahead 0.094 s;   u0 0x000fa551fb884 -> 0x000fa5536da36; u1 0x000fa5516b796 -> 0x000fa5516f68b; load 0x5a5a5a5a5a5a5
  lost 2118.124 s; u0 0x00067e56a8283 -> 0x00060016ac1dc; u1 0x00067e569fd97 -> 0x00067e56a3cd6; load 0x5a5a5a5a5a5a5
  tick counter lost 0.066 s; u0 0x0000a2e12d1c8 -> 0x0000a2e232112; u1 0x0000a2e124c97 -> 0x0000a2e128b6a; rtc 66.7 ms
  tick counter lost 0.123 s; u0 0x0000c9eeea2d5 -> 0x0000c9f0cf40c; u1 0x0000c9ede0d97 -> 0x0000c9ede4c6b; rtc 124.0 ms
  lost 2755.658 s; u0 0x0001a44dfa697 -> 0x0001000dfe516; u1 0x0001a44b0ff97 -> 0x0001a44b13e16; load 0x5a5a5a5a5a5a5
  lost 1975.517 s; u0 0x000275fda2955 -> 0x0002003da67d5; u1 0x000275fab8296 -> 0x000275fabc117; load 0x5a5a5a5a5a5a5
  lost 2378.170 s; u0 0x00048def1cb02 -> 0x0004002f20943; u1 0x00048dec324aa -> 0x00048dec36317; load 0x5a5a5a5a5a5a5
  tick counter lost 0.046 s; u0 0x0004f9b79c5d2 -> 0x0004f9b852688; u1 0x0004f9b4b1fca -> 0x0004f9b4b5e1f; rtc 46.6 ms
  lost 1.049 s;    u0 0x00069d943d2b4 -> 0x00069d844111f; u1 0x00069d90a0b16 -> 0x00069d90a49ab; load 0x5a5a5a5a5a5a5
  lost 1577.058 s; u0 0x00115e3c7d90e -> 0x0011003c8178e; u1 0x00115e38e1397 -> 0x00115e38e5217; load 0x5a5a5a5a5a5a5
  lost 553.648 s;  u0 0x0014738a132f3 -> 0x0014528a1711f; u1 0x0014738676dc8 -> 0x001473867ac2a; load 0x5a5a5a5a5a5a5
  tick counter lost 0.160 s; u0 0x001702ce0bd6c -> 0x001702d0803b6; u1 0x001702ca6f517 -> 0x001702ca733ea; rtc 160.6 ms
  tick counter lost 0.035 s; u0 0x00171b26929e9 -> 0x00171b271e0c3; u1 0x00171b2085a97 -> 0x00171b2089916; rtc 35.7 ms
  lost 880.804 s;  u0 0x001b34892d2e8 -> 0x001b00093115d; u1 0x001b348298c20 -> 0x001b34829ca97; load 0x5a5a5a5a5a5a5
  tick counter lost 0.003 s; u0 0x00220b3c11f7b -> 0x00220b3c1fdfa; u1 0x00220b357da17 -> 0x00220b3581896; rtc 3.6 ms
  lost 158913.790 s; u0 0x0025f9f9bda5d -> 0x0000f9f9c18dc; u1 0x0025f9f31f597 -> 0x0025f9f323417; load 0x5a5a5a5a5a5a5
  tick counter lost 0.160 s; u0 0x002a34f50ea67 -> 0x002a34f7857b2; u1 0x002a34ee70696 -> 0x002a34ee7456b; rtc 161.8 ms
  ```
- Simulated 600 s jumps (see [Testing it](#testing-it)) are corrected to the millisecond.
- A simulated wedged handshake (`simulate_wedge()`) ends in an abort about a second later, and
  the board restarts with an `Abort` crash record and reset reason "exception/panic".

## Symptoms

`esp_timer`, and with it ESPHome's `millis()`, uptime and scheduler, steps backward. ESPHome's
next scheduled run is then due at a time the clock has to count back up to, so:

- every `update_interval` sensor (uptime, debug, Wi-Fi signal) goes quiet for exactly the time
  that was lost, often 15 minutes to several hours;
- uptime then resumes from where it stopped, so it ends up behind the wall clock;
- event-driven work keeps running: a Bluetooth proxy keeps forwarding adverts through it.

Some affected chips also crash: an interrupt or task watchdog with the backtrace in
`esp_timer_impl_get_time` / `systimer_hal_get_counter_value`, where the counter's snapshot
"value valid" flag never sets.

## How it works

The C6 has a second SYSTIMER counter (counter 1, which drives the FreeRTOS tick), running from
the same clock. Their difference is constant, so a task at the highest priority wakes every
1 ms and compares the two. If `esp_timer` has fallen behind by more than the threshold, it
steps `esp_timer` forward by exactly the lost time (`esp_timer_private_advance()`) and re-arms
the `esp_timer` alarm, so timers that fell due in the meantime run at once.

- Both counters are read with interrupts off. A slow read can only make `esp_timer` look
  ahead, never behind, so delays cannot cause a false correction. A clock that is ahead is
  never touched.
- A step is acted on only if a second reading, taken at once, shows it too. A single bad snapshot
  of a healthy counter is ignored.
- Losses smaller than the threshold are not corrected one by one; they add up until they pass it.
- A counter that stops, rather than jumps back, is stepped forward until it runs again;
  corrections less than a second apart count as one event.
- If counter 1 itself loses time, the guard re-learns the offset and counts it as a "tick
  counter jump" instead of acting. A counter 1 loss usually looks like `esp_timer` jumping
  ahead, because the tick waits for counter 1 to catch up, so the guard checks the RTC timer to
  see which counter moved.

### A wedged snapshot handshake

ESP-IDF reads a counter by requesting a snapshot and spinning, without a limit, until its
"value valid" flag sets. If the flag never sets, every `esp_timer` reader hangs until a
watchdog resets the board. The guard's own reads are bounded and re-request the snapshot up
to four times; a re-request can also release the other readers, which wait on the same flag,
and each one is counted as a "snapshot recovery". If the reads still fail for about a second,
the guard calls `esp_system_abort()` (without logging, since the logger reads the clock), so
the board restarts promptly with a crash record naming the cause instead of waiting for a
watchdog.

Each check takes a few microseconds; on a busy Bluetooth proxy the main loop time went from
19 to 20 ms.

## Limits

- **ESP32-C6, ESP-IDF framework only.**
- **No automatic light sleep.** Power management (`CONFIG_PM_ENABLE`) and tickless idle step
  both counters during sleep, so the build stops with an error if either is on.
- **Wi-Fi modem sleep** (`power_save_mode: LIGHT`, the ESP32 default) works with the guard,
  but danjurgens reports that with modem sleep on, the fault can also hang the Wi-Fi PHY path
  faster than any poll can act (an interrupt watchdog reset). `power_save_mode: NONE` avoids
  that form (the driver does apply it alongside Bluetooth), but not the fault itself: a board with
  it set still lost 1166 s (see [Results](#results)).
- **Try lower Wi-Fi transmit power first.** On our worst board `output_power: 15dB` stopped the
  fault altogether, and all 12 of our boards now run at 15 dBm (see [Results](#results)). Keep the guard as well, for anything that still
  gets through.
- **A large loss on counter 1 still resets the board.** The FreeRTOS tick stops until counter 1 has
  caught up, and the guard's task waits for that tick. If the loss is longer than the interrupt
  watchdog timeout (300 ms by default), the watchdog fires first.
- It works around the symptom; it does not fix the cause. A wedged handshake still costs a
  restart if re-requesting the snapshot does not clear it.
- `esp_timer_private_advance()` is an ESP-IDF private API. Check that the component still
  builds and behaves after ESP-IDF updates.
- Tested on ESPHome 2026.10.0 (ESP-IDF 5.5) with Seeed XIAO ESP32-C6 boards, chip revisions
  0.1 and 0.2.

## Usage

```yaml
external_components:
  - source: github://meeowgler/esphome-systimer-guard
    components: [systimer_guard]

systimer_guard:
  corrections:
    name: "Clock Corrections"
  time_recovered:
    name: "Clock Time Recovered"
  tick_counter_jumps:
    name: "Clock Tick Counter Jumps"
  snapshot_recoveries:
    name: "Clock Snapshot Recoveries"
```

### Options

- **threshold** (*Optional*, time, default `2ms`, minimum `500us`): how far `esp_timer` may
  fall behind before it is corrected.
- **update_interval** (*Optional*, time, default `60s`): how often the sensors publish. They
  also publish at once after any event.
- **corrections** (*Optional*, sensor): number of correction events since boot.
- **time_recovered** (*Optional*, sensor, seconds): total time put back since boot.
- **tick_counter_jumps** (*Optional*, sensor): how often counter 1 lost time. The fault hits
  counter 1 too (see [Results](#results)).
- **snapshot_recoveries** (*Optional*, sensor): reads that only succeeded after the snapshot
  was re-requested.
- **last_event** (*Optional*, text sensor): the raw values around the latest event: what
  happened (`lost`, `ahead` or `tick counter lost`), counter 0 and counter 1 at the check before
  and the check that caught it, counter 0's load registers, which bits of counter 0 differ from
  where it should be (the XOR; its lowest few bits also carry the read delay), and the time
  between the two checks by the RTC timer. Each event is logged as a warning too, as
  `Raw capture: ...`.
- **load_canary** (*Optional*, boolean, default `false`): keep the pattern `0x5A5A5A5A5A5A5`
  in counter 0's load registers, as Espressif asked in
  [esp-idf#19036](https://github.com/espressif/esp-idf/issues/19036). If an event loads part of
  the counter from those registers rather than clearing it, the pattern shows up in the counter.
  The registers are written without being applied, so the counter itself is not touched; the
  guard rewrites the pattern after each correction, since `esp_timer_private_advance()` uses the
  same registers. A spurious load can move the clock forward, which the guard records but does
  not undo.

Each event is also logged as a warning:

```
[W][systimer_guard]: esp_timer lost 600.000 s and was stepped forward (1 corrections, 600.0 s in total)
```

### Testing it

`simulate_jump(seconds)` steps `esp_timer` back the way the fault does (never further than
the uptime allows). `simulate_wedge()` makes the guard's own reads fail, so it should abort
and the board restart about a second later. Keep test buttons disabled by default:

```yaml
systimer_guard:
  id: systimer_guard_1

button:
  - platform: template
    name: "Clock Guard Test"
    entity_category: diagnostic
    disabled_by_default: true
    on_press:
      - lambda: id(systimer_guard_1).simulate_jump(600);
  - platform: template
    name: "Clock Guard Wedge Test"
    entity_category: diagnostic
    disabled_by_default: true
    on_press:
      - lambda: id(systimer_guard_1).simulate_wedge();
```

## License

MIT
