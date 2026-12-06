# plymouthd crash from `Plymouth.GetCapslockState()` (plymouth 26.134.222)

**Date:** 2026-12-06  
**Theme:** `plymouth-theme-arch-sky` 1.0.0-1 (`arch-sky.script`, line 397)  
**Plymouth:** 26.134.222-3  
**OS:** Arch Linux, kernel 7.3.7-arch1-1, signed UKI, LUKS root

## Summary

On one boot the splash daemon died with SIGSEGV while the passphrase panel was
active; the next boot was fine. The crash is a use-after-free in Plymouth's
`script` plugin, reached through this theme's per-frame
`Plymouth.GetCapslockState()` call.

The theme is not using an unsupported API — `GetCapslockState` is registered by
Plymouth itself (`script-lib-plymouth.c:234`) — but the call is the trigger, and
disabling it is a reliable workaround until Plymouth is fixed.

## Evidence

Plymouth's crash handler printed a `maps:` dump (the usual `/proc/self/maps`
list) followed by this backtrace:

```
backtrace:
/usr/lib/libc.so.6(+0x3e6f0) [0x7fe259b3d6f0]
/usr/lib/libply-splash-core.so.5(ply_keyboard_get_capslock_state+0x34) [0x7fe259d3ca64]
/usr/lib/plymouth/script.so(+0x6a8f) [0x7fe259895a8f]
/usr/lib/plymouth/script.so(+0x1038d) [0x7fe25989f38d]
/usr/lib/plymouth/script.so(script_obj_as_custom+0x29) [0x7fe259895e29]
/usr/lib/plymouth/script.so(+0xb105) [0x7fe25989a105]
/usr/lib/plymouth/script.so(script_execute+0x1f9) [0x7fe25989a849]
/usr/lib/plymouth/script.so(script_execute+0x1b1) [0x7fe25989a801]
/usr/lib/plymouth/script.so(+0x103d6) [0x7fe25989f3d6]
/usr/lib/plymouth/script.so(script_obj_as_custom+0x29) [0x7fe259895e29]
/usr/lib/plymouth/script.so(script_execute_object+0x134) [0x7fe259895f94]
/usr/lib/plymouth/script.so(script_lib_plymouth_on_refresh+0x18) [0x7fe259895ff8]
/usr/lib/plymouth/script.so(+0x7063) [0x7fe259896063]
/usr/lib/libply.so.5(ply_event_loop_process_pending_events+0x122) [0x7fe259d665f2]
/usr/lib/libply.so.5(ply_event_loop_run+0x39) [0x7fe259d66c29]
@/usr/bin/plymouthd(main+0xa13) [0x560984fd2cf3]
/usr/lib/libc.so.6(+0x27781) [0x7fe259b26781]
/usr/lib/libc.so.6(__libc_start_main+0x89) [0x7fe259b268b9]
@/usr/bin/plymouthd(_start+0x25) [0x560984fd49d5]
```

`libc+0x3e6f0` is the signal-return trampoline (`__restore_rt`), not the crash
site. The fault is `ply_keyboard_get_capslock_state+0x34`, which dereferences
the keyboard's provider pointer. The `@` on the `plymouthd` frames is
Plymouth's initramfs marker (`argv[0][0] = '@'`).

## Root cause (Plymouth)

- `script-lib-plymouth.c:139` copies the keyboard pointer into
  `script_lib_plymouth_data_t.keyboard` once, during
  `script_lib_plymouth_setup()`.
- `plugin.c:449-460` (`set_keyboard()` / `unset_keyboard()`) updates only
  `plugin->keyboard`; it never updates the script library's cached copy.
- The device manager frees keyboards without notifying the splash:
  `free_keyboards_for_renderer()` (`ply-device-manager.c:153`) calls
  `ply_keyboard_free()`, and the stored `keyboard_removed_handler` is never
  invoked in this version.
- The builtin at `script-lib-plymouth.c:106` then calls
  `ply_keyboard_get_capslock_state(data->keyboard)` on the freed object.

This theme calls that builtin at line 397, inside the password-panel block in
`refresh_callback`. The refresh timer runs at 50 Hz, and the block keeps
executing after the dialog has been created, so one keyboard teardown is enough
to crash the next frame.

## Why it is intermittent

The use-after-free only happens when the keyboard object is freed/replaced
(for example when the DRM renderer is re-enumerated at the initramfs → root
handoff) while the splash is still refreshing. That is timing-dependent, so a
second boot can be completely fine. Nothing is corrupt on disk; the splash
simply dies.

## Theme-side workaround

Disable the Caps Lock hint until Plymouth keeps the cached pointer in sync. In
`arch-sky.script`:

```diff
-    if (Plymouth.GetCapslockState ())
-      global.dialog.caps.SetOpacity (da);
-    else
-      global.dialog.caps.SetOpacity (0);
+    # Plymouth 26.134.222 can dereference a stale keyboard here after a
+    # device/renderer removal. Keep the hint hidden until the script plugin
+    # tracks keyboard lifetime.
+    global.dialog.caps.SetOpacity (0);
```

Then rebuild the initramfs/UKI:

```nushell
sudo plymouth-set-default-theme -R arch-sky
```

The rest of the passphrase panel is unaffected; only the "CAPS LOCK ON" hint
disappears.

## Upstream fix

The real fix belongs in Plymouth:

1. When `free_keyboards_for_renderer()` frees a keyboard, call
   `manager->keyboard_removed_handler` first so `on_keyboard_removed()` can
   `ply_boot_splash_unset_keyboard()` before the object goes away.
2. Keep `script_lib_plymouth_data_t.keyboard` in sync in
   `set_keyboard()` / `unset_keyboard()` (or make the builtin read the live
   `plugin->keyboard` rather than a copy).

## Diagnostics

The dump is written directly to `/dev/tty1` by Plymouth's crash handler. It is
not in the journal, and no core was stored in this case (`systemd-coredump` is
not part of the initramfs). To capture it next time, boot with:

```
plymouth.debug=stream:/dev/kmsg
```

and rebuild the UKI, or use a serial console.
