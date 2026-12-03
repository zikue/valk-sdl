
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// Default system audio playback device ID.
+ value AUDIO_DEVICE_DEFAULT_PLAYBACK (0xffffffff)
// Default system audio recording device ID.
+ value AUDIO_DEVICE_DEFAULT_RECORDING (0xfffffffe)
// 32-bit native-endian IEEE float audio sample format.
+ value AUDIO_F32 (0x8120)
// Signed 16-bit native-endian PCM audio sample format.
+ value AUDIO_S16 (0x8010)
// Signed 32-bit native-endian PCM audio sample format.
+ value AUDIO_S32 (0x8020)
// Signed 8-bit PCM audio sample format.
+ value AUDIO_S8 (0x8008)
// Unsigned 8-bit PCM audio sample format.
+ value AUDIO_U8 (0x0008)
// Additive blending: `dstRGB = (srcRGB * srcA) + dstRGB`.
+ value BLENDMODE_ADD (0x00000002)
// Alpha blending: `dstRGB = (srcRGB * srcA) + (dstRGB * (1 - srcA))`.
+ value BLENDMODE_BLEND (0x00000001)
// Premultiplied alpha blending.
+ value BLENDMODE_BLEND_PREMULTIPLIED (0x00000010)
// Color modulate: `dstRGB = srcRGB * dstRGB`.
+ value BLENDMODE_MOD (0x00000004)
// Color multiply: `dstRGB = (srcRGB * dstRGB) + (dstRGB * (1 - srcA))`.
+ value BLENDMODE_MUL (0x00000008)
// No blending: `dstRGBA = srcRGBA`.
+ value BLENDMODE_NONE (0x00000000)
// Left mouse button index.
+ value BUTTON_LEFT (1)
// Bitmask for `BUTTON_LEFT` in mouse state bitfields.
+ value BUTTON_LMASK (1)
// Middle mouse button index.
+ value BUTTON_MIDDLE (2)
// Bitmask for `BUTTON_MIDDLE` in mouse state bitfields.
+ value BUTTON_MMASK (2)
// Right mouse button index.
+ value BUTTON_RIGHT (3)
// Bitmask for `BUTTON_RIGHT` in mouse state bitfields.
+ value BUTTON_RMASK (4)
// Extra mouse button 1 (typically "Back").
+ value BUTTON_X1 (4)
// Bitmask for `BUTTON_X1` in mouse state bitfields.
+ value BUTTON_X1MASK (8)
// Extra mouse button 2 (typically "Forward").
+ value BUTTON_X2 (5)
// Bitmask for `BUTTON_X2` in mouse state bitfields.
+ value BUTTON_X2MASK (16)
// Audio device added (`AudioDeviceEvent`).
+ value EVENT_AUDIO_DEVICE_ADDED (0x1100)
// Audio device format changed (`AudioDeviceEvent`).
+ value EVENT_AUDIO_DEVICE_FORMAT_CHANGED (0x1102)
// Audio device removed (`AudioDeviceEvent`).
+ value EVENT_AUDIO_DEVICE_REMOVED (0x1101)
// Clipboard contents changed.
+ value EVENT_CLIPBOARD_UPDATE (0x900)
// Display was connected (`DisplayEvent`).
+ value EVENT_DISPLAY_ADDED (0x152)
// Display content scale changed (`DisplayEvent`).
+ value EVENT_DISPLAY_CONTENT_SCALE_CHANGED (0x157)
// Display current mode changed (`DisplayEvent`).
+ value EVENT_DISPLAY_CURRENT_MODE_CHANGED (0x156)
// Display desktop mode changed (`DisplayEvent`).
+ value EVENT_DISPLAY_DESKTOP_MODE_CHANGED (0x155)
// Display position changed (`DisplayEvent`).
+ value EVENT_DISPLAY_MOVED (0x154)
// Display orientation changed (`DisplayEvent`).
+ value EVENT_DISPLAY_ORIENTATION (0x151)
// Display was disconnected (`DisplayEvent`).
+ value EVENT_DISPLAY_REMOVED (0x153)
// Display usable bounds changed (`DisplayEvent`).
+ value EVENT_DISPLAY_USABLE_BOUNDS_CHANGED (0x158)
// Drag-and-drop sequence started (`DropEvent`).
+ value EVENT_DROP_BEGIN (0x1002)
// Drag-and-drop sequence completed (`DropEvent`).
+ value EVENT_DROP_COMPLETE (0x1003)
// Drag-and-drop file path (`DropEvent`).
+ value EVENT_DROP_FILE (0x1000)
// Drag-and-drop cursor position update (`DropEvent`).
+ value EVENT_DROP_POSITION (0x1004)
// Drag-and-drop plain text (`DropEvent`).
+ value EVENT_DROP_TEXT (0x1001)
// Gamepad connected (`GamepadDeviceEvent`).
+ value EVENT_GAMEPAD_ADDED (0x653)
// Gamepad axis moved (`GamepadAxisEvent`).
+ value EVENT_GAMEPAD_AXIS_MOTION (0x650)
// Gamepad button pressed (`GamepadButtonEvent`).
+ value EVENT_GAMEPAD_BUTTON_DOWN (0x651)
// Gamepad button released (`GamepadButtonEvent`).
+ value EVENT_GAMEPAD_BUTTON_UP (0x652)
// Gamepad mapping updated (`GamepadDeviceEvent`).
+ value EVENT_GAMEPAD_REMAPPED (0x655)
// Gamepad disconnected (`GamepadDeviceEvent`).
+ value EVENT_GAMEPAD_REMOVED (0x654)
// Gamepad Steam handle updated (`GamepadDeviceEvent`).
+ value EVENT_GAMEPAD_STEAM_HANDLE_UPDATED (0x65b)
// Gamepad state update completed (`GamepadDeviceEvent`).
+ value EVENT_GAMEPAD_UPDATE_COMPLETE (0x65a)
// Key pressed (`KeyboardEvent`).
+ value EVENT_KEY_DOWN (0x300)
// Key released (`KeyboardEvent`).
+ value EVENT_KEY_UP (0x301)
// Upper bound (exclusive) for user-defined event types.
+ value EVENT_LAST (0xffff)
// Mouse button pressed (`MouseButtonEvent`).
+ value EVENT_MOUSE_BUTTON_DOWN (0x401)
// Mouse button released (`MouseButtonEvent`).
+ value EVENT_MOUSE_BUTTON_UP (0x402)
// Mouse moved (`MouseMotionEvent`).
+ value EVENT_MOUSE_MOTION (0x400)
// Mouse wheel scrolled (`MouseWheelEvent`).
+ value EVENT_MOUSE_WHEEL (0x403)
// User-requested application quit.
+ value EVENT_QUIT (0x100)
// The OS color scheme (light/dark theme) changed.
+ value EVENT_SYSTEM_THEME_CHANGED (0x108)
// IME text composition update (`TextEditingEvent`).
+ value EVENT_TEXT_EDITING (0x302)
// UTF-8 text input (`TextInputEvent`).
+ value EVENT_TEXT_INPUT (0x303)
// First event type reserved for user-defined events registered via `register_events()`.
+ value EVENT_USER (0x8000)
// Window manager requested that the window close.
+ value EVENT_WINDOW_CLOSE_REQUESTED (0x210)
// Window has been destroyed.
+ value EVENT_WINDOW_DESTROYED (0x219)
// Window moved to display `data1`.
+ value EVENT_WINDOW_DISPLAY_CHANGED (0x213)
// Window display scale changed.
+ value EVENT_WINDOW_DISPLAY_SCALE_CHANGED (0x214)
// Window entered fullscreen mode.
+ value EVENT_WINDOW_ENTER_FULLSCREEN (0x217)
// Window should be redrawn.
+ value EVENT_WINDOW_EXPOSED (0x204)
// Window gained keyboard focus.
+ value EVENT_WINDOW_FOCUS_GAINED (0x20e)
// Window lost keyboard focus.
+ value EVENT_WINDOW_FOCUS_LOST (0x20f)
// Window has been hidden.
+ value EVENT_WINDOW_HIDDEN (0x203)
// Window left fullscreen mode.
+ value EVENT_WINDOW_LEAVE_FULLSCREEN (0x218)
// Window has been maximized.
+ value EVENT_WINDOW_MAXIMIZED (0x20a)
// Window has been minimized.
+ value EVENT_WINDOW_MINIMIZED (0x209)
// Mouse entered the window.
+ value EVENT_WINDOW_MOUSE_ENTER (0x20c)
// Mouse left the window.
+ value EVENT_WINDOW_MOUSE_LEAVE (0x20d)
// Window moved to `(data1, data2)` in screen coordinates.
+ value EVENT_WINDOW_MOVED (0x205)
// Window became occluded.
+ value EVENT_WINDOW_OCCLUDED (0x216)
// Window pixel size changed to `(data1, data2)` in physical pixels.
+ value EVENT_WINDOW_PIXEL_SIZE_CHANGED (0x207)
// Window resized to `(data1, data2)` in logical screen coordinates.
+ value EVENT_WINDOW_RESIZED (0x206)
// Window has been restored.
+ value EVENT_WINDOW_RESTORED (0x20b)
// Window safe area changed.
+ value EVENT_WINDOW_SAFE_AREA_CHANGED (0x215)
// Window has been shown.
+ value EVENT_WINDOW_SHOWN (0x202)
// Hint specifying the reverse-DNS application identifier (e.g. `"com.example.app"`).
+ value HINT_APP_ID ("SDL_APP_ID")
// Hint specifying the human-readable application name.
+ value HINT_APP_NAME ("SDL_APP_NAME")
// Hint selecting the audio backend (e.g. `"dummy"`, `"pulseaudio"`, `"alsa"`).
+ value HINT_AUDIO_DRIVER ("SDL_AUDIO_DRIVER")
// Hint selecting the 2D renderer backend (e.g. `"software"`, `"vulkan"`, `"opengl"`).
+ value HINT_RENDER_DRIVER ("SDL_RENDER_DRIVER")
// Hint setting default renderer vertical sync.
+ value HINT_RENDER_VSYNC ("SDL_RENDER_VSYNC")
// Hint selecting the video backend (e.g. `"dummy"`, `"wayland"`, `"x11"`).
+ value HINT_VIDEO_DRIVER ("SDL_VIDEO_DRIVER")
// Hint setting Wayland libdecor usage.
+ value HINT_VIDEO_WAYLAND_ALLOW_LIBDECOR ("SDL_VIDEO_WAYLAND_ALLOW_LIBDECOR")
// Hint controlling X11 compositor bypass.
+ value HINT_VIDEO_X11_NET_WM_BYPASS_COMPOSITOR ("SDL_VIDEO_X11_NET_WM_BYPASS_COMPOSITOR")
// Audio subsystem initialization flag.
+ value INIT_AUDIO (0x00000010)
// Camera subsystem initialization flag.
+ value INIT_CAMERA (0x00010000)
// Events subsystem initialization flag.
+ value INIT_EVENTS (0x00004000)
// Gamepad subsystem initialization flag (implies joystick).
+ value INIT_GAMEPAD (0x00002000)
// Haptic (force feedback) subsystem initialization flag.
+ value INIT_HAPTIC (0x00001000)
// Joystick subsystem initialization flag (implies events).
+ value INIT_JOYSTICK (0x00000200)
// Sensor subsystem initialization flag.
+ value INIT_SENSOR (0x00008000)
// Video subsystem initialization flag (implies events).
+ value INIT_VIDEO (0x00000020)
// Either Alt key.
+ value KMOD_ALT (0x0300)
// Caps Lock active.
+ value KMOD_CAPS (0x2000)
// Either Control key.
+ value KMOD_CTRL (0x00c0)
// Either GUI key.
+ value KMOD_GUI (0x0c00)
// Left Alt modifier.
+ value KMOD_LALT (0x0100)
// Left Control modifier.
+ value KMOD_LCTRL (0x0040)
// Left GUI (Super/Command/Win) modifier.
+ value KMOD_LGUI (0x0400)
// Left Shift modifier.
+ value KMOD_LSHIFT (0x0001)
// AltGr / Mode modifier.
+ value KMOD_MODE (0x4000)
// No modifier keys pressed.
+ value KMOD_NONE (0x0000)
// Num Lock active.
+ value KMOD_NUM (0x1000)
// Right Alt modifier.
+ value KMOD_RALT (0x0200)
// Right Control modifier.
+ value KMOD_RCTRL (0x0080)
// Right GUI (Super/Command/Win) modifier.
+ value KMOD_RGUI (0x0800)
// Right Shift modifier.
+ value KMOD_RSHIFT (0x0002)
// Scroll Lock active.
+ value KMOD_SCROLL (0x8000)
// Either Shift key.
+ value KMOD_SHIFT (0x0003)
// Error dialog icon.
+ value MESSAGEBOX_ERROR (0x00000010)
// Informational dialog icon.
+ value MESSAGEBOX_INFORMATION (0x00000040)
// Warning dialog icon.
+ value MESSAGEBOX_WARNING (0x00000020)
// Flipped ("natural") mouse wheel scroll direction; multiply `x`/`y` by `-1` to normalize.
+ value MOUSEWHEEL_FLIPPED (1)
// Normal mouse wheel scroll direction.
+ value MOUSEWHEEL_NORMAL (0)
// 32-bit ABGR8888 packed pixel format.
+ value PIXELFORMAT_ABGR8888 (0x16762004)
// 32-bit ARGB8888 packed pixel format.
+ value PIXELFORMAT_ARGB8888 (0x16362004)
// 32-bit BGRA8888 packed pixel format.
+ value PIXELFORMAT_BGRA8888 (0x16862004)
// 24-bit RGB pixel format in byte order `[R, G, B]`.
+ value PIXELFORMAT_RGB24 (0x17101803)
// 32-bit RGBA pixel format in byte order `[R, G, B, A]` (little-endian alias of `PIXELFORMAT_ABGR8888`).
+ value PIXELFORMAT_RGBA32 (0x16762004)
// 32-bit RGBA8888 packed pixel format.
+ value PIXELFORMAT_RGBA8888 (0x16462004)
// Enable adaptive vertical sync (fall back to immediate presentation on late frames).
+ value RENDERER_VSYNC_ADAPTIVE (-1)
// Disable vertical sync.
+ value RENDERER_VSYNC_DISABLED (0)
// Physical `0` key.
+ value SCANCODE_0 (39)
// Physical `1` key.
+ value SCANCODE_1 (30)
// Physical `2` key.
+ value SCANCODE_2 (31)
// Physical `3` key.
+ value SCANCODE_3 (32)
// Physical `4` key.
+ value SCANCODE_4 (33)
// Physical `5` key.
+ value SCANCODE_5 (34)
// Physical `6` key.
+ value SCANCODE_6 (35)
// Physical `7` key.
+ value SCANCODE_7 (36)
// Physical `8` key.
+ value SCANCODE_8 (37)
// Physical `9` key.
+ value SCANCODE_9 (38)
// Physical `A` key.
+ value SCANCODE_A (4)
// Physical Apostrophe key.
+ value SCANCODE_APOSTROPHE (52)
// Physical `B` key.
+ value SCANCODE_B (5)
// Physical Backslash key.
+ value SCANCODE_BACKSLASH (49)
// Physical Backspace key.
+ value SCANCODE_BACKSPACE (42)
// Physical `C` key.
+ value SCANCODE_C (6)
// Physical Caps Lock key.
+ value SCANCODE_CAPSLOCK (57)
// Physical Comma key.
+ value SCANCODE_COMMA (54)
// Total number of defined SDL3 scancodes (array length for keyboard state).
+ value SCANCODE_COUNT (512)
// Physical `D` key.
+ value SCANCODE_D (7)
// Physical Delete key.
+ value SCANCODE_DELETE (76)
// Physical Down Arrow key.
+ value SCANCODE_DOWN (81)
// Physical `E` key.
+ value SCANCODE_E (8)
// Physical End key.
+ value SCANCODE_END (77)
// Physical Equals key.
+ value SCANCODE_EQUALS (46)
// Physical Escape key.
+ value SCANCODE_ESCAPE (41)
// Physical `F` key.
+ value SCANCODE_F (9)
// Physical F1 key.
+ value SCANCODE_F1 (58)
// Physical F10 key.
+ value SCANCODE_F10 (67)
// Physical F11 key.
+ value SCANCODE_F11 (68)
// Physical F12 key.
+ value SCANCODE_F12 (69)
// Physical F2 key.
+ value SCANCODE_F2 (59)
// Physical F3 key.
+ value SCANCODE_F3 (60)
// Physical F4 key.
+ value SCANCODE_F4 (61)
// Physical F5 key.
+ value SCANCODE_F5 (62)
// Physical F6 key.
+ value SCANCODE_F6 (63)
// Physical F7 key.
+ value SCANCODE_F7 (64)
// Physical F8 key.
+ value SCANCODE_F8 (65)
// Physical F9 key.
+ value SCANCODE_F9 (66)
// Physical `G` key.
+ value SCANCODE_G (10)
// Physical Grave / Backtick key.
+ value SCANCODE_GRAVE (53)
// Physical `H` key.
+ value SCANCODE_H (11)
// Physical Home key.
+ value SCANCODE_HOME (74)
// Physical `I` key.
+ value SCANCODE_I (12)
// Physical Insert key.
+ value SCANCODE_INSERT (73)
// Physical `J` key.
+ value SCANCODE_J (13)
// Physical `K` key.
+ value SCANCODE_K (14)
// Physical Keypad `0` key.
+ value SCANCODE_KP_0 (98)
// Physical Keypad `1` key.
+ value SCANCODE_KP_1 (89)
// Physical Keypad `2` key.
+ value SCANCODE_KP_2 (90)
// Physical Keypad `3` key.
+ value SCANCODE_KP_3 (91)
// Physical Keypad `4` key.
+ value SCANCODE_KP_4 (92)
// Physical Keypad `5` key.
+ value SCANCODE_KP_5 (93)
// Physical Keypad `6` key.
+ value SCANCODE_KP_6 (94)
// Physical Keypad `7` key.
+ value SCANCODE_KP_7 (95)
// Physical Keypad `8` key.
+ value SCANCODE_KP_8 (96)
// Physical Keypad `9` key.
+ value SCANCODE_KP_9 (97)
// Physical Keypad `/` key.
+ value SCANCODE_KP_DIVIDE (84)
// Physical Keypad Enter key.
+ value SCANCODE_KP_ENTER (88)
// Physical Keypad `=` key.
+ value SCANCODE_KP_EQUALS (103)
// Physical Keypad `-` key.
+ value SCANCODE_KP_MINUS (86)
// Physical Keypad `*` key.
+ value SCANCODE_KP_MULTIPLY (85)
// Physical Keypad `.` key.
+ value SCANCODE_KP_PERIOD (99)
// Physical Keypad `+` key.
+ value SCANCODE_KP_PLUS (87)
// Physical `L` key.
+ value SCANCODE_L (15)
// Physical Left Alt key.
+ value SCANCODE_LALT (226)
// Physical Left Control key.
+ value SCANCODE_LCTRL (224)
// Physical Left Arrow key.
+ value SCANCODE_LEFT (80)
// Physical Left Bracket key.
+ value SCANCODE_LEFTBRACKET (47)
// Physical Left GUI key.
+ value SCANCODE_LGUI (227)
// Physical Left Shift key.
+ value SCANCODE_LSHIFT (225)
// Physical `M` key.
+ value SCANCODE_M (16)
// Physical Minus key.
+ value SCANCODE_MINUS (45)
// Physical `N` key.
+ value SCANCODE_N (17)
// Physical Num Lock / Clear key.
+ value SCANCODE_NUMLOCKCLEAR (83)
// Physical `O` key.
+ value SCANCODE_O (18)
// Physical `P` key.
+ value SCANCODE_P (19)
// Physical Page Down key.
+ value SCANCODE_PAGEDOWN (78)
// Physical Page Up key.
+ value SCANCODE_PAGEUP (75)
// Physical Pause key.
+ value SCANCODE_PAUSE (72)
// Physical Period key.
+ value SCANCODE_PERIOD (55)
// Physical Print Screen key.
+ value SCANCODE_PRINTSCREEN (70)
// Physical `Q` key.
+ value SCANCODE_Q (20)
// Physical `R` key.
+ value SCANCODE_R (21)
// Physical Right Alt key.
+ value SCANCODE_RALT (230)
// Physical Right Control key.
+ value SCANCODE_RCTRL (228)
// Physical Return / Enter key.
+ value SCANCODE_RETURN (40)
// Physical Right GUI key.
+ value SCANCODE_RGUI (231)
// Physical Right Arrow key.
+ value SCANCODE_RIGHT (79)
// Physical Right Bracket key.
+ value SCANCODE_RIGHTBRACKET (48)
// Physical Right Shift key.
+ value SCANCODE_RSHIFT (229)
// Physical `S` key.
+ value SCANCODE_S (22)
// Physical Scroll Lock key.
+ value SCANCODE_SCROLLLOCK (71)
// Physical Semicolon key.
+ value SCANCODE_SEMICOLON (51)
// Physical Slash key.
+ value SCANCODE_SLASH (56)
// Physical Spacebar key.
+ value SCANCODE_SPACE (44)
// Physical `T` key.
+ value SCANCODE_T (23)
// Physical Tab key.
+ value SCANCODE_TAB (43)
// Physical `U` key.
+ value SCANCODE_U (24)
// Unknown scancode.
+ value SCANCODE_UNKNOWN (0)
// Physical Up Arrow key.
+ value SCANCODE_UP (82)
// Physical `V` key.
+ value SCANCODE_V (25)
// Physical `W` key.
+ value SCANCODE_W (26)
// Physical `X` key.
+ value SCANCODE_X (27)
// Physical `Y` key.
+ value SCANCODE_Y (28)
// Physical `Z` key.
+ value SCANCODE_Z (29)
// Digit `0` key.
+ value SDLK_0 (0x30)
// Digit `1` key.
+ value SDLK_1 (0x31)
// Digit `2` key.
+ value SDLK_2 (0x32)
// Digit `3` key.
+ value SDLK_3 (0x33)
// Digit `4` key.
+ value SDLK_4 (0x34)
// Digit `5` key.
+ value SDLK_5 (0x35)
// Digit `6` key.
+ value SDLK_6 (0x36)
// Digit `7` key.
+ value SDLK_7 (0x37)
// Digit `8` key.
+ value SDLK_8 (0x38)
// Digit `9` key.
+ value SDLK_9 (0x39)
// Letter `A` key.
+ value SDLK_A (0x61)
// Apostrophe `'` key.
+ value SDLK_APOSTROPHE (0x27)
// Letter `B` key.
+ value SDLK_B (0x62)
// Backslash `\` key.
+ value SDLK_BACKSLASH (0x5c)
// Backspace key.
+ value SDLK_BACKSPACE (0x08)
// Letter `C` key.
+ value SDLK_C (0x63)
// Caps Lock key.
+ value SDLK_CAPSLOCK (0x40000039)
// Comma `,` key.
+ value SDLK_COMMA (0x2c)
// Letter `D` key.
+ value SDLK_D (0x64)
// Delete key.
+ value SDLK_DELETE (0x7f)
// Down arrow key.
+ value SDLK_DOWN (0x40000051)
// Letter `E` key.
+ value SDLK_E (0x65)
// End key.
+ value SDLK_END (0x4000004d)
// Equals `=` key.
+ value SDLK_EQUALS (0x3d)
// Escape key.
+ value SDLK_ESCAPE (0x1b)
// Letter `F` key.
+ value SDLK_F (0x66)
// Function key F1.
+ value SDLK_F1 (0x4000003a)
// Function key F10.
+ value SDLK_F10 (0x40000043)
// Function key F11.
+ value SDLK_F11 (0x40000044)
// Function key F12.
+ value SDLK_F12 (0x40000045)
// Function key F2.
+ value SDLK_F2 (0x4000003b)
// Function key F3.
+ value SDLK_F3 (0x4000003c)
// Function key F4.
+ value SDLK_F4 (0x4000003d)
// Function key F5.
+ value SDLK_F5 (0x4000003e)
// Function key F6.
+ value SDLK_F6 (0x4000003f)
// Function key F7.
+ value SDLK_F7 (0x40000040)
// Function key F8.
+ value SDLK_F8 (0x40000041)
// Function key F9.
+ value SDLK_F9 (0x40000042)
// Letter `G` key.
+ value SDLK_G (0x67)
// Grave / backtick `` ` `` key.
+ value SDLK_GRAVE (0x60)
// Letter `H` key.
+ value SDLK_H (0x68)
// Home key.
+ value SDLK_HOME (0x4000004a)
// Letter `I` key.
+ value SDLK_I (0x69)
// Insert key.
+ value SDLK_INSERT (0x40000049)
// Letter `J` key.
+ value SDLK_J (0x6a)
// Letter `K` key.
+ value SDLK_K (0x6b)
// Keypad `0` key.
+ value SDLK_KP_0 (0x40000062)
// Keypad `1` key.
+ value SDLK_KP_1 (0x40000059)
// Keypad `2` key.
+ value SDLK_KP_2 (0x4000005a)
// Keypad `3` key.
+ value SDLK_KP_3 (0x4000005b)
// Keypad `4` key.
+ value SDLK_KP_4 (0x4000005c)
// Keypad `5` key.
+ value SDLK_KP_5 (0x4000005d)
// Keypad `6` key.
+ value SDLK_KP_6 (0x4000005e)
// Keypad `7` key.
+ value SDLK_KP_7 (0x4000005f)
// Keypad `8` key.
+ value SDLK_KP_8 (0x40000060)
// Keypad `9` key.
+ value SDLK_KP_9 (0x40000061)
// Keypad `/` key.
+ value SDLK_KP_DIVIDE (0x40000054)
// Keypad Enter key.
+ value SDLK_KP_ENTER (0x40000058)
// Keypad `=` key.
+ value SDLK_KP_EQUALS (0x40000067)
// Keypad `-` key.
+ value SDLK_KP_MINUS (0x40000056)
// Keypad `*` key.
+ value SDLK_KP_MULTIPLY (0x40000055)
// Keypad `.` key.
+ value SDLK_KP_PERIOD (0x40000063)
// Keypad `+` key.
+ value SDLK_KP_PLUS (0x40000057)
// Letter `L` key.
+ value SDLK_L (0x6c)
// Left Alt key.
+ value SDLK_LALT (0x400000e2)
// Left Control key.
+ value SDLK_LCTRL (0x400000e0)
// Left arrow key.
+ value SDLK_LEFT (0x40000050)
// Left bracket `[` key.
+ value SDLK_LEFTBRACKET (0x5b)
// Left GUI (Super/Command/Win) key.
+ value SDLK_LGUI (0x400000e3)
// Left Shift key.
+ value SDLK_LSHIFT (0x400000e1)
// Letter `M` key.
+ value SDLK_M (0x6d)
// Minus `-` key.
+ value SDLK_MINUS (0x2d)
// Letter `N` key.
+ value SDLK_N (0x6e)
// Num Lock / Clear key.
+ value SDLK_NUMLOCKCLEAR (0x40000053)
// Letter `O` key.
+ value SDLK_O (0x6f)
// Letter `P` key.
+ value SDLK_P (0x70)
// Page Down key.
+ value SDLK_PAGEDOWN (0x4000004e)
// Page Up key.
+ value SDLK_PAGEUP (0x4000004b)
// Pause / Break key.
+ value SDLK_PAUSE (0x40000048)
// Period `.` key.
+ value SDLK_PERIOD (0x2e)
// Print Screen key.
+ value SDLK_PRINTSCREEN (0x40000046)
// Letter `Q` key.
+ value SDLK_Q (0x71)
// Letter `R` key.
+ value SDLK_R (0x72)
// Right Alt key.
+ value SDLK_RALT (0x400000e6)
// Right Control key.
+ value SDLK_RCTRL (0x400000e4)
// Return / Enter key.
+ value SDLK_RETURN (0x0d)
// Right GUI (Super/Command/Win) key.
+ value SDLK_RGUI (0x400000e7)
// Right arrow key.
+ value SDLK_RIGHT (0x4000004f)
// Right bracket `]` key.
+ value SDLK_RIGHTBRACKET (0x5d)
// Right Shift key.
+ value SDLK_RSHIFT (0x400000e5)
// Letter `S` key.
+ value SDLK_S (0x73)
// Scroll Lock key.
+ value SDLK_SCROLLLOCK (0x40000047)
// Semicolon `;` key.
+ value SDLK_SEMICOLON (0x3b)
// Slash `/` key.
+ value SDLK_SLASH (0x2f)
// Spacebar key.
+ value SDLK_SPACE (0x20)
// Letter `T` key.
+ value SDLK_T (0x74)
// Tab key.
+ value SDLK_TAB (0x09)
// Letter `U` key.
+ value SDLK_U (0x75)
// Unknown keycode.
+ value SDLK_UNKNOWN (0x00)
// Up arrow key.
+ value SDLK_UP (0x40000052)
// Letter `V` key.
+ value SDLK_V (0x76)
// Letter `W` key.
+ value SDLK_W (0x77)
// Letter `X` key.
+ value SDLK_X (0x78)
// Letter `Y` key.
+ value SDLK_Y (0x79)
// Letter `Z` key.
+ value SDLK_Z (0x7a)
// Clickable button tray menu entry.
+ value TRAYENTRY_BUTTON (0x00000001)
// Toggleable checkbox tray menu entry.
+ value TRAYENTRY_CHECKBOX (0x00000002)
// Checked state for a checkbox tray menu entry.
+ value TRAYENTRY_CHECKED (0x40000000)
// Disabled (greyed-out) tray menu entry.
+ value TRAYENTRY_DISABLED (0x80000000)
// Submenu parent tray menu entry.
+ value TRAYENTRY_SUBMENU (0x00000004)
// Center the window on the display.
+ value WINDOWPOS_CENTERED (0x2fff0000)
// Let the window manager choose the window position.
+ value WINDOWPOS_UNDEFINED (0x1fff0000)
// Window should always be above others.
+ value WINDOW_ALWAYS_ON_TOP (0x0000000000010000)
// No window decoration.
+ value WINDOW_BORDERLESS (0x0000000000000010)
// Window is in fullscreen mode.
+ value WINDOW_FULLSCREEN (0x0000000000000001)
// Window is neither mapped onto the desktop nor shown in the taskbar/dock.
+ value WINDOW_HIDDEN (0x0000000000000008)
// Window uses high pixel density back buffer if possible.
+ value WINDOW_HIGH_PIXEL_DENSITY (0x0000000000002000)
// Window has input focus.
+ value WINDOW_INPUT_FOCUS (0x0000000000000200)
// Window is maximized.
+ value WINDOW_MAXIMIZED (0x0000000000000080)
// Window usable with a Metal view.
+ value WINDOW_METAL (0x0000000020000000)
// Window is minimized.
+ value WINDOW_MINIMIZED (0x0000000000000040)
// Window has mouse focus.
+ value WINDOW_MOUSE_FOCUS (0x0000000000000400)
// Window has grabbed mouse input.
+ value WINDOW_MOUSE_GRABBED (0x0000000000000100)
// Window is occluded.
+ value WINDOW_OCCLUDED (0x0000000000000004)
// Window usable with an OpenGL context.
+ value WINDOW_OPENGL (0x0000000000000002)
// Window should be treated as a popup menu.
+ value WINDOW_POPUP_MENU (0x0000000000080000)
// Window can be resized.
+ value WINDOW_RESIZABLE (0x0000000000000020)
// Window should be treated as a tooltip.
+ value WINDOW_TOOLTIP (0x0000000000040000)
// Window has a transparent framebuffer.
+ value WINDOW_TRANSPARENT (0x0000000040000000)
// Window should be treated as a utility window.
+ value WINDOW_UTILITY (0x0000000000020000)
// Window usable with a Vulkan surface.
+ value WINDOW_VULKAN (0x0000000010000000)
```

### AUDIO_DEVICE_DEFAULT_PLAYBACK

Default system audio playback device ID.

### AUDIO_DEVICE_DEFAULT_RECORDING

Default system audio recording device ID.

### AUDIO_F32

32-bit native-endian IEEE float audio sample format.

### AUDIO_S16

Signed 16-bit native-endian PCM audio sample format.

### AUDIO_S32

Signed 32-bit native-endian PCM audio sample format.

### AUDIO_S8

Signed 8-bit PCM audio sample format.

### AUDIO_U8

Unsigned 8-bit PCM audio sample format.

### BLENDMODE_ADD

Additive blending: `dstRGB = (srcRGB * srcA) + dstRGB`.

### BLENDMODE_BLEND

Alpha blending: `dstRGB = (srcRGB * srcA) + (dstRGB * (1 - srcA))`.

### BLENDMODE_BLEND_PREMULTIPLIED

Premultiplied alpha blending.

### BLENDMODE_MOD

Color modulate: `dstRGB = srcRGB * dstRGB`.

### BLENDMODE_MUL

Color multiply: `dstRGB = (srcRGB * dstRGB) + (dstRGB * (1 - srcA))`.

### BLENDMODE_NONE

No blending: `dstRGBA = srcRGBA`.

### BUTTON_LEFT

Left mouse button index.

### BUTTON_LMASK

Bitmask for `BUTTON_LEFT` in mouse state bitfields.

### BUTTON_MIDDLE

Middle mouse button index.

### BUTTON_MMASK

Bitmask for `BUTTON_MIDDLE` in mouse state bitfields.

### BUTTON_RIGHT

Right mouse button index.

### BUTTON_RMASK

Bitmask for `BUTTON_RIGHT` in mouse state bitfields.

### BUTTON_X1

Extra mouse button 1 (typically "Back").

### BUTTON_X1MASK

Bitmask for `BUTTON_X1` in mouse state bitfields.

### BUTTON_X2

Extra mouse button 2 (typically "Forward").

### BUTTON_X2MASK

Bitmask for `BUTTON_X2` in mouse state bitfields.

### EVENT_AUDIO_DEVICE_ADDED

Audio device added (`AudioDeviceEvent`).

### EVENT_AUDIO_DEVICE_FORMAT_CHANGED

Audio device format changed (`AudioDeviceEvent`).

### EVENT_AUDIO_DEVICE_REMOVED

Audio device removed (`AudioDeviceEvent`).

### EVENT_CLIPBOARD_UPDATE

Clipboard contents changed.

### EVENT_DISPLAY_ADDED

Display was connected (`DisplayEvent`).

### EVENT_DISPLAY_CONTENT_SCALE_CHANGED

Display content scale changed (`DisplayEvent`).

### EVENT_DISPLAY_CURRENT_MODE_CHANGED

Display current mode changed (`DisplayEvent`).

### EVENT_DISPLAY_DESKTOP_MODE_CHANGED

Display desktop mode changed (`DisplayEvent`).

### EVENT_DISPLAY_MOVED

Display position changed (`DisplayEvent`).

### EVENT_DISPLAY_ORIENTATION

Display orientation changed (`DisplayEvent`).

### EVENT_DISPLAY_REMOVED

Display was disconnected (`DisplayEvent`).

### EVENT_DISPLAY_USABLE_BOUNDS_CHANGED

Display usable bounds changed (`DisplayEvent`).

### EVENT_DROP_BEGIN

Drag-and-drop sequence started (`DropEvent`).

### EVENT_DROP_COMPLETE

Drag-and-drop sequence completed (`DropEvent`).

### EVENT_DROP_FILE

Drag-and-drop file path (`DropEvent`).

### EVENT_DROP_POSITION

Drag-and-drop cursor position update (`DropEvent`).

### EVENT_DROP_TEXT

Drag-and-drop plain text (`DropEvent`).

### EVENT_GAMEPAD_ADDED

Gamepad connected (`GamepadDeviceEvent`).

### EVENT_GAMEPAD_AXIS_MOTION

Gamepad axis moved (`GamepadAxisEvent`).

### EVENT_GAMEPAD_BUTTON_DOWN

Gamepad button pressed (`GamepadButtonEvent`).

### EVENT_GAMEPAD_BUTTON_UP

Gamepad button released (`GamepadButtonEvent`).

### EVENT_GAMEPAD_REMAPPED

Gamepad mapping updated (`GamepadDeviceEvent`).

### EVENT_GAMEPAD_REMOVED

Gamepad disconnected (`GamepadDeviceEvent`).

### EVENT_GAMEPAD_STEAM_HANDLE_UPDATED

Gamepad Steam handle updated (`GamepadDeviceEvent`).

### EVENT_GAMEPAD_UPDATE_COMPLETE

Gamepad state update completed (`GamepadDeviceEvent`).

### EVENT_KEY_DOWN

Key pressed (`KeyboardEvent`).

### EVENT_KEY_UP

Key released (`KeyboardEvent`).

### EVENT_LAST

Upper bound (exclusive) for user-defined event types.

### EVENT_MOUSE_BUTTON_DOWN

Mouse button pressed (`MouseButtonEvent`).

### EVENT_MOUSE_BUTTON_UP

Mouse button released (`MouseButtonEvent`).

### EVENT_MOUSE_MOTION

Mouse moved (`MouseMotionEvent`).

### EVENT_MOUSE_WHEEL

Mouse wheel scrolled (`MouseWheelEvent`).

### EVENT_QUIT

User-requested application quit.

### EVENT_SYSTEM_THEME_CHANGED

The OS color scheme (light/dark theme) changed.

### EVENT_TEXT_EDITING

IME text composition update (`TextEditingEvent`).

### EVENT_TEXT_INPUT

UTF-8 text input (`TextInputEvent`).

### EVENT_USER

First event type reserved for user-defined events registered via `register_events()`.

### EVENT_WINDOW_CLOSE_REQUESTED

Window manager requested that the window close.

### EVENT_WINDOW_DESTROYED

Window has been destroyed.

### EVENT_WINDOW_DISPLAY_CHANGED

Window moved to display `data1`.

### EVENT_WINDOW_DISPLAY_SCALE_CHANGED

Window display scale changed.

### EVENT_WINDOW_ENTER_FULLSCREEN

Window entered fullscreen mode.

### EVENT_WINDOW_EXPOSED

Window should be redrawn.

### EVENT_WINDOW_FOCUS_GAINED

Window gained keyboard focus.

### EVENT_WINDOW_FOCUS_LOST

Window lost keyboard focus.

### EVENT_WINDOW_HIDDEN

Window has been hidden.

### EVENT_WINDOW_LEAVE_FULLSCREEN

Window left fullscreen mode.

### EVENT_WINDOW_MAXIMIZED

Window has been maximized.

### EVENT_WINDOW_MINIMIZED

Window has been minimized.

### EVENT_WINDOW_MOUSE_ENTER

Mouse entered the window.

### EVENT_WINDOW_MOUSE_LEAVE

Mouse left the window.

### EVENT_WINDOW_MOVED

Window moved to `(data1, data2)` in screen coordinates.

### EVENT_WINDOW_OCCLUDED

Window became occluded.

### EVENT_WINDOW_PIXEL_SIZE_CHANGED

Window pixel size changed to `(data1, data2)` in physical pixels.

### EVENT_WINDOW_RESIZED

Window resized to `(data1, data2)` in logical screen coordinates.

### EVENT_WINDOW_RESTORED

Window has been restored.

### EVENT_WINDOW_SAFE_AREA_CHANGED

Window safe area changed.

### EVENT_WINDOW_SHOWN

Window has been shown.

### HINT_APP_ID

Hint specifying the reverse-DNS application identifier (e.g. `"com.example.app"`).

### HINT_APP_NAME

Hint specifying the human-readable application name.

### HINT_AUDIO_DRIVER

Hint selecting the audio backend (e.g. `"dummy"`, `"pulseaudio"`, `"alsa"`).

### HINT_RENDER_DRIVER

Hint selecting the 2D renderer backend (e.g. `"software"`, `"vulkan"`, `"opengl"`).

### HINT_RENDER_VSYNC

Hint setting default renderer vertical sync.

### HINT_VIDEO_DRIVER

Hint selecting the video backend (e.g. `"dummy"`, `"wayland"`, `"x11"`).

### HINT_VIDEO_WAYLAND_ALLOW_LIBDECOR

Hint setting Wayland libdecor usage.

### HINT_VIDEO_X11_NET_WM_BYPASS_COMPOSITOR

Hint controlling X11 compositor bypass.

### INIT_AUDIO

Audio subsystem initialization flag.

### INIT_CAMERA

Camera subsystem initialization flag.

### INIT_EVENTS

Events subsystem initialization flag.

### INIT_GAMEPAD

Gamepad subsystem initialization flag (implies joystick).

### INIT_HAPTIC

Haptic (force feedback) subsystem initialization flag.

### INIT_JOYSTICK

Joystick subsystem initialization flag (implies events).

### INIT_SENSOR

Sensor subsystem initialization flag.

### INIT_VIDEO

Video subsystem initialization flag (implies events).

### KMOD_ALT

Either Alt key.

### KMOD_CAPS

Caps Lock active.

### KMOD_CTRL

Either Control key.

### KMOD_GUI

Either GUI key.

### KMOD_LALT

Left Alt modifier.

### KMOD_LCTRL

Left Control modifier.

### KMOD_LGUI

Left GUI (Super/Command/Win) modifier.

### KMOD_LSHIFT

Left Shift modifier.

### KMOD_MODE

AltGr / Mode modifier.

### KMOD_NONE

No modifier keys pressed.

### KMOD_NUM

Num Lock active.

### KMOD_RALT

Right Alt modifier.

### KMOD_RCTRL

Right Control modifier.

### KMOD_RGUI

Right GUI (Super/Command/Win) modifier.

### KMOD_RSHIFT

Right Shift modifier.

### KMOD_SCROLL

Scroll Lock active.

### KMOD_SHIFT

Either Shift key.

### MESSAGEBOX_ERROR

Error dialog icon.

### MESSAGEBOX_INFORMATION

Informational dialog icon.

### MESSAGEBOX_WARNING

Warning dialog icon.

### MOUSEWHEEL_FLIPPED

Flipped ("natural") mouse wheel scroll direction; multiply `x`/`y` by `-1` to normalize.

### MOUSEWHEEL_NORMAL

Normal mouse wheel scroll direction.

### PIXELFORMAT_ABGR8888

32-bit ABGR8888 packed pixel format.

### PIXELFORMAT_ARGB8888

32-bit ARGB8888 packed pixel format.

### PIXELFORMAT_BGRA8888

32-bit BGRA8888 packed pixel format.

### PIXELFORMAT_RGB24

24-bit RGB pixel format in byte order `[R, G, B]`.

### PIXELFORMAT_RGBA32

32-bit RGBA pixel format in byte order `[R, G, B, A]` (little-endian alias of `PIXELFORMAT_ABGR8888`).

### PIXELFORMAT_RGBA8888

32-bit RGBA8888 packed pixel format.

### RENDERER_VSYNC_ADAPTIVE

Enable adaptive vertical sync (fall back to immediate presentation on late frames).

### RENDERER_VSYNC_DISABLED

Disable vertical sync.

### SCANCODE_0

Physical `0` key.

### SCANCODE_1

Physical `1` key.

### SCANCODE_2

Physical `2` key.

### SCANCODE_3

Physical `3` key.

### SCANCODE_4

Physical `4` key.

### SCANCODE_5

Physical `5` key.

### SCANCODE_6

Physical `6` key.

### SCANCODE_7

Physical `7` key.

### SCANCODE_8

Physical `8` key.

### SCANCODE_9

Physical `9` key.

### SCANCODE_A

Physical `A` key.

### SCANCODE_APOSTROPHE

Physical Apostrophe key.

### SCANCODE_B

Physical `B` key.

### SCANCODE_BACKSLASH

Physical Backslash key.

### SCANCODE_BACKSPACE

Physical Backspace key.

### SCANCODE_C

Physical `C` key.

### SCANCODE_CAPSLOCK

Physical Caps Lock key.

### SCANCODE_COMMA

Physical Comma key.

### SCANCODE_COUNT

Total number of defined SDL3 scancodes (array length for keyboard state).

### SCANCODE_D

Physical `D` key.

### SCANCODE_DELETE

Physical Delete key.

### SCANCODE_DOWN

Physical Down Arrow key.

### SCANCODE_E

Physical `E` key.

### SCANCODE_END

Physical End key.

### SCANCODE_EQUALS

Physical Equals key.

### SCANCODE_ESCAPE

Physical Escape key.

### SCANCODE_F

Physical `F` key.

### SCANCODE_F1

Physical F1 key.

### SCANCODE_F10

Physical F10 key.

### SCANCODE_F11

Physical F11 key.

### SCANCODE_F12

Physical F12 key.

### SCANCODE_F2

Physical F2 key.

### SCANCODE_F3

Physical F3 key.

### SCANCODE_F4

Physical F4 key.

### SCANCODE_F5

Physical F5 key.

### SCANCODE_F6

Physical F6 key.

### SCANCODE_F7

Physical F7 key.

### SCANCODE_F8

Physical F8 key.

### SCANCODE_F9

Physical F9 key.

### SCANCODE_G

Physical `G` key.

### SCANCODE_GRAVE

Physical Grave / Backtick key.

### SCANCODE_H

Physical `H` key.

### SCANCODE_HOME

Physical Home key.

### SCANCODE_I

Physical `I` key.

### SCANCODE_INSERT

Physical Insert key.

### SCANCODE_J

Physical `J` key.

### SCANCODE_K

Physical `K` key.

### SCANCODE_KP_0

Physical Keypad `0` key.

### SCANCODE_KP_1

Physical Keypad `1` key.

### SCANCODE_KP_2

Physical Keypad `2` key.

### SCANCODE_KP_3

Physical Keypad `3` key.

### SCANCODE_KP_4

Physical Keypad `4` key.

### SCANCODE_KP_5

Physical Keypad `5` key.

### SCANCODE_KP_6

Physical Keypad `6` key.

### SCANCODE_KP_7

Physical Keypad `7` key.

### SCANCODE_KP_8

Physical Keypad `8` key.

### SCANCODE_KP_9

Physical Keypad `9` key.

### SCANCODE_KP_DIVIDE

Physical Keypad `/` key.

### SCANCODE_KP_ENTER

Physical Keypad Enter key.

### SCANCODE_KP_EQUALS

Physical Keypad `=` key.

### SCANCODE_KP_MINUS

Physical Keypad `-` key.

### SCANCODE_KP_MULTIPLY

Physical Keypad `*` key.

### SCANCODE_KP_PERIOD

Physical Keypad `.` key.

### SCANCODE_KP_PLUS

Physical Keypad `+` key.

### SCANCODE_L

Physical `L` key.

### SCANCODE_LALT

Physical Left Alt key.

### SCANCODE_LCTRL

Physical Left Control key.

### SCANCODE_LEFT

Physical Left Arrow key.

### SCANCODE_LEFTBRACKET

Physical Left Bracket key.

### SCANCODE_LGUI

Physical Left GUI key.

### SCANCODE_LSHIFT

Physical Left Shift key.

### SCANCODE_M

Physical `M` key.

### SCANCODE_MINUS

Physical Minus key.

### SCANCODE_N

Physical `N` key.

### SCANCODE_NUMLOCKCLEAR

Physical Num Lock / Clear key.

### SCANCODE_O

Physical `O` key.

### SCANCODE_P

Physical `P` key.

### SCANCODE_PAGEDOWN

Physical Page Down key.

### SCANCODE_PAGEUP

Physical Page Up key.

### SCANCODE_PAUSE

Physical Pause key.

### SCANCODE_PERIOD

Physical Period key.

### SCANCODE_PRINTSCREEN

Physical Print Screen key.

### SCANCODE_Q

Physical `Q` key.

### SCANCODE_R

Physical `R` key.

### SCANCODE_RALT

Physical Right Alt key.

### SCANCODE_RCTRL

Physical Right Control key.

### SCANCODE_RETURN

Physical Return / Enter key.

### SCANCODE_RGUI

Physical Right GUI key.

### SCANCODE_RIGHT

Physical Right Arrow key.

### SCANCODE_RIGHTBRACKET

Physical Right Bracket key.

### SCANCODE_RSHIFT

Physical Right Shift key.

### SCANCODE_S

Physical `S` key.

### SCANCODE_SCROLLLOCK

Physical Scroll Lock key.

### SCANCODE_SEMICOLON

Physical Semicolon key.

### SCANCODE_SLASH

Physical Slash key.

### SCANCODE_SPACE

Physical Spacebar key.

### SCANCODE_T

Physical `T` key.

### SCANCODE_TAB

Physical Tab key.

### SCANCODE_U

Physical `U` key.

### SCANCODE_UNKNOWN

Unknown scancode.

### SCANCODE_UP

Physical Up Arrow key.

### SCANCODE_V

Physical `V` key.

### SCANCODE_W

Physical `W` key.

### SCANCODE_X

Physical `X` key.

### SCANCODE_Y

Physical `Y` key.

### SCANCODE_Z

Physical `Z` key.

### SDLK_0

Digit `0` key.

### SDLK_1

Digit `1` key.

### SDLK_2

Digit `2` key.

### SDLK_3

Digit `3` key.

### SDLK_4

Digit `4` key.

### SDLK_5

Digit `5` key.

### SDLK_6

Digit `6` key.

### SDLK_7

Digit `7` key.

### SDLK_8

Digit `8` key.

### SDLK_9

Digit `9` key.

### SDLK_A

Letter `A` key.

### SDLK_APOSTROPHE

Apostrophe `'` key.

