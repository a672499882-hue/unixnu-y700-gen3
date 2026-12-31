# apps

- `touchpad-helper`: some Bluetooth keyboards (here an "A1916", 21ce:b907) have a touchpad made only for Windows, which macOS shows no
  pointer for. This turns its reports into pointer, tap, scroll and swipes. Needs the Input Monitoring and Accessibility permissions, which macOS
  asks for again after each rebuild.
- `pin-lock`: a PIN instead of the password, on the lock screen and after a start. From the OPPO Pad Mini project: `original/` is theirs, `adapt.py` makes it English and
  fits it to this screen, `app/` is a small window to set the PIN and to lock before a sleep. `build.sh` makes a kit, `install.sh` puts it on the tablet as root, `rescue.sh` brings the
  normal login back. **It changes how one logs in:** keep a remote shell open while you try it. A file named `trial` turns automatic login back on after ten minutes without a
  login; delete it once all is well. Its helper also holds back `audiomxd`, which otherwise uses a whole core at the login window.
- `turn-screen`: turns the picture when the tablet is turned, from `kern.tb321fu_motion`, with an icon in the menu bar to lock it (`defaults write local.turnscreen MenuBar -bool true`, then restart its agent). Its Control Center button does not start on this tablet: open problem in `docs/llm/state.md`.
  `charge.swift` adds a plug icon for the charge limit and passthrough (`kern.tb321fu_charge_*`); the choice is kept over restarts.
- `login-turn`: the same turning for the login screen, before anybody is logged in. A LaunchAgent of the login window's session (`package/LaunchAgents`), log in `/var/log/tb321fu-loginturn.log`. Lying flat it takes the
  position of the last session. Its code hash must be in the trust cache.
- `touch-keyboard`: a keyboard on the screen, from the OPPO Pad Mini project. Needs the Accessibility permission again after each new build.
- `webcam`: drives the front camera and plays a USB webcam, so that macOS finds it by itself. With a `[rear]` part in the settings it starts itself once more (`--rear`) as a second webcam, "Rear Camera";
  a lock file lets only one camera run at a time. It needs the kernel's
  `package/camera`, its code hash in the trust cache, and a text file with the sensors' settings: `[front]` or `[rear]`, then lines of "register value pause", the
  first two hexadecimal, the pause in microseconds. **That file is Lenovo's and not included.** `test/run.sh` checks the program on a Mac.
  A part `[rear lens]` makes it focus: `address` and `position` (register) of the motor, `identity REGISTER VALUE` to know it by, `write REGISTER VALUE PAUSE` to set it up, `range LOW HIGH` or `far POSITION METRES` and `near POSITION METRES` for where the lens may go, and
  `focus off`, `focus auto` or `focus POSITION`. Without that part the lens stays at rest. `far` and `near` are your tablet's own calibration: take them from your tablet, and do not share them. `tb321fu-webcam --rear --sweep SETTINGS` and `--trace SETTINGS`
  print numbers about sharpness and timing, no pictures. The automatic focus works, judged by eye on 2026-12-31.
  4 s after the last picture it switches the whole camera off; without that the next deep sleep freezes the tablet (`docs/llm/sleep.md`).
  The rear camera's longest exposure is kept short here, because its number stands in that file: see `REAR_LINES` in `camera.c`.
