`ChuckHotReload` is a small GDScript node that reruns your ChucK programs while your game is running. Edit a `.ck` file, save it, and hear the change without restarting the game.

It is **debug-only**: in release builds the node disables itself and does nothing.

## Setup

1. Make sure the `addons/example/` folder (which contains `chuck_hot_reload.gd`) is in your project.
2. Add a `ChuckHotReload` node to your scene, for example as a child of your `ChuckVMManager`.
3. In the Inspector, set the properties below.
4. Run the game. Press **F6**, or just save a `.ck` file.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `vm` | `ChuckVMManager` | none | The VM whose shreds are reloaded. Required. |
| `files` | `Array[String]` | `[]` | `.ck` programs to run, in order. Use `res://` paths. |
| `prelude_file` | `String` | `""` | Optional shared ChucK code prepended to every program. |
| `reload_key` | `Key` | `KEY_F6` | Key that triggers a manual reload. |
| `watch` | `bool` | `true` | Reload automatically when a file's modification time changes. |

## Signals

| Signal | Description |
|---|---|
| `reloaded` | Emitted after all files have been rerun. |
| `reload_failed(file: String)` | Emitted when a file fails to compile. |

## Methods

- `reload()`: reload now, from your own code.

## Restoring global values

A reload calls `remove_all_shreds()` and starts every program again. ChucK global values set from GDScript (a music track, volumes and so on) do not reliably survive this. Connect `reloaded` and set them again:

```gdscript
func _ready() -> void:
	$ChuckHotReload.reloaded.connect(_apply_globals)

func _apply_globals() -> void:
	$ChuckVM.set_global_int("track", _track)
	$ChuckVM.set_global_float("volume", _volume)
```

## Showing compile errors

```gdscript
$ChuckHotReload.reload_failed.connect(func(f): push_warning("ChucK compile failed: " + f))
```

Compile details are printed to the console by the VM. Because a failed reload has already removed the old shreds, a typo leaves silence until you save a fixed file.

## Notes and limitations

- **Restarts everything.** All shreds are removed and the listed files rerun. Replacing only the edited shred would need native support in the extension.
- **`res://` paths.** The script reads files with `FileAccess`, which works on `res://` in the editor and debug runs. It is not meant for exported builds.
- **Compile cost.** Compiling can cause a brief hitch on reload.
- **Main thread.** Everything runs on Godot's main thread.