### SDLK_B

Letter `B` key.

### SDLK_BACKSLASH

Backslash `\` key.

### SDLK_BACKSPACE

Backspace key.

### SDLK_C

Letter `C` key.

### SDLK_CAPSLOCK

Caps Lock key.

### SDLK_COMMA

Comma `,` key.

### SDLK_D

Letter `D` key.

### SDLK_DELETE

Delete key.

### SDLK_DOWN

Down arrow key.

### SDLK_E

Letter `E` key.

### SDLK_END

End key.

### SDLK_EQUALS

Equals `=` key.

### SDLK_ESCAPE

Escape key.

### SDLK_F

Letter `F` key.

### SDLK_F1

Function key F1.

### SDLK_F10

Function key F10.

### SDLK_F11

Function key F11.

### SDLK_F12

Function key F12.

### SDLK_F2

Function key F2.

### SDLK_F3

Function key F3.

### SDLK_F4

Function key F4.

### SDLK_F5

Function key F5.

### SDLK_F6

Function key F6.

### SDLK_F7

Function key F7.

### SDLK_F8

Function key F8.

### SDLK_F9

Function key F9.

### SDLK_G

Letter `G` key.

### SDLK_GRAVE

Grave / backtick `` ` `` key.

### SDLK_H

Letter `H` key.

