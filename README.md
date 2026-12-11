# Redragon K668 Whisper / Trundle Recovery — QMK + VIA

Prebuilt, unofficial QMK firmware for recovering a wired Redragon Whisper K668WBO-RGB (ANSI, 108 keys) after an incorrect firmware update. Tested successfully on one physical Whisper keyboard under Windows 11 after Redragon Castor Pro K631RGB-PRO-BG software flashed the wrong firmware.

**This is NOT original Redragon firmware.** This is a build of [mdmower/qmk-8051](https://github.com/mdmower/qmk-8051), with the original K668 VIA keymap. Credit for the firmware and flashing tools belongs to their upstream authors and contributors. No affiliation with Redragon.

## Compatibility and warnings

- Tested on a wired K668WBO-RGB with an SH68F90-family ISP bootloader. The upstream target is the wired ANSI K668 Trundle with SH68F90A MCU.
- Stock USB ID: `258A:0049`; ISP: `0603:1020`; QMK: `5244:0668`. USB IDs alone do **not** identify a compatible keyboard; several different models share them.
- Do not use on K631, wireless K668, ISO/JIS layouts or other revisions without independently confirming compatibility.
- Flashing is at your own risk; it overwrites the application firmware and may affect warranty or return options. This is not a guaranteed unbrick method. A working ISP bootloader and a way to enter it are required. If recovery is not possible over USB, stop and seek appropriate help.
- Keep a second keyboard connected. Close all Redragon and VIA software. Disconnect other compatible Redragon keyboards; connect the target directly to USB. Never disconnect it during a flash.
- Preserve a backup of your current firmware before writing. A backup taken after a wrong update contains the wrong firmware, not the original factory image. Never publish your own device's backup as this build.

## Windows recovery

Download the repository files together (Code → Download ZIP) and extract them. Install Python 3 from https://www.python.org/downloads/windows/. Open PowerShell in the extracted folder (type `powershell` in Explorer's address bar). If access is denied, use an administrator terminal. Run each command separately:

```powershell
python -I util/sinowealth_flash.py status
```

Verify the physical model and that only the target appears. If it is not detected, stop; see upstream documentation. For a keyboard still running firmware and able to enter ISP automatically, back up:

```powershell
python -I util/sinowealth_flash.py backup k668_before_flash.bin
```

Wait for two identical reads and save the backup privately. Do not overwrite an existing good backup. If the keyboard is already in ISP following a failed flash, do not blindly run backup; read the upstream recovery instructions instead.

Validate the image (does not access the keyboard):

```powershell
python -I util/sinowealth_flash.py check redragon_k668_via.hex
```

Only after compatibility and backup checks, flash:

```powershell
python -I util/sinowealth_flash.py flash redragon_k668_via.hex
```

Wait for successful write, verification, reboot and enumeration as `5244:0668` / QMK K668. Do not unplug the target while writing. If the operation fails, do not attempt random firmware files; consult the upstream guide.

Test all keys and LEDs. For configuration use [VIA](https://usevia.app/) in a WebHID-enabled browser or an offline VIA desktop application. In VIA Settings enable Show Design tab; in Design load `redragon_k668_via.json`, then open Configure and authorize the keyboard if needed. The original Redragon configuration software will not work with QMK. Lighting is controlled through QMK's Fn shortcuts, not a per-key RGB graphical editor in this build. See the [upstream K668 guide](https://github.com/mdmower/qmk-8051/blob/42003c3de8c34105c1a15ec2370249ce45cc5142/keyboards/redragon/k668/readme.md) for all shortcuts and limitations.

## Source and build details

- Upstream: https://github.com/mdmower/qmk-8051
- Exact source revision: `42003c3de8c34105c1a15ec2370249ce45cc5142` (branch `mcs51`).
- Source tree and pinned submodules: https://github.com/mdmower/qmk-8051/tree/42003c3de8c34105c1a15ec2370249ce45cc5142
- Target: `redragon/k668`, keymap `via`.
- Build environment: Ubuntu under WSL; QMK CLI 1.2.0; patched SDCC `4.6.5-r17322-96-g45cbaa261`.
- Build command: `qmk compile -kb redragon/k668 -km via`.
- In this build, linking completed but GNU objcopy did not auto-detect the ELF architecture. The final HEX was generated from the linked ELF with `objcopy -I elf32-little -O ihex .build/redragon_k668_via.elf redragon_k668_via.hex`. No firmware source modifications were made for this first build.
- To rebuild, clone upstream, check out the exact revision and initialize the pinned submodules (`git submodule update --init --recursive`). Follow that revision's build environment instructions, using the target and conversion command above.
- The [source snapshot for v1.0.0](https://github.com/sw88TMilk/Redragon-K668-Whisper-Recovery/releases/download/v1.0.0/whisper-qmk-source-complete.zip) contains the original QMK tree at the revision above and LUFA at `549b97320d515bfca2f95c145a67bd13be968faa`, the submodule identified in the K668 build dependency files. Other platform submodules are not bundled; the upstream Git tree specifies their revisions. The ZIP was integrity-tested, but a rebuild from the ZIP has not been independently verified. See `LICENSE.md` and the upstream per-file license notices. Preserve those notices when redistributing.
- File SHA-256: `a4ad090ba2afb9b1c7da0b29f3a57ef4dfd3aab46234b8af806ab8dedf58f8a6`.
- Flash-tool firmware-region SHA-256: `41b3bdfa458f3da2866e34515b204e1745f7ba2b765d8f24185af02579a7342b`.

## По-русски

Готовая альтернативная QMK-прошивка с VIA для проводной Redragon Whisper K668WBO-RGB / Trundle (ANSI, 108 клавиш). Проверена на одной реальной Whisper, которую удалось восстановить после ошибочной установки прошивки от Castor Pro K631RGB-PRO-BG. Это не заводская прошивка и не универсальный образ для всех K668.

Перед установкой убедитесь в совпадении модели и контроллера SH68F90A. Одинаковый VID/PID у разных моделей не доказывает совместимость. Не используйте образ на беспроводных моделях, ISO/JIS или неподтверждённых ревизиях. Перепрошивка на свой риск; возможны проблемы с гарантией. Сохраните резервную копию текущей прошивки (после ошибочного обновления она не является оригинальной заводской).

Для Windows распакуйте файлы, установите Python 3, закройте ПО Redragon/VIA, подключите только одну совместимую клавиатуру напрямую к USB и оставьте вторую клавиатуру для ввода команд. Откройте PowerShell в распакованной папке. Выполняйте команды `status`, `backup`, `check` и `flash` из английской инструкции по порядку, с указанными там проверками. Во время записи не отключайте USB. При ошибке не подбирайте прошивку наугад.

После успешной записи устройство определяется как `5244:0668`. Для переназначения клавиш используется VIA: включите вкладку Design и загрузите `redragon_k668_via.json`. Подсветка в данной сборке регулируется сочетаниями Fn. Наше отдельное приложение Whisper Control для модифицированной прошивки в этот комплект не входит.

Авторство QMK-8051 и прошивальщика — у разработчиков исходного проекта, в частности mdmower. Точная версия исходников, команды сборки и контрольные суммы указаны выше.
