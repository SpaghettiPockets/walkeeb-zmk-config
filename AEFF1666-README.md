# AEFF1666 firmware

Based on current GitHub main 4db06783bf631528f979ccd8d10d0f53bfc66fdb, freshly cloned on 2026-12-05. Not compiled or flashed.

The supplied Gerber X2 pad/net metadata maps all 66 switches into a 5 by 14 col2row matrix. Switch locations match the supplied KLE layout at 19.05 mm pitch. This verifies design metadata, not physical continuity or soldering. Evidence is retained in ../hardware/.

Rows: P0.06_1, P0.08_2, P0.17_5, P0.20_6, P0.22_7.

Columns: P0.02-LF_19, P1.15-LF_20, P1.13-LF_21, P1.11-LF_22, P0.10-LF_23, P0.09-LF_24, P1.07-LF_27, P1.02-LF_26, P1.01-LF_25, P1.06-LF_12, P1.04-LF_11, P0.11_10, P1.00_9, P0.24_8.

Three inner controller pads are used: P1.07, P1.02, P1.01. The supplied photos visually match the ProMicro/SuperMini nRF52840 board family (ceramic antenna, component layout and GPIO labels). The three inner pads show solder; electrical continuity is not established by photos. The nice_nano_v2 build target is selected on this evidence. Exact manufacturer, revision and bootloader remain unverified. Reference: https://github.com/joric/nrfmicro/wiki/Alternatives#supermini-nrf52840 .

Two layers: BASE and FN. Fn+1 through Fn+0 give F1-F10, Fn+plus gives F11, Fn+backslash gives F12. Fn+Backspace passes through to Backspace. Norwegian host layout, existing macros, symbols, Bluetooth clear controls and arrow navigation are retained. Both Fn keys are momentary. Bottom-row order follows the new JSON: AltGr then Fn.

User-confirmed assignments: SW13 beside plus is the Norwegian backslash key (HID EQUAL), SW40 beside AE is Enter, and SW42 beside left Shift is the ISO angle-bracket key (HID NON_US_BACKSLASH). Shift and AltGr are interpreted normally by the Norwegian host layout. Both bottom bars are Space and Ntr is Enter. Fn+either Enter is Home. F12 is Fn+backslash. The base backslash key sends HID EQUAL: Norwegian backslash unmodified, grave accent with Shift, and acute accent with AltGr; accent composition is handled by the host. Keycode reference: https://raw.githubusercontent.com/qmk/qmk_firmware/master/quantum/keymap_extras/keymap_norwegian.h .

Existing Walkeeb and Maple65 source/settings remain unchanged. The sleep guard additionally checks AEFF1666. All three configs retain exactly one CONFIG_ZMK_SLEEP=n, battery reporting and Bluetooth compatibility settings. Existing CI guard dependency is retained. No GitHub changes published.