### SDLK_HOME

Home key.

### SDLK_I

Letter `I` key.

### SDLK_INSERT

Insert key.

### SDLK_J

Letter `J` key.

### SDLK_K

Letter `K` key.

### SDLK_KP_0

Keypad `0` key.

### SDLK_KP_1

Keypad `1` key.

### SDLK_KP_2

Keypad `2` key.

### SDLK_KP_3

Keypad `3` key.

### SDLK_KP_4

Keypad `4` key.

### SDLK_KP_5

Keypad `5` key.

### SDLK_KP_6

Keypad `6` key.

### SDLK_KP_7

Keypad `7` key.

### SDLK_KP_8

Keypad `8` key.

### SDLK_KP_9

Keypad `9` key.

### SDLK_KP_DIVIDE

Keypad `/` key.

### SDLK_KP_ENTER

Keypad Enter key.

### SDLK_KP_EQUALS

Keypad `=` key.

### SDLK_KP_MINUS

Keypad `-` key.

### SDLK_KP_MULTIPLY

Keypad `*` key.

### SDLK_KP_PERIOD

Keypad `.` key.

### SDLK_KP_PLUS

Keypad `+` key.

### SDLK_L

Letter `L` key.

### SDLK_LALT

Left Alt key.

### SDLK_LCTRL

