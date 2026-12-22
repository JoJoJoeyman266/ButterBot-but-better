# Release candidate

Robot and Controller are separate ESP32-S3 builds. Never interchange their files.
Each folder includes the build's bootloader, partition table, app and data files.
Robot also includes the existing custom wake-word file at the wakeword partition.
The robot build uses the existing C:\bbb Wi-Fi configuration. Confirm it matches your home network before flashing. No device was flashed.

The flash_args files list offsets and filenames for the matching board. Verify the manifest and retain a known-good full-device backup before any flash. Rewriting storage can replace saved settings. The app-only binary cannot restore an entire device.

Builds passed. Physical testing remains outstanding. Check boot, startup speech/subtitles, controller connection and joystick/menu, all module insertions and removals, idle modes, summon/return to idle, camera, audio and edge stopping on a supported test surface. Stop testing if movement is unsafe. Test each device separately.
