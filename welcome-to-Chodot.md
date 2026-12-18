# Using Chodot

Chodot embeds the [ChucK](https://chuck.stanford.edu/) VM in Godot 4 as a GDExtension. You write ChucK code, run it as *shreds*, and talk to it from GDScript through global variables and events. Its audio comes out of normal `AudioStreamPlayer` nodes.

> **Status:** early development. The API may change.

## Requirements

- Godot **4.3 or later**
- A built copy of the extension (see [Building](#building))

## Building

The compiled library is not committed to git (`project/addons/example/bin/.gitignore` ignores it), so you have to build it yourself.

```sh
git clone --recurse-submodules <repo-url>
cd chodot
scons                          # debug build, for the editor
scons target=template_release  # release build, needed to export a game
```

You need `scons`, a C++ compiler, `flex` and `bison`. Pass `platform=macos`, `linux` or `windows` to override platform detection. The output goes to `project/addons/example/bin/`, and `example.gdextension` already lists the file names Godot looks for.

An exported game loads the **release** library, so build `template_release` for every platform you export to.

## Quick start

1. Open `project/` in Godot (or copy `addons/example` into your own project).
2. Add three nodes:
   - an `AudioStreamPlayer` whose **Stream** is an `AudioStreamGenerator`
   - a `ChuckVMManager`
   - the `AudioStreamPlayer` assigned to the manager's **AudioStreamPlayer** property
3. Play the player. The manager only renders audio while its player is playing.

```gdscript
extends Node

@onready var player: AudioStreamPlayer = $AudioStreamPlayer
@onready var chuck: ChuckVMManager = $ChuckVMManager

func _ready() -> void:
	player.play()
	chuck.run_code("SinOsc s => dac; 0.3 => s.gain; 440 => s.freq; while (true) { 1::second => now; }")
```

`AudioStreamGenerator` runs at 44100 Hz by default, which matches the VM's sample rate. Don't change it.

## Loading ChucK code

| Method | What it does |
| --- | --- |
| `run_code(code: String) -> bool` | Compiles a string and runs it as a new shred. Returns `false` on a compile error. |
| `add_shred(filename: String) -> bool` | Compiles a file from the **file system** and runs it. |
| `get_shred_ids()` | IDs of the shreds you have started. |
| `remove_shred(id)` / `remove_last_shred()` / `remove_all_shreds()` | Stop shreds. |

**Use `run_code` for game assets.** `add_shred` passes the path straight to ChucK, which reads from disk. It does not understand `res://` paths, and those files aren't on disk in an exported game. The `chuck_importer` addon imports `.ck` files as `ChuckFile` resources, so the usual pattern is:

```gdscript
@export var chuck_file: ChuckFile

func _ready() -> void:
	chuck.run_code(chuck_file.contents)
```

Compile errors are printed to Godot's output panel, because ChucK's stdout and stderr are redirected there.

## Talking to ChucK

Declare a `global` in ChucK, then use it from GDScript by name.

```chuck
global float shot_pitch;
global Event shot;
```

### Setting values

```gdscript
chuck.set_global_float("shot_pitch", 4.0)
chuck.set_global_int("level", 3)
chuck.set_global_string("mode", "boss")
```

### Events

```gdscript
chuck.broadcast_global_event("shot")  # wakes every shred waiting on it
chuck.signal_global_event("shot")     # wakes one waiting shred
```

### Reading values

Reads are asynchronous. Register the variable once, then read the latest value any time:

```gdscript
chuck.watch_global_float("the_frequency")
# later, e.g. in _process:
var f := chuck.get_global_float("the_frequency")
```

`watch_global_int`/`get_global_int` and `watch_global_string`/`get_global_string` work the same way. Watched values are refreshed once per frame, so a value can be a frame old.

### Listening for ChucK events

When an `Event` is declared `global` in your code, the manager listens to it. Each time ChucK broadcasts or signals it, Godot emits `chuck_event(event: String)`:

```gdscript
chuck.chuck_event.connect(func(name: String): print("ChucK fired ", name))
```

## Audio routing

ChucK renders **8 stereo pairs**. Player *i* receives `dac` channels `2i` and `2i+1`, so one VM can feed several `AudioStreamPlayer` nodes, for example music on player 0 and effects on player 1.

```gdscript
chuck.audio_stream_players = [$Music, $Sfx]   # each needs an AudioStreamGenerator, and must be playing
```

```chuck
SinOsc a => dac.chan(0);   // player 0, left
SinOsc b => dac.chan(2);   // player 1, left
```

Use `get_output_peak(index)` for the current peak level of player `index`, which is handy for visualisers. The old single-player `AudioStreamPlayer` property still works and maps to player 0.

## Example: a gunshot sound effect

`shot.ck`:

```chuck
global Event shot;
global float shot_pitch;

Noise n => LPF f => ADSR env => dac;
SinOsc thump => env;
0.5 => thump.gain;
env.set(1::ms, 80::ms, 0.0, 10::ms);

while (true) {
    shot => now;
    (60 + shot_pitch) => thump.freq;
    1 => env.keyOn;
    for (0 => int i; i < 80; i++) {
        4000 - i*45 => f.freq;
        1::ms => now;
    }
    1 => env.keyOff;
}
```

GDScript:

```gdscript
@export var shot_ck: ChuckFile

func _ready() -> void:
	$AudioStreamPlayer.play()
	$ChuckVM.run_code(shot_ck.contents)

func fire() -> void:
	$ChuckVM.set_global_float("shot_pitch", randf_range(-10.0, 10.0))
	$ChuckVM.broadcast_global_event("shot")
```

Start the shred once, then trigger it with events. That is far cheaper than compiling code for every shot.

## Performance notes

- ChucK computes audio per sample. A few oscillators, filters and envelopes are cheap. FFT/analysis, large reverbs, physical-model instruments and many simultaneous voices are expensive.
- The VM is run from the manager's `_process`, on Godot's **main thread**. Heavy ChucK patches take frame time, so profile with Godot's profiler.
- Compiling (`run_code`, `add_shred`) is the expensive step. Do it at load time, not in the middle of gameplay.
- A shred waiting on an event costs nothing, but UGens still connected to `dac` keep being computed.

## Running the tests

```sh
godot --headless --path project -s res://tests/run_tests.gd
```

The runner executes every `res://tests/test_*.gd` and exits non-zero on any failure. The tests also show working examples of each API call.

## Known limitations

- Early-stage API, subject to change.
- Sample rate is fixed at 44100 Hz.
- Maximum of 8 output players.
- The addon and library are still named `example`.
- The `chuck_event` signal carries only the event's name, not any data.