Left Control key.

### SDLK_LEFT

Left arrow key.

### SDLK_LEFTBRACKET

Left bracket `[` key.

### SDLK_LGUI

Left GUI (Super/Command/Win) key.

### SDLK_LSHIFT

Left Shift key.

### SDLK_M

Letter `M` key.

### SDLK_MINUS

Minus `-` key.

### SDLK_N

Letter `N` key.

### SDLK_NUMLOCKCLEAR

Num Lock / Clear key.

### SDLK_O

Letter `O` key.

### SDLK_P

Letter `P` key.

### SDLK_PAGEDOWN

Page Down key.

### SDLK_PAGEUP

Page Up key.

### SDLK_PAUSE

Pause / Break key.

### SDLK_PERIOD

Period `.` key.

### SDLK_PRINTSCREEN

Print Screen key.

### SDLK_Q

Letter `Q` key.

### SDLK_R

Letter `R` key.

### SDLK_RALT

Right Alt key.

### SDLK_RCTRL

Right Control key.

### SDLK_RETURN

Return / Enter key.

### SDLK_RGUI

Right GUI (Super/Command/Win) key.

### SDLK_RIGHT

Right arrow key.

### SDLK_RIGHTBRACKET

Right bracket `]` key.

### SDLK_RSHIFT

Right Shift key.

### SDLK_S

Letter `S` key.

### SDLK_SCROLLLOCK

Scroll Lock key.

### SDLK_SEMICOLON

Semicolon `;` key.

### SDLK_SLASH

Slash `/` key.

### SDLK_SPACE

Spacebar key.

### SDLK_T

Letter `T` key.

### SDLK_TAB

Tab key.

### SDLK_U

Letter `U` key.

### SDLK_UNKNOWN

Unknown keycode.

### SDLK_UP

Up arrow key.

### SDLK_V

Letter `V` key.

### SDLK_W

Letter `W` key.

### SDLK_X

Letter `X` key.

### SDLK_Y

Letter `Y` key.

### SDLK_Z

Letter `Z` key.

### TRAYENTRY_BUTTON

Clickable button tray menu entry.

### TRAYENTRY_CHECKBOX

Toggleable checkbox tray menu entry.

### TRAYENTRY_CHECKED

Checked state for a checkbox tray menu entry.

### TRAYENTRY_DISABLED

Disabled (greyed-out) tray menu entry.

### TRAYENTRY_SUBMENU

Submenu parent tray menu entry.

### WINDOWPOS_CENTERED

Center the window on the display.

### WINDOWPOS_UNDEFINED

Let the window manager choose the window position.

### WINDOW_ALWAYS_ON_TOP

Window should always be above others.

### WINDOW_BORDERLESS

No window decoration.

### WINDOW_FULLSCREEN

Window is in fullscreen mode.

### WINDOW_HIDDEN

Window is neither mapped onto the desktop nor shown in the taskbar/dock.

### WINDOW_HIGH_PIXEL_DENSITY

Window uses high pixel density back buffer if possible.

### WINDOW_INPUT_FOCUS

Window has input focus.

### WINDOW_MAXIMIZED

Window is maximized.

### WINDOW_METAL

Window usable with a Metal view.

### WINDOW_MINIMIZED

Window is minimized.

### WINDOW_MOUSE_FOCUS

Window has mouse focus.

### WINDOW_MOUSE_GRABBED

Window has grabbed mouse input.

### WINDOW_OCCLUDED

Window is occluded.

### WINDOW_OPENGL

Window usable with an OpenGL context.

### WINDOW_POPUP_MENU

Window should be treated as a popup menu.

### WINDOW_RESIZABLE

Window can be resized.

### WINDOW_TOOLTIP

Window should be treated as a tooltip.

### WINDOW_TRANSPARENT

Window has a transparent framebuffer.

### WINDOW_UTILITY

Window should be treated as a utility window.

### WINDOW_VULKAN

Window usable with a Vulkan surface.

## Enums for 'main'

```js
// Audio sample format for `AudioSpec`.
+ enum AudioFormat : u32 { unsigned8 (0x0008), signed8 (0x8008), signed16 (0x8010), signed32 (0x8020), float32 (0x8120) }
// Window attention-flash operation for `Window.flash()`.
+ enum FlashOperation : i32 { cancel (0), briefly (1), until_focused (2) }
// Texture flip orientation flags for `Renderer.render_texture_rotated`.
+ enum FlipMode : i32 { none (0), horizontal (1), vertical (2) }
// Standard SDL3 gamepad analog axes.
+ enum GamepadAxis : i32 { invalid (-1), left_x (0), left_y (1), right_x (2), right_y (3), left_trigger (4), right_trigger (5) }
// Standard SDL3 gamepad button identifiers (Xbox/PlayStation/Nintendo positional layout).
+ enum GamepadButton : i32 { invalid (-1), south (0), east (1), west (2), north (3), back (4), guide (5), start (6), left_stick (7), right_stick (8), left_shoulder (9), right_shoulder (10), dpad_up (11), dpad_down (12), dpad_left (13), dpad_right (14) }
// Result returned from a `Window.set_hit_test()` callback for custom borderless windows.
+ enum HitTestResult : i32 { normal (0), draggable (1), resize_top_left (2), resize_top (3), resize_top_right (4), resize_right (5), resize_bottom_right (6), resize_bottom (7), resize_bottom_left (8), resize_left (9) }
// How logical presentation maps a virtual canvas onto the physical renderer output.
+ enum LogicalPresentation : i32 { disabled (0), stretch (1), letterbox (2), overscan (3), integer_scale (4) }
// Texture sampling / scaling filter mode.
+ enum ScaleMode : i32 { nearest (0), linear (1) }
// Standard OS cursor shapes.
+ enum SystemCursor : i32 { default_ (0), text (1), wait (2), crosshair (3), progress (4), nwse_resize (5), nesw_resize (6), ew_resize (7), ns_resize (8), move (9), not_allowed (10), pointer (11) }
// OS color scheme preference returned by `get_system_theme()`.
+ enum SystemTheme : i32 { unknown (0), light (1), dark (2) }
// Access pattern for an SDL3 texture.
+ enum TextureAccess : i32 { static_ (0), streaming (1), target (2) }
```

### AudioFormat

Audio sample format for `AudioSpec`.

### FlashOperation

Window attention-flash operation for `Window.flash()`.

### FlipMode

Texture flip orientation flags for `Renderer.render_texture_rotated`.

### GamepadAxis

Standard SDL3 gamepad analog axes.

### GamepadButton

Standard SDL3 gamepad button identifiers (Xbox/PlayStation/Nintendo positional layout).

### HitTestResult

Result returned from a `Window.set_hit_test()` callback for custom borderless windows.

### LogicalPresentation

How logical presentation maps a virtual canvas onto the physical renderer output.

### ScaleMode

Texture sampling / scaling filter mode.

### SystemCursor

Standard OS cursor shapes.

### SystemTheme

OS color scheme preference returned by `get_system_theme()`.

### TextureAccess

Access pattern for an SDL3 texture.

## Functions for 'main'

```js
// Clears all data currently owned by this process on the system clipboard.
+ fn clear_clipboard_data() bool
// Returns `true` if the OS mouse cursor is currently visible.
+ fn cursor_visible() bool
// Sleeps the current thread for at least `ms` milliseconds.
+ fn delay(ms: u32) void
// Sleeps the current thread for at least `ns` nanoseconds.
+ fn delay_ns(ns: u64) void
// Retrieves clipboard data for `mime_type` into a newly allocated `Array[u8]`, or `null` if unavailable.
+ fn get_clipboard_data(mime_type: String) ?Array[u8]
// Buffer-reusing clipboard read that copies data for `mime_type` directly into `out`.
+ fn get_clipboard_data_into(mime_type: String, out: local mut &[u8]) ?uint
// Returns the current UTF-8 text from the system clipboard, or `""` if empty or unavailable.
+ fn get_clipboard_text() String
// Returns the current desktop `DisplayMode` for `display_id`, or `null` on error.
+ fn get_desktop_display_mode(display_id: u32) ?DisplayMode
// Returns the desktop bounds rectangle of `display_id` in global screen coordinates, or `null` on error.
+ fn get_display_bounds(display_id: u32) ?Rect
// Returns the HiDPI content scale factor for `display_id` (e.g. `1.0`, `1.5`, `2.0`), or `0.0` on error.
+ fn get_display_content_scale(display_id: u32) f32
// Returns the human-readable name of `display_id`, or `""` if unknown.
+ fn get_display_name(display_id: u32) String
// Returns the usable desktop bounds (excluding docks/taskbars) of `display_id`, or `null` on error.
+ fn get_display_usable_bounds(display_id: u32) ?Rect
// Returns the display IDs of all connected monitors.
+ fn get_displays() Array[u32]
// Returns the last SDL3 error message on the current thread, or `""` if none is set.
+ fn get_error() String
// Returns the instance IDs of all currently connected gamepads. Requires `INIT_GAMEPAD`.
+ fn get_gamepads() Array[u32]
// Returns `(button_mask, x, y)` for the mouse position in global desktop coordinates.
+ fn get_global_mouse_state() (u32, f32, f32)
// Returns the current value of an SDL3 hint, or `null` if unset.
+ fn get_hint(name: String) ?String
// Returns the human-readable name for a keycode (`SDLK_*`), or `""` if unknown.
+ fn get_key_name(key: u32) String
// Returns a zero-copy slice of SDL's internal keyboard state indexed by `SCANCODE_*`.
+ fn get_keyboard_state() local &[bool]
// Returns the current keyboard modifier bitmask (`KMOD_*`).
+ fn get_mod_state() u16
// Returns `(button_mask, x, y)` for the mouse position relative to the focused window in logical coordinates.
+ fn get_mouse_state() (u32, f32, f32)
// Returns the number of available 2D renderer drivers.
+ fn get_num_render_drivers() i32
// Returns the current value of the platform's high-resolution performance counter.
+ fn get_performance_counter() u64
// Returns the tick frequency (counts per second) of `get_performance_counter()`.
+ fn get_performance_frequency() u64
// Returns the display ID of the primary monitor, or `0` on failure.
+ fn get_primary_display() u32
// Returns the current UTF-8 text from the X11/Wayland primary selection, or `""` if unavailable.
+ fn get_primary_selection_text() String
// Returns `(button_mask, dx, dy)` for mouse motion delta since the last call to `get_relative_mouse_state()`.
+ fn get_relative_mouse_state() (u32, f32, f32)
// Returns the name of the 2D renderer driver at `index`, or `""` if out of range.
+ fn get_render_driver(index: i32) String
// Returns the OS color scheme preference (`SystemTheme.light`, `.dark`, or `.unknown`).
+ fn get_system_theme() SystemTheme
// Returns milliseconds elapsed since SDL library initialization.
+ fn get_ticks() u64
// Returns nanoseconds elapsed since SDL library initialization.
+ fn get_ticks_ns() u64
// Returns the linked SDL3 version number encoded as `major * 1_000_000 + minor * 1_000 + patch`.
+ fn get_version() i32
// Returns `true` if the system clipboard offers data in `mime_type` (e.g. `"image/png"`, `"text/html"`).
+ fn has_clipboard_data(mime_type: String) bool
// Returns `true` if the system clipboard currently contains non-empty text.
+ fn has_clipboard_text() bool
// Returns `true` if the primary selection currently contains non-empty text.
+ fn has_primary_selection_text() bool
// Hides the OS mouse cursor.
+ fn hide_cursor() bool
// Initializes the specified SDL3 subsystems (e.g. `INIT_VIDEO | INIT_AUDIO`).
+ fn init(flags: u32) void !SdlError
// Initializes additional SDL3 subsystems after `init()`.
+ fn init_subsystem(flags: u32) void !SdlError
// Returns `true` if `instance_id` corresponds to a supported SDL3 gamepad.
+ fn is_gamepad(instance_id: u32) bool
// Returns `true` if the physical key identified by `scancode` (`SCANCODE_*`) is currently pressed.
+ fn is_scancode_pressed(scancode: u32) bool
// Opens a URL or URI in the user's default OS handler (e.g. web browser or file manager).
+ fn open_url(url: String) bool
// Polls the next queued event, returning `null` when the queue is empty.
+ fn poll_event() ?Event
// Zero-copy event poll that writes directly into `out`. Returns `true` if an event was dequeued.
+ fn poll_event_into(out: local mut &Event) bool
// Polls up to `out.length` queued events directly into `out` without per-event struct copies.
+ fn poll_events_into(out: local mut &[Event]) uint
// Pumps the OS event loop, updating input state arrays. Must be called on the main thread.
+ fn pump_events() void
// Pushes an event (such as `Event.quit()` or `Event.user(...)`) onto the SDL3 event queue.
+ fn push_event(event: Event) bool
// Shuts down all initialized SDL3 subsystems. Call once before exiting.
+ fn quit() void
// Shuts down specific SDL3 subsystems initialized earlier.
+ fn quit_subsystem(flags: u32) void
// Reserves `num` custom event types starting at the returned base ID, or returns `0` on failure.
+ fn register_events(num: i32) u32
// Publishes one or more MIME-typed representations to the system clipboard.
+ fn set_clipboard_data(items: local &[ClipboardData]) bool
// Copies UTF-8 `text` to the system clipboard.
+ fn set_clipboard_text(text: String) bool
// Sets an SDL3 configuration hint (call before `init()` for driver/startup hints).
+ fn set_hint(name: String, value: String) bool
// Sets UTF-8 `text` in the X11/Wayland primary selection.
+ fn set_primary_selection_text(text: String) bool
// Shows the OS mouse cursor.
+ fn show_cursor() bool
// Opens a native OS "Open File" dialog asynchronously.
+ fn show_open_file_dialog(callback: fn(Array[String], i32)(), window: ?Window (null), filters: local &[DialogFileFilter] ([DialogFileFilter]{}), default_location: String (""), allow_many: bool (false)) void
// Opens a native OS "Select Folder" dialog asynchronously.
+ fn show_open_folder_dialog(callback: fn(Array[String], i32)(), window: ?Window (null), default_location: String (""), allow_many: bool (false)) void
// Opens a native OS "Save File" dialog asynchronously.
+ fn show_save_file_dialog(callback: fn(Array[String], i32)(), window: ?Window (null), filters: local &[DialogFileFilter] ([DialogFileFilter]{}), default_location: String ("")) void
// Displays a simple native modal message box with `MESSAGEBOX_*` flags.
+ fn show_simple_message_box(flags: u32, title: String, message: String, window: ?Window (null)) bool
// Blocks until the next event is available, returning `null` on error.
+ fn wait_event() ?Event
// Zero-copy blocking event wait that writes directly into `out`.
+ fn wait_event_into(out: local mut &Event) bool
// Blocks up to `timeout_ms` milliseconds for the next event, returning `null` on timeout or error.
+ fn wait_event_timeout(timeout_ms: i32) ?Event
// Zero-copy timed event wait that writes directly into `out`.
+ fn wait_event_timeout_into(out: local mut &Event, timeout_ms: i32) bool
// Warps the mouse cursor to `(x, y)` in logical coordinates within `window` (or the focused window if `null`).
+ fn warp_mouse_in_window(window: ?Window, x: f32, y: f32) void
```

