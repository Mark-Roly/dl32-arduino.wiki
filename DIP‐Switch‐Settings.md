# DIP Switch Settings

There are 4 DIP switches on the unit's PCB that alter device behavior.

> **IMPORTANT:** All DIP switch settings (except Silent Mode) are evaluated at startup — changes to switches 1, 2, or 4 require a restart to take effect.

By default, all switches should be set to **OFF** (toggle closer to the number).

## 1 — Offline Mode

Setting DIP switch 1 to ON disables all connected features, including Wi-Fi and MQTT. The unit operates fully offline.

## 2 — FailSafe Mode

By default, the unit is configured for N/O FailSecure 12v door strikes (unlocked when powered). If your door strike is N/C (FailSafe), enable this switch.

> **Note:** An N/C FailSafe strike can draw roughly 1A continuously while powered. Consider safety/evacuation factors when selecting a door strike.

## 3 — Silent Mode

Setting DIP switch 3 to ON disables the onboard buzzer speaker.

## 4 — Garage Mode

Setting DIP switch 4 to ON puts the unit into garage mode, suitable for use with garage door openers that use a momentary dry contact. See [[Garage Opener Integration|Garage-Opener-Integration]].
