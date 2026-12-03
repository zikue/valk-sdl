# valk-sdl

[SDL3](https://libsdl.org) bindings for [Valk](https://valk-lang.dev).

Provides safe, idiomatic, high-performance Valk wrappers for SDL3 windows, displays, 2D rendering, GPU textures, CPU surfaces, events, keyboard/mouse/gamepad input, text input, cursors, rich clipboard & primary selection, native file dialogs, system tray icons, message boxes, and audio streams.

See [docs/api.md](docs/api.md) (and [docs/api-full.md](docs/api-full.md)) for the complete API reference.

## Requirements

Valk 0.9.1+. Prebuilt SDL3 3.4.20 libraries are bundled directly in `libs/<target>/`:
- `linux-x64`, `linux-arm64`: static `libSDL3.a` (glibc 2.27+, runtime `dlopen` for X11/Wayland/OpenGL/Vulkan — single self-contained binary).
- `win-x64`: static `SDL3.lib` + Win32 import stubs (single self-contained `.exe`, no `SDL3.dll`).
- `macos-x64`, `macos-arm64`: universal `libSDL3.dylib`.

Install with bundled libraries enabled:

```sh
vman install github.com/0xlorenz/valk-sdl --libs
```

Or add `"libs": true` on the `sdl` entry in your project's `valk.json`. To regenerate the bundled libraries from source, run `./scripts/build-libs.sh`.

## Features

- **Windows & Displays**: `Window.create`, `Window.create_with_renderer`, `Window.from_id`, HiDPI scaling (`display_scale`, `pixel_density`, `size_in_pixels`), borderless custom hit-testing (`set_hit_test`), `set_always_on_top`, `set_bordered`, `flash`, mouse/keyboard grab, relative mouse mode, display enumeration (`get_displays`, `get_desktop_display_mode`), `get_system_theme`, `open_url`.
- **2D Rendering & Surfaces**: `Renderer` with primitives, render targets (`set_target`/`get_target`), rotated/tiled/9-grid texture blitting, viewports, clip rects, logical presentation, indexed triangle geometry with bounds checking, pixel readback (`read_pixels`), and CPU `Surface` (`create`, `from_rgba`, `load_bmp`, `save_bmp`, `convert`, `lock`).
- **Events & Input**: Type-safe `Event` extractors (`as_key`, `as_button`, `as_text`, `as_drop`, `as_user`, `as_gamepad_*`), custom events (`register_events`, `Event.user`, `Event.quit`, `push_event`), complete `SDLK_*` keycodes and `SCANCODE_*` constants, `get_keyboard_state`, `is_scancode_pressed`, `get_key_name`, global/relative mouse state, and system cursors.
- **Desktop Integration**: Plain & MIME-typed clipboard (`set_clipboard_data`, `get_clipboard_data`, primary selection), native OS file/folder pickers (`show_open_file_dialog`, `show_save_file_dialog`, `show_open_folder_dialog`), system tray icons & menus (`Tray`, `TrayMenu`, `TrayEntry`), and native message boxes.
- **Multimedia**: `AudioStream` playback/recording (`open_default_playback`, `open_default_recording`, `put_data`, `get_data_into`, gain/pause/resume/flush/clear) and `Gamepad` enumeration, buttons, axes, and rumble.

## Ergonomic vs. High-Performance APIs

`valk-sdl` offers both simple high-level APIs and safe zero-copy / batched / buffer-reusing counterparts:

| Task | Simple API | High-Performance / Zero-Copy API |
|---|---|---|
| Event loop | `poll_event() ?Event`, `wait_event() ?Event` | `poll_event_into(&ev)`, `poll_events_into(buf)` |
| Streaming textures | `tex.update(pixels, pitch, rect)` | `tex.lock(rect)` -> `lock.pixels()` (`local mut &[u8]`) |
| 2D primitives | `fill_rect`, `draw_rect`, `draw_line`, `draw_point` | `fill_rects`, `draw_rects`, `draw_lines`, `draw_points` |
| Pixel readback | `ren.read_pixels(rect)` -> `Surface` | `ren.read_pixels_rgba_into(out, rect)` |
| Surface pixels | `Surface.from_rgba(w, h, rgba)` | `surf.lock()` -> `lock.pixels()`, `surf.copy_pixels_into(out)` |
| Keyboard polling | `is_scancode_pressed(scancode)` | `get_keyboard_state()` (`local &[bool]`) |
| Clipboard data | `get_clipboard_data(mime)` -> `?Array[u8]` | `get_clipboard_data_into(mime, out)` -> `?uint` |
| Audio capture | `AudioStream.open_default_recording(spec)` | `stream.get_data_into(out)` |

All APIs validate handles, integer overflow, slice bounds, and geometry indices before calling into C.

## Example

```rust
use sdl

fn main() {
    sdl.init(sdl.INIT_VIDEO) ! exit(1)
    defer { sdl.quit() }

    let win = sdl.Window.create("Hello SDL3", 800, 500, sdl.WINDOW_RESIZABLE) ! exit(1)
    defer { win.destroy() }

    let ren = sdl.Renderer.create(win) ! exit(1)
    defer { ren.destroy() }
    let vsync_ok = ren.set_vsync(1)

    let running = true
    let ev = sdl.Event{}
    while running {
        while sdl.poll_event_into(&ev) {
            if ev.type == sdl.EVENT_QUIT : running = false
            let key = ev.as_key()
            if isset(key) && key.down && key.key == sdl.SDLK_ESCAPE : running = false
        }
        ren.set_draw_color(18, 22, 32, 255)
        ren.clear()
        ren.set_draw_color(79, 143, 247, 255)
        ren.fill_rect(.{ x: 100, y: 100, w: 200, h: 120 })
        ren.present()
        if !vsync_ok : sdl.delay(16)
    }
}
```

## Development

```sh
make test
make lint
make example
make docs
```