### clear_clipboard_data

Clears all data currently owned by this process on the system clipboard.

### cursor_visible

Returns `true` if the OS mouse cursor is currently visible.

### delay

Sleeps the current thread for at least `ms` milliseconds.

### delay_ns

Sleeps the current thread for at least `ns` nanoseconds.

### get_clipboard_data

Retrieves clipboard data for `mime_type` into a newly allocated `Array[u8]`, or `null` if unavailable.

### get_clipboard_data_into

Buffer-reusing clipboard read that copies data for `mime_type` directly into `out`.

Returns the number of bytes written, or `null` if no data is available for `mime_type` or if
the payload exceeds `out.length`.

### get_clipboard_text

Returns the current UTF-8 text from the system clipboard, or `""` if empty or unavailable.

### get_desktop_display_mode

Returns the current desktop `DisplayMode` for `display_id`, or `null` on error.

### get_display_bounds

Returns the desktop bounds rectangle of `display_id` in global screen coordinates, or `null` on error.

### get_display_content_scale

Returns the HiDPI content scale factor for `display_id` (e.g. `1.0`, `1.5`, `2.0`), or `0.0` on error.

### get_display_name

Returns the human-readable name of `display_id`, or `""` if unknown.

### get_display_usable_bounds

Returns the usable desktop bounds (excluding docks/taskbars) of `display_id`, or `null` on error.

### get_displays

Returns the display IDs of all connected monitors.

### get_error

Returns the last SDL3 error message on the current thread, or `""` if none is set.

### get_gamepads

Returns the instance IDs of all currently connected gamepads. Requires `INIT_GAMEPAD`.

### get_global_mouse_state

Returns `(button_mask, x, y)` for the mouse position in global desktop coordinates.

### get_hint

Returns the current value of an SDL3 hint, or `null` if unset.

### get_key_name

Returns the human-readable name for a keycode (`SDLK_*`), or `""` if unknown.

### get_keyboard_state

Returns a zero-copy slice of SDL's internal keyboard state indexed by `SCANCODE_*`.

Updated by `pump_events()` / `poll_event()`. Valid for the lifetime of the SDL video session.

### get_mod_state

Returns the current keyboard modifier bitmask (`KMOD_*`).

### get_mouse_state

Returns `(button_mask, x, y)` for the mouse position relative to the focused window in logical coordinates.

### get_num_render_drivers

Returns the number of available 2D renderer drivers.

### get_performance_counter

Returns the current value of the platform's high-resolution performance counter.

### get_performance_frequency

Returns the tick frequency (counts per second) of `get_performance_counter()`.

### get_primary_display

Returns the display ID of the primary monitor, or `0` on failure.

### get_primary_selection_text

Returns the current UTF-8 text from the X11/Wayland primary selection, or `""` if unavailable.

### get_relative_mouse_state

Returns `(button_mask, dx, dy)` for mouse motion delta since the last call to `get_relative_mouse_state()`.

### get_render_driver

Returns the name of the 2D renderer driver at `index`, or `""` if out of range.

### get_system_theme

Returns the OS color scheme preference (`SystemTheme.light`, `.dark`, or `.unknown`).

### get_ticks

Returns milliseconds elapsed since SDL library initialization.

### get_ticks_ns

Returns nanoseconds elapsed since SDL library initialization.

### get_version

Returns the linked SDL3 version number encoded as `major * 1_000_000 + minor * 1_000 + patch`.

### has_clipboard_data

Returns `true` if the system clipboard offers data in `mime_type` (e.g. `"image/png"`, `"text/html"`).

### has_clipboard_text

Returns `true` if the system clipboard currently contains non-empty text.

### has_primary_selection_text

Returns `true` if the primary selection currently contains non-empty text.

### hide_cursor

Hides the OS mouse cursor.

### init

Initializes the specified SDL3 subsystems (e.g. `INIT_VIDEO | INIT_AUDIO`).

Must generally be called on the main thread when initializing `INIT_VIDEO`.

### init_subsystem

Initializes additional SDL3 subsystems after `init()`.

### is_gamepad

Returns `true` if `instance_id` corresponds to a supported SDL3 gamepad.

### is_scancode_pressed

Returns `true` if the physical key identified by `scancode` (`SCANCODE_*`) is currently pressed.

### open_url

Opens a URL or URI in the user's default OS handler (e.g. web browser or file manager).

### poll_event

Polls the next queued event, returning `null` when the queue is empty.

Must be called on the main thread. For hot loops that avoid copying 128-byte `Event` values,
prefer `poll_event_into()` or `poll_events_into()`.

### poll_event_into

Zero-copy event poll that writes directly into `out`. Returns `true` if an event was dequeued.

### poll_events_into

Polls up to `out.length` queued events directly into `out` without per-event struct copies.

Returns the number of events written to `out`.

### pump_events

Pumps the OS event loop, updating input state arrays. Must be called on the main thread.

### push_event

Pushes an event (such as `Event.quit()` or `Event.user(...)`) onto the SDL3 event queue.

Thread-safe: may be called from worker threads to wake up the main event loop.

### quit

Shuts down all initialized SDL3 subsystems. Call once before exiting.

### quit_subsystem

Shuts down specific SDL3 subsystems initialized earlier.

### register_events

Reserves `num` custom event types starting at the returned base ID, or returns `0` on failure.

### set_clipboard_data

Publishes one or more MIME-typed representations to the system clipboard.

Each payload is copied into managed storage kept alive until SDL replaces or clears the clipboard.

### set_clipboard_text

Copies UTF-8 `text` to the system clipboard.

### set_hint

Sets an SDL3 configuration hint (call before `init()` for driver/startup hints).

### set_primary_selection_text

Sets UTF-8 `text` in the X11/Wayland primary selection.

### show_cursor

Shows the OS mouse cursor.

### show_open_file_dialog

Opens a native OS "Open File" dialog asynchronously.

`callback` is invoked when the user confirms or cancels with `(selected_paths, filter_index)`.
An empty `selected_paths` array indicates cancellation or error.

### show_open_folder_dialog

Opens a native OS "Select Folder" dialog asynchronously.

`callback` is invoked with `(selected_paths, filter_index)`.

### show_save_file_dialog

Opens a native OS "Save File" dialog asynchronously.

`callback` is invoked with `(selected_paths, filter_index)`.

### show_simple_message_box

Displays a simple native modal message box with `MESSAGEBOX_*` flags.

### wait_event

Blocks until the next event is available, returning `null` on error.

### wait_event_into

Zero-copy blocking event wait that writes directly into `out`.

### wait_event_timeout

Blocks up to `timeout_ms` milliseconds for the next event, returning `null` on timeout or error.

### wait_event_timeout_into

Zero-copy timed event wait that writes directly into `out`.

### warp_mouse_in_window

Warps the mouse cursor to `(x, y)` in logical coordinates within `window` (or the focused window if `null`).

## Classes for 'main'

```js
// Audio device hotplug/format change event (`SDL_AudioDeviceEvent`).
+ struct AudioDeviceEvent {
    + recording: bool
    + timestamp: u64
    + type: u32
    + which: u32
}
```

### AudioDeviceEvent

Audio device hotplug/format change event (`SDL_AudioDeviceEvent`).

```js
// Audio stream format specification (`SDL_AudioSpec`).
+ struct AudioSpec {
    + channels: i32
    + format: u32
    + freq: i32

    // Constructs an `AudioSpec` using a typed `AudioFormat`.
    + static fn create(format: AudioFormat, channels: i32, freq: i32) AudioSpec
}
```

### AudioSpec

Audio stream format specification (`SDL_AudioSpec`).

#### create

Constructs an `AudioSpec` using a typed `AudioFormat`.

```js
// An SDL3 audio stream bound to an audio playback or recording device (`SDL_AudioStream`).
+ class AudioStream {
    // Discards all currently queued audio data from the stream.
    + fn clear() bool
    // Destroys the audio stream and closes its associated audio device. Safe to call multiple times.
    + fn destroy() void
    // Marks the end of an input burst so SDL3 flushes any buffered resampler samples.
    + fn flush() bool
    // Returns the current stream gain multiplier, or `-1.0` on error.
    + fn gain() f32
    // Reads converted/recorded PCM bytes directly into caller-provided `out` without allocating.
    + fn get_data_into(out: local mut &[u8]) i32
    // Returns `true` if this stream has not been destroyed.
    + get is_valid: bool
    // Opens an audio stream bound to `device_id` (`AUDIO_DEVICE_DEFAULT_PLAYBACK`, `AUDIO_DEVICE_DEFAULT_RECORDING`, or a specific SDL3 audio device ID).
    + static fn open(device_id: u32, spec: AudioSpec) AudioStream !SdlError
    // Opens an audio stream on the system's default playback device using `spec`.
    + static fn open_default_playback(spec: AudioSpec) AudioStream !SdlError
    // Opens an audio stream on the system's default recording (microphone) device using `spec`.
    + static fn open_default_recording(spec: AudioSpec) AudioStream !SdlError
    // Pauses audio playback/recording on the bound device.
    + fn pause() bool
    // Queues raw PCM bytes into the stream for playback.
    + fn put_data(data: local &[u8]) bool
    // Returns the number of bytes currently queued in the stream, or `-1` on error.
    + fn queued_bytes() i32
    // Returns the raw `SDL_AudioStream*` pointer for FFI interoperability, or `null` if destroyed.
    + fn raw_handle() ?ptr
    // Starts or resumes audio playback/recording on the bound device.
    + fn resume() bool
    // Sets the stream output volume multiplier (`0.0` = silence, `1.0` = unity gain).
    + fn set_gain(gain: f32) bool
}
```

### AudioStream

An SDL3 audio stream bound to an audio playback or recording device (`SDL_AudioStream`).

Requires `INIT_AUDIO` to be initialized. Newly opened device streams start paused; call `resume()`
to start playback or recording, and call `destroy()` when done.

#### clear

Discards all currently queued audio data from the stream.

#### destroy

Destroys the audio stream and closes its associated audio device. Safe to call multiple times.

#### flush

Marks the end of an input burst so SDL3 flushes any buffered resampler samples.

#### gain

Returns the current stream gain multiplier, or `-1.0` on error.

#### get_data_into

Reads converted/recorded PCM bytes directly into caller-provided `out` without allocating.

Returns the number of bytes written (`>= 0`), or `-1` on error.

#### is_valid

Returns `true` if this stream has not been destroyed.

#### open

Opens an audio stream bound to `device_id` (`AUDIO_DEVICE_DEFAULT_PLAYBACK`,
`AUDIO_DEVICE_DEFAULT_RECORDING`, or a specific SDL3 audio device ID).

#### open_default_playback

Opens an audio stream on the system's default playback device using `spec`.

#### open_default_recording

Opens an audio stream on the system's default recording (microphone) device using `spec`.

#### pause

Pauses audio playback/recording on the bound device.

#### put_data

Queues raw PCM bytes into the stream for playback.

Returns `true` immediately for empty slices and rejects slices exceeding `i32` length bounds.

#### queued_bytes

Returns the number of bytes currently queued in the stream, or `-1` on error.

#### raw_handle

Returns the raw `SDL_AudioStream*` pointer for FFI interoperability, or `null` if destroyed.

#### resume

Starts or resumes audio playback/recording on the bound device.

#### set_gain

Sets the stream output volume multiplier (`0.0` = silence, `1.0` = unity gain).

```js
// A single MIME-typed clipboard representation passed to `set_clipboard_data()`.
+ struct ClipboardData {
    + data: &[u8]
    + mime_type: String
}
```

### ClipboardData

A single MIME-typed clipboard representation passed to `set_clipboard_data()`.

```js
// 8-bit-per-channel RGBA color (`SDL_Color`).
+ struct Color {
    + a: u8
    + b: u8
    + g: u8
    + r: u8

    // Constructs an opaque `Color` (`a = 255`).
    + static fn rgb(r: u8, g: u8, b: u8) Color
    // Constructs a `Color` with explicit alpha.
    + static fn rgba(r: u8, g: u8, b: u8, a: u8) Color
    // Converts this 8-bit color to a normalized floating-point `FColor` in `[0.0, 1.0]`.
    + fn to_fcolor() FColor
}
```

### Color

8-bit-per-channel RGBA color (`SDL_Color`).

#### rgb

Constructs an opaque `Color` (`a = 255`).

#### rgba

Constructs a `Color` with explicit alpha.

#### to_fcolor

Converts this 8-bit color to a normalized floating-point `FColor` in `[0.0, 1.0]`.

```js
// An SDL3 system cursor. Call `destroy()` when done.
+ class Cursor {
    // Activates this cursor as the current OS mouse cursor.
    + fn apply() bool
    // Destroys the cursor. Safe to call multiple times.
    + fn destroy() void
    // Returns `true` if this cursor has not been destroyed.
    + get is_valid: bool
    // Returns the raw `SDL_Cursor*` pointer for FFI interoperability, or `null` if destroyed.
    + fn raw_handle() ?ptr
    // Creates one of the standard OS system cursors.
    + static fn system(kind: SystemCursor) Cursor !SdlError
}
```

### Cursor

An SDL3 system cursor. Call `destroy()` when done.

#### apply

Activates this cursor as the current OS mouse cursor.

#### destroy

Destroys the cursor. Safe to call multiple times.

#### is_valid

Returns `true` if this cursor has not been destroyed.

#### raw_handle

Returns the raw `SDL_Cursor*` pointer for FFI interoperability, or `null` if destroyed.

#### system

Creates one of the standard OS system cursors.

```js
// Extension filter for native file dialogs (e.g. `DialogFileFilter{ name: "Images", pattern: "png;jpg" }`).
+ struct DialogFileFilter {
    + name: String
    + pattern: String
}
```

### DialogFileFilter

Extension filter for native file dialogs (e.g. `DialogFileFilter{ name: "Images", pattern: "png;jpg" }`).

```js
// Display state change event (`SDL_DisplayEvent`).
+ struct DisplayEvent {
    + data1: i32
    + data2: i32
    + display_id: u32
    + timestamp: u64
    + type: u32
}
```

### DisplayEvent

Display state change event (`SDL_DisplayEvent`).

```js
// Display mode description returned by `get_desktop_display_mode()` (`SDL_DisplayMode`).
+ struct DisplayMode {
    + display_id: u32
    + format: u32
    + h: i32
    + pixel_density: f32
    + refresh_rate: f32
    + refresh_rate_denominator: i32
    + refresh_rate_numerator: i32
    + w: i32
}
```

### DisplayMode

Display mode description returned by `get_desktop_display_mode()` (`SDL_DisplayMode`).

```js
// Drag-and-drop event (`SDL_DropEvent`).
+ struct DropEvent {
    + timestamp: u64
    + type: u32
    + window_id: u32
    + x: f32
    + y: f32

    // Copies the dropped file path or text payload into a managed Valk `String`.
    + get data: String
    // Copies the drop source identifier into a managed Valk `String`.
    + get source: String
}
```

### DropEvent

Drag-and-drop event (`SDL_DropEvent`).

Note: The underlying SDL3 `source` and `data` pointers are only valid until the next event pump;
read `.source` and `.data` immediately while handling the event.

#### data

Copies the dropped file path or text payload into a managed Valk `String`.

#### source

Copies the drop source identifier into a managed Valk `String`.

