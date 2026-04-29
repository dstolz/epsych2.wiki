# Recording and Peripherals

> Quick links: [Home](Home) | [Getting Started](Getting-Started) | [Developer Guide](Developer-Guide) | [Reference Index](Reference-Index)

This page maps the stand-alone device utilities that now live beside the core EPsych runtime. Use it when your workflow needs commutator control, direct webcam capture, VLC-backed streaming and recording, or other non-core device helpers.

## Main tools

| Need | Main class or tool | Notes |
| --- | --- | --- |
| Control a Nano motor commutator | `peripherals.NanoMotorControl`, `peripherals.NanoMotorControlGUI` | Serial controller plus compact UI. `RunExpt` can launch the GUI from the View menu. |
| Record one camera directly in MATLAB | `peripherals.WebcamRecorder` | Uses Image Acquisition Toolbox and `VideoWriter`, with optional audio and sync metadata. |
| Launch VLC-backed webcam capture | `VlcRecorder` | Uses VLC's RC socket and DirectShow capture on Windows. |
| Coordinate multiple VLC webcams | `VlcRecorderGroup` | Validates unique webcam names, ports, and recording targets before launch. |
| Operate syringe pumps | [PumpCom](peripherals_PumpCom) | Separate page for the pump-control wrapper. |

## Commutator control

```matlab
motor = peripherals.NanoMotorControl(Port="COM6", AutoDetect=true);
motor.connect();
motor.moveDeg(90, 120);

gui = peripherals.NanoMotorControlGUI(Port="COM6");
```

`NanoMotorControlGUI` adds jog controls, speed setting, move commands, position display, and an always-on-top option. `RunExpt.LaunchCommutatorGUI` uses this GUI directly.

## Direct webcam capture inside MATLAB

```matlab
devices = peripherals.WebcamRecorder.listDevices("winvideo");
rec = peripherals.WebcamRecorder("HD Webcam", struct( ...
    'Filename', "C:\temp\session.mp4", ...
    'ShowControls', true));
rec.start();
rec.stop();
```

`WebcamRecorder` supports preview, disk recording, optional audio capture, device and format switching, and a metadata sidecar for synchronization. It is the MATLAB-native choice when you want one camera controlled from a script or embedded UI.

## VLC-backed webcam capture

```matlab
webcams = VlcRecorder.listWebcams();
vlc = VlcRecorder();
streamUrl = vlc.launchWebcam(webcams(1), ...
    'RecordingFile', fullfile(tempdir, 'vlc_webcam_capture.ts'), ...
    'StreamPort', 8080, ...
    'ShowPreview', true);
vlc.connect();
vlc.quit();
```

Use this path when you want HTTP streaming, DirectShow-backed capture, or recording that is intentionally separate from MATLAB's Image Acquisition pipeline. VLC must be installed on Windows.

## Multi-camera VLC capture

```matlab
webcams = VlcRecorder.listWebcams();
configs(1) = struct('Name', "Front", 'WebcamName', webcams(1), ...
    'RecordingFile', fullfile(tempdir, 'front.ts'), 'StreamPort', 8080);
configs(2) = struct('Name', "Side", 'WebcamName', webcams(2), ...
    'RecordingFile', fullfile(tempdir, 'side.ts'), 'StreamPort', 8081);

group = VlcRecorderGroup(configs);
group.launchWebcams();
group.connect();
group.quit();
```

Each camera needs a unique RC port and stream port. `VlcRecorderGroup` coordinates launch, connection, recording state, and cleanup across multiple VLC instances.

## Requirements and gotchas

- `peripherals.WebcamRecorder` depends on Image Acquisition Toolbox-compatible devices.
- `VlcRecorder` and `VlcRecorderGroup` depend on VLC being installed and reachable at the configured path.
- `NanoMotorControl` defaults to 115200 baud and works best when the configured COM port stays stable across sessions.

## Source entry points

- [obj/+peripherals/@NanoMotorControl/NanoMotorControl.m](https://github.com/dstolz/epsych2/blob/master/obj/+peripherals/@NanoMotorControl/NanoMotorControl.m)
- [obj/+peripherals/@NanoMotorControlGUI/NanoMotorControlGUI.m](https://github.com/dstolz/epsych2/blob/master/obj/+peripherals/@NanoMotorControlGUI/NanoMotorControlGUI.m)
- [obj/+peripherals/@WebcamRecorder/WebcamRecorder.m](https://github.com/dstolz/epsych2/blob/master/obj/+peripherals/@WebcamRecorder/WebcamRecorder.m)
- [helpers/@VlcRecorder/VlcRecorder.m](https://github.com/dstolz/epsych2/blob/master/helpers/@VlcRecorder/VlcRecorder.m)
- [helpers/@VlcRecorderGroup/VlcRecorderGroup.m](https://github.com/dstolz/epsych2/blob/master/helpers/@VlcRecorderGroup/VlcRecorderGroup.m)
- [obj/exampleVlcWebcamRecorder.m](https://github.com/dstolz/epsych2/blob/master/obj/exampleVlcWebcamRecorder.m)
- [obj/exampleVlcMultiWebcamRecorder.m](https://github.com/dstolz/epsych2/blob/master/obj/exampleVlcMultiWebcamRecorder.m)

## Read next

- [RunExpt GUI overview](RunExpt_GUI_Overview)
- [Toolbox Overview](Toolbox_Overview)
- [NanoMotorControl](peripherals_NanoMotorControl)
- [PumpCom](peripherals_PumpCom)
