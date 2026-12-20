# MKM v1.1.0 - MIDI Keybind Mapper

A Windows desktop app that maps incoming MIDI notes to keyboard or mouse inputs for PC games. It has been tested with an MPS-850 electronic drum kit using MIDI to USB. It is intended to work with other MIDI input devices that Windows recognizes, but compatibility with other devices has not yet been verified.

**Release:** v1.1.0 feature set  
**Platform:** Windows 10/11  
**Project status:** Audio input is available for instruments connected through an audio interface

## Download
Download the latest ZIP from [Releases](https://github.com/hologram33/midi-keybind-mapper/releases/latest), extract it, and run `MidiKeybindMapper.exe` as administrator

## (new) v1.1.0 features
- Experimental audio input for instruments connected through an audio interface
- A selector to switch between MIDI and audio input
- Input can also detect pitched sounds from microphones, including sung notes

## v1.0.2
- Fixed the in-app updater so users can download and apply new versions directly from the app

## v1.0

- Enumerate available MIDI input devices and connect/disconnect from a selected device
- Receive MIDI Note On events from a connected MIDI input device
- Add and remove mapping rows
- Record/reassign a MIDI note until recording is stopped
- Capture one keyboard key per capture action
- Send keyboard scan-code input using Win32 `SendInput`, with `keybd_event` as a fallback
- Capture and send standard mouse actions:
  - Left, right, middle, and side buttons 4/5
  - Vertical wheel up/down and horizontal wheel left/right
- Choose an output mode per mapping:
  - **Tap:** press then release after the configured duration (0–5000 ms; 0 is sent as a 1 ms minimum tap)
  - **Toggle:** first hit activates the output; the next hit releases it (duration is ignored)
- Configure duration separately for each mapping.
- See MIDI activity through per-row LEDs; a Toggle LED stays lit while its output is active
- Active Toggle outputs are released when the app closes
- Save/load mappings, output type, mouse action, mode, and duration using `config.json`
- English and Romanian UI

## Technology

- **C# / .NET 8** - application language and runtime
- **WPF** - desktop UI
- **NAudio.Midi 2.2.1** - MIDI input and device enumeration
- **YIN pitch detection** - monophonic pitch estimation for audio input
- **Win32 APIs** - keyboard/mouse input injection and mouse-button capture
- **System.Text.Json** - configuration persistence

## Current limitations

- Audio input is experimental and works best with one note at a time; chord detection is not supported
- Detection accuracy may vary with microphone quality, background noise, and pitch changes while singing. The app may detect a sung note as slightly higher or lower than intended
- Mouse X/Y movement (camera/look movement) is not implemented
- Virtual Xbox/controller output is not implemented
- Some games may ignore simulated keyboard/mouse input or require the app and game to run with the same privilege level (must be run as administrator).

## List of tested devices
[ connected via USB-MIDI using a USB Type-B-to-Type-A cable ]
- MPS-850 electronic drum kit
- KORG PA600 keyboard

[ connected through an audio interface ]
- Yamaha Revstar element RSE20 guitar + Yamaha AG03 MK2

## List of tested games

- Kingdom Hearts 1
- Elden Ring
- Geometry Dash

**Note:** in the listed games, only basic movement and attacks have been tested so far; controls still need refinement and additional features