```js
// 128-byte, 8-byte-aligned event union buffer matching `SDL_Event`.
+ struct Event {
    // Returns the `AudioDeviceEvent` payload if this is an audio device event, else `null`.
    + fn as_audio_device() ?AudioDeviceEvent
    // Returns the `MouseButtonEvent` payload if this is a mouse button event, else `null`.
    + fn as_button() ?MouseButtonEvent
    // Returns the `DisplayEvent` payload if this is a display event, else `null`.
    + fn as_display() ?DisplayEvent
    // Returns the `DropEvent` payload if this is a drag-and-drop event, else `null`.
    + fn as_drop() ?DropEvent
    // Returns the `GamepadAxisEvent` payload if this is `EVENT_GAMEPAD_AXIS_MOTION`, else `null`.
    + fn as_gamepad_axis() ?GamepadAxisEvent
    // Returns the `GamepadButtonEvent` payload if this is a gamepad button event, else `null`.
    + fn as_gamepad_button() ?GamepadButtonEvent
    // Returns the `GamepadDeviceEvent` payload if this is a gamepad device event, else `null`.
    + fn as_gamepad_device() ?GamepadDeviceEvent
    // Returns the `KeyboardEvent` payload if this is `EVENT_KEY_DOWN` or `EVENT_KEY_UP`, else `null`.
    + fn as_key() ?KeyboardEvent
    // Returns the `MouseMotionEvent` payload if this is `EVENT_MOUSE_MOTION`, else `null`.
    + fn as_motion() ?MouseMotionEvent
    // Returns the `TextInputEvent` payload if this is `EVENT_TEXT_INPUT`, else `null`.
    + fn as_text() ?TextInputEvent
    // Returns the `TextEditingEvent` payload if this is `EVENT_TEXT_EDITING`, else `null`.
    + fn as_text_editing() ?TextEditingEvent
    // Returns the `UserEvent` payload if `this.type` is in `[EVENT_USER, EVENT_LAST)`, else `null`.
    + fn as_user() ?UserEvent
    // Returns the `MouseWheelEvent` payload if this is `EVENT_MOUSE_WHEEL`, else `null`.
    + fn as_wheel() ?MouseWheelEvent
    // Returns the `WindowEvent` payload if this is a window event, else `null`.
    + fn as_window() ?WindowEvent
    // Interprets this event as an `AudioDeviceEvent`. Returns an empty event on type mismatch.
    + fn audio_device() AudioDeviceEvent
    // Interprets this event as a `MouseButtonEvent`.
    + fn button() MouseButtonEvent
    // Interprets this event as a `DisplayEvent`.
    + fn display() DisplayEvent
    // Interprets this event as a `DropEvent`. Returns an empty event if `this.type` is not a drop event.
    + fn drop() DropEvent
    // Interprets this event as a `GamepadAxisEvent`. Returns an empty event on type mismatch.
    + fn gamepad_axis() GamepadAxisEvent
    // Interprets this event as a `GamepadButtonEvent`. Returns an empty event on type mismatch.
    + fn gamepad_button() GamepadButtonEvent
    // Interprets this event as a `GamepadDeviceEvent`. Returns an empty event on type mismatch.
    + fn gamepad_device() GamepadDeviceEvent
    // Interprets this event as a `KeyboardEvent`.
    + fn key() KeyboardEvent
    // Interprets this event as a `MouseMotionEvent`.
    + fn motion() MouseMotionEvent
    // Creates an `EVENT_QUIT` event suitable for `push_event()`.
    + static fn quit() Event
    // Interprets this event as a `TextInputEvent`. Returns an empty event if `this.type != EVENT_TEXT_INPUT`.
    + fn text() TextInputEvent
    // Interprets this event as a `TextEditingEvent`. Returns an empty event if `this.type != EVENT_TEXT_EDITING`.
    + fn text_editing() TextEditingEvent
    // Returns the `SDL_EventType` discriminant of this event.
    + get type: u32
    // Creates a user-defined event suitable for `push_event()`.
    + static fn user(event_type: u32, code: i32 (0), data1: uint (0), data2: uint (0), window_id: u32 (0)) Event
    // Interprets this event as a `UserEvent`. Returns an empty event if `this.type` is not a user event.
    + fn user_event() UserEvent
    // Interprets this event as a `MouseWheelEvent`.
    + fn wheel() MouseWheelEvent
    // Interprets this event as a `WindowEvent`.
    + fn window() WindowEvent
}
```

### Event

128-byte, 8-byte-aligned event union buffer matching `SDL_Event`.

Prefer the type-checked `as_*()` optional extractors (e.g. `ev.as_key()`, `ev.as_text()`).
Pointer-bearing accessors (`text()`, `text_editing()`, `drop()`) also validate `this.type`
and return an empty struct on type mismatch rather than dereferencing invalid pointers.
String pointers inside SDL3 events are only valid until the next `poll_event` / `pump_events`.

#### as_audio_device

Returns the `AudioDeviceEvent` payload if this is an audio device event, else `null`.

#### as_button

Returns the `MouseButtonEvent` payload if this is a mouse button event, else `null`.

#### as_display

Returns the `DisplayEvent` payload if this is a display event, else `null`.

#### as_drop

Returns the `DropEvent` payload if this is a drag-and-drop event, else `null`.

#### as_gamepad_axis

Returns the `GamepadAxisEvent` payload if this is `EVENT_GAMEPAD_AXIS_MOTION`, else `null`.

#### as_gamepad_button

Returns the `GamepadButtonEvent` payload if this is a gamepad button event, else `null`.

#### as_gamepad_device

Returns the `GamepadDeviceEvent` payload if this is a gamepad device event, else `null`.

#### as_key

Returns the `KeyboardEvent` payload if this is `EVENT_KEY_DOWN` or `EVENT_KEY_UP`, else `null`.

#### as_motion

Returns the `MouseMotionEvent` payload if this is `EVENT_MOUSE_MOTION`, else `null`.

#### as_text

Returns the `TextInputEvent` payload if this is `EVENT_TEXT_INPUT`, else `null`.

#### as_text_editing

Returns the `TextEditingEvent` payload if this is `EVENT_TEXT_EDITING`, else `null`.

#### as_user

Returns the `UserEvent` payload if `this.type` is in `[EVENT_USER, EVENT_LAST)`, else `null`.

#### as_wheel

Returns the `MouseWheelEvent` payload if this is `EVENT_MOUSE_WHEEL`, else `null`.

#### as_window

Returns the `WindowEvent` payload if this is a window event, else `null`.

#### audio_device

Interprets this event as an `AudioDeviceEvent`. Returns an empty event on type mismatch.

#### button

Interprets this event as a `MouseButtonEvent`.

#### display

Interprets this event as a `DisplayEvent`.

#### drop

Interprets this event as a `DropEvent`. Returns an empty event if `this.type` is not a drop event.

#### gamepad_axis

Interprets this event as a `GamepadAxisEvent`. Returns an empty event on type mismatch.

#### gamepad_button

Interprets this event as a `GamepadButtonEvent`. Returns an empty event on type mismatch.

#### gamepad_device

Interprets this event as a `GamepadDeviceEvent`. Returns an empty event on type mismatch.

#### key

Interprets this event as a `KeyboardEvent`.

#### motion

Interprets this event as a `MouseMotionEvent`.

#### quit

Creates an `EVENT_QUIT` event suitable for `push_event()`.

#### text

Interprets this event as a `TextInputEvent`. Returns an empty event if `this.type != EVENT_TEXT_INPUT`.

#### text_editing

Interprets this event as a `TextEditingEvent`. Returns an empty event if `this.type != EVENT_TEXT_EDITING`.

#### type

Returns the `SDL_EventType` discriminant of this event.

#### user

Creates a user-defined event suitable for `push_event()`.

`event_type` should normally be a value returned by `register_events()` (in `[EVENT_USER, EVENT_LAST)`).

#### user_event

Interprets this event as a `UserEvent`. Returns an empty event if `this.type` is not a user event.

#### wheel

Interprets this event as a `MouseWheelEvent`.

#### window

Interprets this event as a `WindowEvent`.

```js
// Floating-point RGBA color (`SDL_FColor`), with components typically in `[0.0, 1.0]`.
+ struct FColor {
    + a: f32
    + b: f32
    + g: f32
    + r: f32

    // Constructs an opaque `FColor` (`a = 1.0`).
    + static fn rgb(r: f32, g: f32, b: f32) FColor
    // Constructs an `FColor` with explicit alpha.
    + static fn rgba(r: f32, g: f32, b: f32, a: f32) FColor
}
```

### FColor

Floating-point RGBA color (`SDL_FColor`), with components typically in `[0.0, 1.0]`.

#### rgb

Constructs an opaque `FColor` (`a = 1.0`).

#### rgba

Constructs an `FColor` with explicit alpha.

```js
// Floating-point 2D point (`SDL_FPoint`).
+ struct FPoint {
    + x: f32
    + y: f32
}
```

### FPoint

Floating-point 2D point (`SDL_FPoint`).

```js
// Floating-point rectangle (`SDL_FRect`).
+ struct FRect {
    + h: f32
    + w: f32
    + x: f32
    + y: f32

    // Converts this floating-point rectangle to an integer `Rect` by truncating components.
    + fn to_rect() Rect
}
```

### FRect

Floating-point rectangle (`SDL_FRect`).

#### to_rect

Converts this floating-point rectangle to an integer `Rect` by truncating components.

```js
// An opened SDL3 game controller (`SDL_Gamepad`). Call `close()` or `destroy()` when done.
+ class Gamepad {
    // Closes the gamepad handle. Safe to call multiple times.
    + fn close() void
    // Returns `true` if the physical gamepad is still connected.
    + fn connected() bool
    // Alias for `close()` for consistency with other `valk-sdl` resource handles.
    + fn destroy() void
    // Returns the current value of analog `axis` (`-32768..32767` for sticks, `0..32767` for triggers).
    + fn get_axis(axis: GamepadAxis) i16
    // Returns `true` if `button` is currently pressed.
    + fn get_button(button: GamepadButton) bool
    // Returns the joystick instance ID of this gamepad, or `0` if closed.
    + fn id() u32
    // Returns `true` if this gamepad handle is still open.
    + get is_valid: bool
    // Returns the human-readable controller name, or `""` if unknown or closed.
    + fn name() String
    // Opens the gamepad identified by `instance_id` (from `get_gamepads()` or `EVENT_GAMEPAD_ADDED`).
    + static fn open(instance_id: u32) Gamepad !SdlError
    // Returns the raw `SDL_Gamepad*` pointer for FFI interoperability, or `null` if closed.
    + fn raw_handle() ?ptr
    // Starts a rumble (vibration) effect on the gamepad's low/high frequency motors for `duration_ms` ms.
    + fn rumble(low_frequency: u16, high_frequency: u16, duration_ms: u32) bool
}
```

### Gamepad

An opened SDL3 game controller (`SDL_Gamepad`). Call `close()` or `destroy()` when done.

#### close

Closes the gamepad handle. Safe to call multiple times.

#### connected

Returns `true` if the physical gamepad is still connected.

#### destroy

Alias for `close()` for consistency with other `valk-sdl` resource handles.

#### get_axis

Returns the current value of analog `axis` (`-32768..32767` for sticks, `0..32767` for triggers).

#### get_button

Returns `true` if `button` is currently pressed.

#### id

Returns the joystick instance ID of this gamepad, or `0` if closed.

#### is_valid

Returns `true` if this gamepad handle is still open.

#### name

Returns the human-readable controller name, or `""` if unknown or closed.

#### open

Opens the gamepad identified by `instance_id` (from `get_gamepads()` or `EVENT_GAMEPAD_ADDED`).

#### raw_handle

Returns the raw `SDL_Gamepad*` pointer for FFI interoperability, or `null` if closed.

#### rumble

Starts a rumble (vibration) effect on the gamepad's low/high frequency motors for `duration_ms` ms.

```js
// Gamepad analog axis motion event (`SDL_GamepadAxisEvent`).
+ struct GamepadAxisEvent {
    + axis: u8
    + timestamp: u64
    + type: u32
    + value: i16
    + which: u32
}
```

### GamepadAxisEvent

Gamepad analog axis motion event (`SDL_GamepadAxisEvent`).

```js
// Gamepad button press/release event (`SDL_GamepadButtonEvent`).
+ struct GamepadButtonEvent {
    + button: u8
    + down: bool
    + timestamp: u64
    + type: u32
    + which: u32
}
```

### GamepadButtonEvent

Gamepad button press/release event (`SDL_GamepadButtonEvent`).

```js
// Gamepad hotplug/mapping event (`SDL_GamepadDeviceEvent`).
+ struct GamepadDeviceEvent {
    + timestamp: u64
    + type: u32
    + which: u32
}
```

### GamepadDeviceEvent

Gamepad hotplug/mapping event (`SDL_GamepadDeviceEvent`).

```js
// Keyboard press/release event (`SDL_KeyboardEvent`).
+ struct KeyboardEvent {
    + down: bool
    + key: u32
    + mod: u16
    + raw: u16
    + repeat: bool
    + scancode: u32
    + timestamp: u64
    + type: u32
    + which: u32
    + window_id: u32
}
```

### KeyboardEvent

Keyboard press/release event (`SDL_KeyboardEvent`).

```js
// Mouse button press/release event (`SDL_MouseButtonEvent`). Coordinates are in logical window coordinates.
+ struct MouseButtonEvent {
    + button: u8
    + clicks: u8
    + down: bool
    + timestamp: u64
    + type: u32
    + which: u32
    + window_id: u32
    + x: f32
    + y: f32
}
```

### MouseButtonEvent

Mouse button press/release event (`SDL_MouseButtonEvent`). Coordinates are in logical window coordinates.

```js
// Mouse pointer motion event (`SDL_MouseMotionEvent`). Coordinates are in logical window coordinates.
+ struct MouseMotionEvent {
    + state: u32
    + timestamp: u64
    + type: u32
    + which: u32
    + window_id: u32
    + x: f32
    + xrel: f32
    + y: f32
    + yrel: f32
}
```

### MouseMotionEvent

Mouse pointer motion event (`SDL_MouseMotionEvent`). Coordinates are in logical window coordinates.

```js
// Mouse wheel scroll event (`SDL_MouseWheelEvent`).
+ struct MouseWheelEvent {
    + direction: u32
    + integer_x: i32
    + integer_y: i32
    + mouse_x: f32
    + mouse_y: f32
    + timestamp: u64
    + type: u32
    + which: u32
    + window_id: u32
    + x: f32
    + y: f32
}
```

### MouseWheelEvent

Mouse wheel scroll event (`SDL_MouseWheelEvent`).

```js
// Integer 2D point (`SDL_Point`).
+ struct Point {
    + x: i32
    + y: i32
}
```

### Point

Integer 2D point (`SDL_Point`).

```js
// Integer rectangle in screen or pixel coordinates (`SDL_Rect`).
+ struct Rect {
    + h: i32
    + w: i32
    + x: i32
    + y: i32

    // Converts this integer rectangle to a floating-point `FRect`.
    + fn to_frect() FRect
}
```

### Rect

Integer rectangle in screen or pixel coordinates (`SDL_Rect`).

#### to_frect

Converts this integer rectangle to a floating-point `FRect`.

