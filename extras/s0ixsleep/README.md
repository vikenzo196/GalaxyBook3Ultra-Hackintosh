# S0ixSleep settings for this laptop

`s0ixsleep.conf` goes to `/usr/local/etc/` after installing the S0ixSleep daemon
(<https://github.com/vikenzo196/S0ixSleep>):

- `EC_IGNORE`: the embedded controller events that must not wake the laptop (battery, AC, thermal, fans, UCSI, SCAI);
  power button `_Q50` and lid `_Q5E`/`_Q5F` still wake.
- `LID_EC=83.0`: S0ixSleep also reads the lid state (`LSTE`) from the EC during the sleep, because after some sleeps
  the EC does not send `_Q5F` when the lid opens (S0ixSleep 0.1.2 or newer).
- `GT_RESET=0`: the WhateverXe fork resets the GT itself from S0ixSleep's wait hook (boot-arg `-wex-s0ixsleep`).
- `SLEEP_L12=00:06.0` and `AWAKE_L12=1`: the NVMe link in PCI-PM L1.2 during the sleep and ASPM L1.2 while awake. This
  took the CPU package from PC3 (~1.5 W) to PC10 (~0.2–0.3 W) in sleep (S0ixSleep 0.1.5 or newer).
- `HPET_FIX=1`: the comparators of the halted HPET back to all ones (S0ixSleep 0.1.7 or newer).
- `PERIOD=500`: the waiting core checks for wake events every 500 ms instead of 50 ms (package ~215 mW instead of ~300).
- Dark wake every hour, every 3 hours while the battery is above 40 % or on AC (`SAFETY_FULL`); battery guard (clean
  shutdown at 10 % after a wake, 4 % while awake) and bag guard (on battery): defaults.