```js
// An SDL3 2D renderer (D3D11/12 on Windows, Metal on macOS, Vulkan/OpenGL/software on Linux). Call `destroy()` when done (before destroying the parent `Window`).
+ class Renderer {
    // Clears the current render target using the active draw color.
    + fn clear() bool
    // Converts window logical coordinates `(window_x, window_y)` into renderer coordinates.
    + fn coordinates_from_window(window_x: f32, window_y: f32) (f32, f32)
    // Creates a 2D renderer for `window`. Pass `driver` (e.g. `"software"`, `"vulkan"`) or `""` for default.
    + static fn create(window: Window, driver: String ("")) Renderer !SdlError
    // Creates a GPU texture with the given pixel format, access mode, and dimensions.
    + fn create_texture(format: u32, access: TextureAccess, w: i32, h: i32) Texture !SdlError
    // Creates a GPU texture initialized from an existing CPU `Surface`.
    + fn create_texture_from_surface(surface: Surface) Texture !SdlError
    // Destroys the renderer and frees its GPU resources. Safe to call multiple times.
    + fn destroy() void
    // Draws a line segment between `(x1, y1)` and `(x2, y2)`.
    + fn draw_line(x1: f32, y1: f32, x2: f32, y2: f32) bool
    // Draws a connected polyline through `points` in a single SDL3 call.
    + fn draw_lines(points: local &[FPoint]) bool
    // Draws a single point at `(x, y)`.
    + fn draw_point(x: f32, y: f32) bool
    // Draws a batch of points in a single SDL3 call.
    + fn draw_points(points: local &[FPoint]) bool
    // Draws the outline of a single rectangle with the current draw color.
    + fn draw_rect(rect: FRect) bool
    // Draws the outlines of a batch of rectangles in a single SDL3 call.
    + fn draw_rects(rects: local &[FRect]) bool
    // Fills a single rectangle with the current draw color.
    + fn fill_rect(rect: FRect) bool
    // Fills a batch of rectangles in a single SDL3 call (zero extra allocations).
    + fn fill_rects(rects: local &[FRect]) bool
    // Flushes any batched rendering commands to the underlying graphics API without presenting.
    + fn flush() bool
    // Renders indexed or non-indexed triangle geometry with optional texture mapping.
    + fn geometry(vertices: local &[Vertex], indices: local &[i32] ([i32]{}), texture: ?Texture (null)) bool
    // Returns the active clipping rectangle, or `null` if clipping is disabled.
    + fn get_clip_rect() ?Rect
    // Returns `(width, height)` of the current rendering output in pixels.
    + fn get_output_size() (i32, i32)
    // Returns the currently bound target `Texture`, or `null` when rendering to the default window target.
    + fn get_target() ?Texture
    // Returns the current rendering viewport rectangle.
    + fn get_viewport() Rect
    // Returns `true` if this renderer has not been destroyed.
    + get is_valid: bool
    // Returns the active renderer backend name (e.g. `"opengl"`, `"vulkan"`, `"metal"`, `"software"`).
    + fn name() String
    // Presents the backbuffer to the window.
    + fn present() bool
    // Returns the raw `SDL_Renderer*` pointer for FFI interoperability, or `null` if destroyed.
    + fn raw_handle() ?ptr
    // Reads pixels from the current render target into a newly allocated `Surface`.
    + fn read_pixels(rect: ?Rect (null)) Surface !SdlError
    // Reads pixels from the current render target as tightly packed `PIXELFORMAT_RGBA32` bytes into caller-provided `out` without retaining temporary surfaces.
    + fn read_pixels_rgba_into(out: local mut &[u8], rect: ?Rect (null)) (i32, i32) !SdlError
    // Copies a portion (or all) of `texture` to the current render target.
    + fn render_texture(texture: Texture, src: ?FRect (null), dst: ?FRect (null)) bool
    // Renders `texture` using 9-slice scaling (preserving corner sizes while stretching edges and center).
    + fn render_texture_9grid(texture: Texture, src: ?FRect (null), left_width: f32 (0), right_width: f32 (0), top_height: f32 (0), bottom_height: f32 (0), scale: f32 (1.0), dst: ?FRect (null)) bool
    // Copies `texture` with clockwise rotation (`angle` in degrees), optional pivot `center`, and `flip`.
    + fn render_texture_rotated(texture: Texture, src: ?FRect (null), dst: ?FRect (null), angle: f64 (0.0), center: ?FPoint (null), flip: FlipMode (.none)) bool
    // Tiles a portion of `texture` across `dst` scaled by `scale`.
    + fn render_texture_tiled(texture: Texture, src: ?FRect (null), scale: f32 (1.0), dst: ?FRect (null)) bool
    // Sets or clears (`null`) the clipping rectangle for subsequent draw calls.
    + fn set_clip_rect(rect: ?Rect) bool
    // Sets the blend mode (`BLENDMODE_*`) for primitive drawing operations.
    + fn set_draw_blend_mode(mode: u32) bool
    // Sets the 8-bit RGBA drawing color for `clear()`, `fill_rect()`, `draw_line()`, etc.
    + fn set_draw_color(r: u8, g: u8, b: u8, a: u8 (255)) bool
    // Sets the floating-point RGBA drawing color (components typically in `[0.0, 1.0]`).
    + fn set_draw_color_float(r: f32, g: f32, b: f32, a: f32 (1.0)) bool
    // Configures resolution-independent logical presentation `(w, h)` using `mode`.
    + fn set_logical_presentation(w: i32, h: i32, mode: LogicalPresentation) bool
    // Sets the horizontal and vertical drawing scale factors.
    + fn set_scale(sx: f32, sy: f32) bool
    // Sets the active render target to a `TextureAccess.target` texture, or `null` for the default window target.
    + fn set_target(texture: ?Texture) bool
    // Sets or resets (`null`) the rendering viewport rectangle.
    + fn set_viewport(rect: ?Rect) bool
    // Configures vertical sync (`1` for every vblank, `RENDERER_VSYNC_DISABLED`, or `RENDERER_VSYNC_ADAPTIVE`).
    + fn set_vsync(vsync: i32) bool
}
```

### Renderer

An SDL3 2D renderer (D3D11/12 on Windows, Metal on macOS, Vulkan/OpenGL/software on Linux).
Call `destroy()` when done (before destroying the parent `Window`).

#### clear

Clears the current render target using the active draw color.

#### coordinates_from_window

Converts window logical coordinates `(window_x, window_y)` into renderer coordinates.

#### create

Creates a 2D renderer for `window`. Pass `driver` (e.g. `"software"`, `"vulkan"`) or `""` for default.

#### create_texture

Creates a GPU texture with the given pixel format, access mode, and dimensions.

#### create_texture_from_surface

Creates a GPU texture initialized from an existing CPU `Surface`.

#### destroy

Destroys the renderer and frees its GPU resources. Safe to call multiple times.

#### draw_line

Draws a line segment between `(x1, y1)` and `(x2, y2)`.

#### draw_lines

Draws a connected polyline through `points` in a single SDL3 call.

#### draw_point

Draws a single point at `(x, y)`.

#### draw_points

Draws a batch of points in a single SDL3 call.

#### draw_rect

Draws the outline of a single rectangle with the current draw color.

#### draw_rects

Draws the outlines of a batch of rectangles in a single SDL3 call.

#### fill_rect

Fills a single rectangle with the current draw color.

#### fill_rects

Fills a batch of rectangles in a single SDL3 call (zero extra allocations).

#### flush

Flushes any batched rendering commands to the underlying graphics API without presenting.

#### geometry

Renders indexed or non-indexed triangle geometry with optional texture mapping.

Validates handle validity, slice lengths against `i32` bounds, and every index against
`[0, vertices.length)` before calling into SDL3.

#### get_clip_rect

Returns the active clipping rectangle, or `null` if clipping is disabled.

#### get_output_size

Returns `(width, height)` of the current rendering output in pixels.

#### get_target

Returns the currently bound target `Texture`, or `null` when rendering to the default window target.

#### get_viewport

Returns the current rendering viewport rectangle.

#### is_valid

Returns `true` if this renderer has not been destroyed.

#### name

Returns the active renderer backend name (e.g. `"opengl"`, `"vulkan"`, `"metal"`, `"software"`).

#### present

Presents the backbuffer to the window.

#### raw_handle

Returns the raw `SDL_Renderer*` pointer for FFI interoperability, or `null` if destroyed.

#### read_pixels

Reads pixels from the current render target into a newly allocated `Surface`.

Caller must call `destroy()` on the returned `Surface`.

#### read_pixels_rgba_into

Reads pixels from the current render target as tightly packed `PIXELFORMAT_RGBA32` bytes
into caller-provided `out` without retaining temporary surfaces.

Returns `(width, height)` of the captured region. Throws `SdlError` if readback fails or
`out.length < width * height * 4`.

#### render_texture

Copies a portion (or all) of `texture` to the current render target.

#### render_texture_9grid

Renders `texture` using 9-slice scaling (preserving corner sizes while stretching edges and center).

#### render_texture_rotated

Copies `texture` with clockwise rotation (`angle` in degrees), optional pivot `center`, and `flip`.

#### render_texture_tiled

Tiles a portion of `texture` across `dst` scaled by `scale`.

#### set_clip_rect

Sets or clears (`null`) the clipping rectangle for subsequent draw calls.

#### set_draw_blend_mode

Sets the blend mode (`BLENDMODE_*`) for primitive drawing operations.

#### set_draw_color

Sets the 8-bit RGBA drawing color for `clear()`, `fill_rect()`, `draw_line()`, etc.

#### set_draw_color_float

Sets the floating-point RGBA drawing color (components typically in `[0.0, 1.0]`).

#### set_logical_presentation

Configures resolution-independent logical presentation `(w, h)` using `mode`.

#### set_scale

Sets the horizontal and vertical drawing scale factors.

#### set_target

Sets the active render target to a `TextureAccess.target` texture, or `null` for the default window target.

#### set_viewport

Sets or resets (`null`) the rendering viewport rectangle.

#### set_vsync

Configures vertical sync (`1` for every vblank, `RENDERER_VSYNC_DISABLED`, or `RENDERER_VSYNC_ADAPTIVE`).

```js
// Error returned when an SDL3 call fails.
+ union SdlError {
    failed(String)

    // Returns the underlying SDL3 error message.
    + get message: String
    // Formats the error as a string.
    + fn to_string() String
}
```

### SdlError

Error returned when an SDL3 call fails.

#### message

Returns the underlying SDL3 error message.

#### to_string

Formats the error as a string.

```js
// A CPU-memory pixel buffer (`SDL_Surface`). Call `destroy()` when done.
+ class Surface {
    // Returns a new `Surface` converted to `format`. Caller must `destroy()` the returned surface.
    + fn convert(format: u32) Surface !SdlError
    // Copies the surface's pixel rows tightly into caller-provided `out` without allocating.
    + fn copy_pixels_into(out: local mut &[u8]) uint !SdlError
    // Creates a new zero-initialized surface with the given dimensions and pixel format.
    + static fn create(width: i32, height: i32, format: u32 (PIXELFORMAT_RGBA32)) Surface !SdlError
    // Releases the underlying `SDL_Surface`. Safe to call multiple times.
    + fn destroy() void
    // SDL3 pixel format constant, or `0` if destroyed.
    + get format: u32
    // Creates an SDL-owned `PIXELFORMAT_RGBA32` surface initialized by copying `rgba` bytes.
    + static fn from_rgba(width: i32, height: i32, rgba: local &[u8]) Surface !SdlError
    // Surface height in pixels, or `0` if destroyed.
    + get height: i32
    // Returns `true` if this surface has not been destroyed.
    + get is_valid: bool
    // Loads a Windows BMP image from `path` into a new `Surface`.
    + static fn load_bmp(path: String) Surface !SdlError
    // Locks the surface for direct zero-copy CPU pixel access.
    + fn lock() SurfaceLock !SdlError
    // Row stride in bytes, or `0` if destroyed.
    + get pitch: i32
    // Returns the raw `SDL_Surface*` pointer for FFI interoperability, or `null` if destroyed.
    + fn raw_handle() ?ptr
    // Saves this surface to `path` as a BMP image.
    + fn save_bmp(path: String) bool
    // Surface width in pixels, or `0` if destroyed.
    + get width: i32
}
```

### Surface

A CPU-memory pixel buffer (`SDL_Surface`). Call `destroy()` when done.

#### convert

Returns a new `Surface` converted to `format`. Caller must `destroy()` the returned surface.

#### copy_pixels_into

Copies the surface's pixel rows tightly into caller-provided `out` without allocating.

Returns the number of bytes written. Throws `SdlError` if `out` is too small or the surface
is invalid.

#### create

Creates a new zero-initialized surface with the given dimensions and pixel format.

#### destroy

Releases the underlying `SDL_Surface`. Safe to call multiple times.

#### format

SDL3 pixel format constant, or `0` if destroyed.

#### from_rgba

Creates an SDL-owned `PIXELFORMAT_RGBA32` surface initialized by copying `rgba` bytes.

Validates dimensions and buffer length using overflow-safe arithmetic.

#### height

Surface height in pixels, or `0` if destroyed.

#### is_valid

Returns `true` if this surface has not been destroyed.

#### load_bmp

Loads a Windows BMP image from `path` into a new `Surface`.

#### lock

Locks the surface for direct zero-copy CPU pixel access.

#### pitch

Row stride in bytes, or `0` if destroyed.

#### raw_handle

Returns the raw `SDL_Surface*` pointer for FFI interoperability, or `null` if destroyed.

#### save_bmp

Saves this surface to `path` as a BMP image.

#### width

Surface width in pixels, or `0` if destroyed.

```js
// C-ABI prefix of `SDL_Surface`. Prefer using the safe `Surface` class over reading raw pointers.
+ struct SurfaceHeader {
    + flags: u32
    + format: u32
    + h: i32
    + pitch: i32
    + pixels: ?ptr
    + w: i32
}
```

### SurfaceHeader

C-ABI prefix of `SDL_Surface`. Prefer using the safe `Surface` class over reading raw pointers.

```js
// Active pixel lock on a `Surface`, providing zero-copy mutable access to pixel memory.
+ class SurfaceLock {
    // Surface height in pixels.
    + get height: i32
    // Returns `true` while the surface remains locked.
    + get is_locked: bool
    // Row stride in bytes.
    + get pitch: i32
    // Returns a bounds-checked mutable slice over the locked surface pixel buffer.
    + fn pixels() local mut &[u8]
    // Releases the lock on the underlying surface. Safe to call multiple times.
    + fn unlock() void
    // Surface width in pixels.
    + get width: i32
}
```

### SurfaceLock

Active pixel lock on a `Surface`, providing zero-copy mutable access to pixel memory.

Call `unlock()` when finished (e.g. via `defer { lock.unlock() }`). After `unlock()`,
`pixels()` safely returns an empty slice.

#### height

Surface height in pixels.

#### is_locked

Returns `true` while the surface remains locked.

#### pitch

Row stride in bytes.

#### pixels

Returns a bounds-checked mutable slice over the locked surface pixel buffer.

Returns an empty slice after `unlock()`.

#### unlock

Releases the lock on the underlying surface. Safe to call multiple times.

#### width

Surface width in pixels.

```js
// IME text composition event (`SDL_TextEditingEvent`).
+ struct TextEditingEvent {
    + length: i32
    + start: i32
    + timestamp: u64
    + type: u32
    + window_id: u32

    // Copies the UTF-8 composition text into a managed Valk `String`.
    + get text: String
}
```

### TextEditingEvent

IME text composition event (`SDL_TextEditingEvent`).

Note: The underlying SDL3 string pointer is only valid until the next event pump; read `.text`
immediately while handling the event.

#### text

Copies the UTF-8 composition text into a managed Valk `String`.

```js
// UTF-8 text input event (`SDL_TextInputEvent`).
+ struct TextInputEvent {
    + timestamp: u64
    + type: u32
    + window_id: u32

    // Copies the UTF-8 text payload into a managed Valk `String`.
    + get text: String
}
```

### TextInputEvent

UTF-8 text input event (`SDL_TextInputEvent`).

Note: The underlying SDL3 string pointer is only valid until the next event pump; read `.text`
immediately while handling the event.

#### text

Copies the UTF-8 text payload into a managed Valk `String`.

```js
// An SDL3 GPU texture owned by a `Renderer`. Call `destroy()` when done.
+ class Texture {
    // Returns the current alpha modulation value (`0..255`) for this texture.
    + fn alpha_mod() u8
    // Returns the current `(r, g, b)` color modulation values for this texture.
    + fn color_mod() (u8, u8, u8)
    // Destroys the texture and frees its GPU memory. Safe to call multiple times.
    + fn destroy() void
    // Texture pixel format constant (read-only).
    + get format: u32
    // Texture height in pixels (read-only).
    + get height: i32
    // Returns `true` if this texture has not been destroyed.
    + get is_valid: bool
    // Locks a streaming texture (`TextureAccess.streaming`) for zero-copy write access.
    + fn lock(rect: ?Rect (null)) TextureLock !SdlError
    // Returns the raw `SDL_Texture*` pointer for FFI interoperability, or `null` if destroyed.
    + fn raw_handle() ?ptr
    // Sets an additional alpha multiplier (`0..255`) applied when rendering this texture.
    + fn set_alpha_mod(alpha: u8) bool
    // Sets the blend mode (`BLENDMODE_*`) used when rendering this texture.
    + fn set_blend_mode(mode: u32) bool
    // Sets an additional RGB color multiplier (`0..255`) applied when rendering this texture.
    + fn set_color_mod(r: u8, g: u8, b: u8) bool
    // Sets the sampling filter (`ScaleMode.nearest` or `ScaleMode.linear`) for this texture.
    + fn set_scale_mode(mode: ScaleMode) bool
    // Queries the texture's `(width, height)` in floating-point pixels from SDL3.
    + fn size() (f32, f32)
    // Unlocks a previously locked texture. Prefer calling `unlock()` on the `TextureLock` guard.
    + fn unlock() void
    // Uploads CPU pixel data into the texture (or a sub-region specified by `rect`).
    + fn update(pixels: local &[u8], pitch: i32, rect: ?Rect (null)) bool
    // Texture width in pixels (read-only).
    + get width: i32
}
```

### Texture

An SDL3 GPU texture owned by a `Renderer`. Call `destroy()` when done.

#### alpha_mod

Returns the current alpha modulation value (`0..255`) for this texture.

#### color_mod

Returns the current `(r, g, b)` color modulation values for this texture.

#### destroy

Destroys the texture and frees its GPU memory. Safe to call multiple times.

#### format

Texture pixel format constant (read-only).

#### height

Texture height in pixels (read-only).

#### is_valid

Returns `true` if this texture has not been destroyed.

#### lock

Locks a streaming texture (`TextureAccess.streaming`) for zero-copy write access.

Call `lock.unlock()` when finished writing.

#### raw_handle

Returns the raw `SDL_Texture*` pointer for FFI interoperability, or `null` if destroyed.

#### set_alpha_mod

Sets an additional alpha multiplier (`0..255`) applied when rendering this texture.

#### set_blend_mode

Sets the blend mode (`BLENDMODE_*`) used when rendering this texture.

#### set_color_mod

Sets an additional RGB color multiplier (`0..255`) applied when rendering this texture.

#### set_scale_mode

Sets the sampling filter (`ScaleMode.nearest` or `ScaleMode.linear`) for this texture.

#### size

Queries the texture's `(width, height)` in floating-point pixels from SDL3.

#### unlock

Unlocks a previously locked texture. Prefer calling `unlock()` on the `TextureLock` guard.

#### update

Uploads CPU pixel data into the texture (or a sub-region specified by `rect`).

Validates handle validity, positive `pitch`, `rect` bounds within `[0, width] x [0, height]`,
and that `pixels.length` contains enough bytes using overflow-safe arithmetic.

#### width

Texture width in pixels (read-only).

```js
// Active pixel lock on a streaming `Texture`, providing zero-copy write-only access to GPU staging memory.
+ class TextureLock {
    // Locked region height in pixels.
    + get height: i32
    // Returns `true` while the texture remains locked.
    + get is_locked: bool
    // Row stride in bytes for the locked texture region.
    + get pitch: i32
    // Returns a bounds-checked mutable slice over the locked pixel memory (`height * pitch` bytes).
    + fn pixels() local mut &[u8]
    // Unlocks the texture and commits written pixels to the GPU. Safe to call multiple times.
    + fn unlock() void
    // Locked region width in pixels.
    + get width: i32
}
```

### TextureLock

Active pixel lock on a streaming `Texture`, providing zero-copy write-only access to GPU staging memory.

Call `unlock()` when finished writing pixels (e.g. via `defer { lock.unlock() }`). After `unlock()`,
`pixels()` safely returns an empty slice.

#### height

Locked region height in pixels.

#### is_locked

Returns `true` while the texture remains locked.

#### pitch

Row stride in bytes for the locked texture region.

#### pixels

Returns a bounds-checked mutable slice over the locked pixel memory (`height * pitch` bytes).

Returns an empty slice after `unlock()`.

#### unlock

Unlocks the texture and commits written pixels to the GPU. Safe to call multiple times.

#### width

Locked region width in pixels.

```js
// An OS system tray / status bar icon (`SDL_Tray`). Call `destroy()` when done.
+ class Tray {
    // Creates a new system tray icon with an optional `Surface` icon and hover `tooltip`.
    + static fn create(icon: ?Surface (null), tooltip: String ("")) Tray !SdlError
    // Creates the top-level popup menu attached to this tray icon.
    + fn create_menu() TrayMenu !SdlError
    // Destroys the tray icon and releases all registered menu entry callbacks. Safe to call twice.
    + fn destroy() void
    // Returns the existing top-level popup menu attached to this tray icon, or `null` if none.
    + fn get_menu() ?TrayMenu
    // Returns `true` if this tray icon has not been destroyed.
    + get is_valid: bool
    // Returns the raw `SDL_Tray*` pointer for FFI interoperability, or `null` if destroyed.
    + fn raw_handle() ?ptr
    // Updates the tray icon image (pass `null` to clear).
    + fn set_icon(icon: ?Surface) void
    // Updates the hover tooltip text.
    + fn set_tooltip(tooltip: String) void
}
```

### Tray

An OS system tray / status bar icon (`SDL_Tray`). Call `destroy()` when done.

#### create

Creates a new system tray icon with an optional `Surface` icon and hover `tooltip`.

#### create_menu

Creates the top-level popup menu attached to this tray icon.

#### destroy

Destroys the tray icon and releases all registered menu entry callbacks. Safe to call twice.

#### get_menu

Returns the existing top-level popup menu attached to this tray icon, or `null` if none.

#### is_valid

Returns `true` if this tray icon has not been destroyed.

#### raw_handle

Returns the raw `SDL_Tray*` pointer for FFI interoperability, or `null` if destroyed.

#### set_icon

Updates the tray icon image (pass `null` to clear).

#### set_tooltip

Updates the hover tooltip text.

```js
// An individual entry inside a `TrayMenu` (`SDL_TrayEntry`).
+ class TrayEntry {
    // Returns whether a `TRAYENTRY_CHECKBOX` entry is checked.
    + fn checked() bool
    // Creates a submenu attached to a `TRAYENTRY_SUBMENU` entry.
    + fn create_submenu() TrayMenu !SdlError
    // Returns `true` if this entry is enabled.
    + fn enabled() bool
    // Returns the existing submenu attached to this entry, or `null` if none.
    + fn get_submenu() ?TrayMenu
    // Returns `true` if this entry handle is non-null.
    + get is_valid: bool
    // Returns the entry's current text label, or `""` for separators.
    + fn label() String
    // Returns the raw `SDL_TrayEntry*` pointer, or `null` if removed.
    + fn raw_handle() ?ptr
    // Removes this entry from its parent menu and clears its callback.
    + fn remove() void
    // Sets or clears (`null`) the click handler invoked when this entry is activated.
    + fn set_callback(callback: ?fn()()) void
    // Sets the checked state of a `TRAYENTRY_CHECKBOX` entry.
    + fn set_checked(checked: bool) void
    // Enables or disables interaction with this entry.
    + fn set_enabled(enabled: bool) void
    // Updates the entry's displayed text label.
    + fn set_label(label: String) void
}
```

### TrayEntry

An individual entry inside a `TrayMenu` (`SDL_TrayEntry`).

#### checked

Returns whether a `TRAYENTRY_CHECKBOX` entry is checked.

#### create_submenu

Creates a submenu attached to a `TRAYENTRY_SUBMENU` entry.

#### enabled

Returns `true` if this entry is enabled.

#### get_submenu

Returns the existing submenu attached to this entry, or `null` if none.

#### is_valid

Returns `true` if this entry handle is non-null.

#### label

Returns the entry's current text label, or `""` for separators.

#### raw_handle

Returns the raw `SDL_TrayEntry*` pointer, or `null` if removed.

#### remove

Removes this entry from its parent menu and clears its callback.

#### set_callback

Sets or clears (`null`) the click handler invoked when this entry is activated.

#### set_checked

Sets the checked state of a `TRAYENTRY_CHECKBOX` entry.

#### set_enabled

Enables or disables interaction with this entry.

#### set_label

Updates the entry's displayed text label.

```js
// A menu attached to a `Tray` icon or submenu `TrayEntry` (`SDL_TrayMenu`).
+ class TrayMenu {
    // Inserts a menu entry at `pos` (`-1` appends to the end) with `TRAYENTRY_*` flags.
    + fn insert_entry(label: String, flags: u32 (TRAYENTRY_BUTTON), pos: i32 (-1)) TrayEntry !SdlError
    // Inserts a visual separator line at `pos` (`-1` appends to the end).
    + fn insert_separator(pos: i32 (-1)) TrayEntry !SdlError
    // Returns `true` if this menu handle is non-null.
    + get is_valid: bool
    // Returns the raw `SDL_TrayMenu*` pointer, or `null`.
    + fn raw_handle() ?ptr
}
```

### TrayMenu

A menu attached to a `Tray` icon or submenu `TrayEntry` (`SDL_TrayMenu`).

#### insert_entry

Inserts a menu entry at `pos` (`-1` appends to the end) with `TRAYENTRY_*` flags.

#### insert_separator

Inserts a visual separator line at `pos` (`-1` appends to the end).

#### is_valid

Returns `true` if this menu handle is non-null.

#### raw_handle

Returns the raw `SDL_TrayMenu*` pointer, or `null`.

```js
// User-defined application event (`SDL_UserEvent`), pushed via `push_event()`.
+ struct UserEvent {
    + code: i32
    + data1: uint
    + data2: uint
    + timestamp: u64
    + type: u32
    + window_id: u32
}
```

### UserEvent

User-defined application event (`SDL_UserEvent`), pushed via `push_event()`.

```js
// Geometry vertex used by `Renderer.geometry()` (`SDL_Vertex`).
+ struct Vertex {
    + color: FColor
    + position: FPoint
    + tex_coord: FPoint
}
```

### Vertex

Geometry vertex used by `Renderer.geometry()` (`SDL_Vertex`).

```js
// An SDL3 OS window. Call `destroy()` when done.
+ class Window {
    // Creates a new window with the given title, logical size `(width, height)`, and `WINDOW_*` flags.
    + static fn create(title: String, width: i32, height: i32, flags: u64 (0)) Window !SdlError
    // Creates a window and its attached 2D `Renderer` in a single SDL3 call.
    + static fn create_with_renderer(title: String, width: i32, height: i32, flags: u64 (0)) (Window, Renderer) !SdlError
    // Destroys the window if owned and releases any registered hit-test callback. Safe to call twice.
    + fn destroy() void
    // Returns the display ID containing the center of this window.
    + fn display_id() u32
    // Returns the content display scale factor (e.g. `2.0` on a 200% HiDPI display).
    + fn display_scale() f32
    // Returns the window's `WINDOW_*` flags bitmask.
    + fn flags() u64
    // Requests user attention by flashing the window's taskbar/dock icon.
    + fn flash(operation: FlashOperation) bool
    // Looks up an existing window by its numeric `Window.id()`, returning a non-owning handle.
    + static fn from_id(id: u32) ?Window
    // Hides the window.
    + fn hide() bool
    // Returns the numeric SDL3 window ID, or `0` if destroyed.
    + fn id() u32
    // Returns `true` if the window is currently maximized.
    + fn is_maximized() bool
    // Returns `true` if the window is currently minimized.
    + fn is_minimized() bool
    // Returns `true` if this window handle is still valid.
    + get is_valid: bool
    // Maximizes the window.
    + fn maximize() bool
    // Minimizes (iconifies) the window.
    + fn minimize() bool
    // Returns the ratio of physical pixels to logical window units.
    + fn pixel_density() f32
    // Returns `(x, y)` of the window's top-left corner in global desktop coordinates.
    + fn position() (i32, i32)
    // Raises the window above other windows and requests input focus.
    + fn raise() bool
    // Returns the raw `SDL_Window*` pointer for FFI interoperability, or `null` if destroyed.
    + fn raw_handle() ?ptr
    // Returns `true` if relative mouse mode is enabled for this window.
    + fn relative_mouse_mode() bool
    // Restores a minimized or maximized window to its normal size and position.
    + fn restore() bool
    // Sets whether the window stays above normal windows.
    + fn set_always_on_top(on_top: bool) bool
    // Enables or disables OS window decorations (title bar and frame).
    + fn set_bordered(bordered: bool) bool
    // Enters or leaves fullscreen mode.
    + fn set_fullscreen(fullscreen: bool) bool
    // Installs or removes a custom hit-test callback for borderless draggable/resizable windows.
    + fn set_hit_test(callback: ?fn(Point)(HitTestResult)) bool
    // Sets the window icon from an existing `Surface`.
    + fn set_icon(surface: Surface) bool
    // Sets the window icon from tightly packed 32-bit `[R, G, B, A]` pixels.
    + fn set_icon_rgba(width: i32, height: i32, rgba: local &[u8]) bool
    // Grabs or releases exclusive keyboard focus (including system shortcuts where supported).
    + fn set_keyboard_grab(grabbed: bool) bool
    // Sets the maximum client size in logical coordinates.
    + fn set_maximum_size(max_w: i32, max_h: i32) bool
    // Sets the minimum client size in logical coordinates.
    + fn set_minimum_size(min_w: i32, min_h: i32) bool
    // Confines or releases the mouse cursor within this window.
    + fn set_mouse_grab(grabbed: bool) bool
    // Sets window opacity in `[0.0, 1.0]`.
    + fn set_opacity(opacity: f32) bool
    // Sets the window position in global desktop coordinates (or `WINDOWPOS_CENTERED` / `WINDOWPOS_UNDEFINED`).
    + fn set_position(x: i32, y: i32) bool
    // Enables or disables relative mouse mode (cursor hidden, infinite relative motion deltas).
    + fn set_relative_mouse_mode(enabled: bool) bool
    // Enables or disables user resizing of the window.
    + fn set_resizable(resizable: bool) bool
    // Sets the window client size in logical screen coordinates.
    + fn set_size(w: i32, h: i32) bool
    // Sets the logical text input rectangle and caret offset for OS IME candidate popups.
    + fn set_text_input_area(rect: Rect, cursor: i32 (0)) bool
    // Sets the window title bar text.
    + fn set_title(title: String) bool
    // Shows the window.
    + fn show() bool
    // Returns `(width, height)` in logical screen coordinates.
    + fn size() (i32, i32)
    // Returns `(width, height)` of the window's drawable surface in physical pixels.
    + fn size_in_pixels() (i32, i32)
    // Starts accepting UTF-8 text input (`EVENT_TEXT_INPUT` / `EVENT_TEXT_EDITING`) for this window.
    + fn start_text_input() bool
    // Stops accepting UTF-8 text input for this window.
    + fn stop_text_input() bool
    // Blocks until pending window state changes are applied by the windowing system.
    + fn sync() bool
    // Returns the current window title bar text.
    + fn title() String
    // Warps the mouse cursor to `(x, y)` in logical coordinates within this window.
    + fn warp_mouse(x: f32, y: f32) void
}
```

### Window

An SDL3 OS window. Call `destroy()` when done.

Window sizes and positions use logical screen coordinates, while `size_in_pixels()` returns
physical framebuffer pixels (scaled by `pixel_density()` on HiDPI displays). Window operations
must be called from the main thread.

#### create

Creates a new window with the given title, logical size `(width, height)`, and `WINDOW_*` flags.

#### create_with_renderer

Creates a window and its attached 2D `Renderer` in a single SDL3 call.

#### destroy

Destroys the window if owned and releases any registered hit-test callback. Safe to call twice.

#### display_id

Returns the display ID containing the center of this window.

#### display_scale

Returns the content display scale factor (e.g. `2.0` on a 200% HiDPI display).

#### flags

Returns the window's `WINDOW_*` flags bitmask.

#### flash

Requests user attention by flashing the window's taskbar/dock icon.

#### from_id

Looks up an existing window by its numeric `Window.id()`, returning a non-owning handle.

Calling `destroy()` on a window returned by `from_id()` clears the wrapper without destroying
the underlying OS window.

#### hide

Hides the window.

#### id

Returns the numeric SDL3 window ID, or `0` if destroyed.

#### is_maximized

Returns `true` if the window is currently maximized.

#### is_minimized

Returns `true` if the window is currently minimized.

#### is_valid

Returns `true` if this window handle is still valid.

#### maximize

Maximizes the window.

#### minimize

Minimizes (iconifies) the window.

#### pixel_density

Returns the ratio of physical pixels to logical window units.

#### position

Returns `(x, y)` of the window's top-left corner in global desktop coordinates.

#### raise

Raises the window above other windows and requests input focus.

#### raw_handle

Returns the raw `SDL_Window*` pointer for FFI interoperability, or `null` if destroyed.

#### relative_mouse_mode

Returns `true` if relative mouse mode is enabled for this window.

#### restore

Restores a minimized or maximized window to its normal size and position.

#### set_always_on_top

Sets whether the window stays above normal windows.

#### set_bordered

Enables or disables OS window decorations (title bar and frame).

#### set_fullscreen

Enters or leaves fullscreen mode.

#### set_hit_test

Installs or removes a custom hit-test callback for borderless draggable/resizable windows.

Pass `null` to remove the hit-test callback.

#### set_icon

Sets the window icon from an existing `Surface`.

#### set_icon_rgba

Sets the window icon from tightly packed 32-bit `[R, G, B, A]` pixels.

Validates the handle, dimensions, pitch overflow, and byte length before calling SDL3.

#### set_keyboard_grab

Grabs or releases exclusive keyboard focus (including system shortcuts where supported).

#### set_maximum_size

Sets the maximum client size in logical coordinates.

#### set_minimum_size

Sets the minimum client size in logical coordinates.

#### set_mouse_grab

Confines or releases the mouse cursor within this window.

#### set_opacity

Sets window opacity in `[0.0, 1.0]`.

#### set_position

Sets the window position in global desktop coordinates (or `WINDOWPOS_CENTERED` / `WINDOWPOS_UNDEFINED`).

#### set_relative_mouse_mode

Enables or disables relative mouse mode (cursor hidden, infinite relative motion deltas).

#### set_resizable

Enables or disables user resizing of the window.

#### set_size

Sets the window client size in logical screen coordinates.

#### set_text_input_area

Sets the logical text input rectangle and caret offset for OS IME candidate popups.

#### set_title

Sets the window title bar text.

#### show

Shows the window.

#### size

Returns `(width, height)` in logical screen coordinates.

#### size_in_pixels

Returns `(width, height)` of the window's drawable surface in physical pixels.

#### start_text_input

Starts accepting UTF-8 text input (`EVENT_TEXT_INPUT` / `EVENT_TEXT_EDITING`) for this window.

#### stop_text_input

Stops accepting UTF-8 text input for this window.

#### sync

Blocks until pending window state changes are applied by the windowing system.

#### title

Returns the current window title bar text.

#### warp_mouse

Warps the mouse cursor to `(x, y)` in logical coordinates within this window.

```js
// Window state change event (`SDL_WindowEvent`).
+ struct WindowEvent {
    + data1: i32
    + data2: i32
    + timestamp: u64
    + type: u32
    + window_id: u32
}
```

### WindowEvent

Window state change event (`SDL_WindowEvent`).
