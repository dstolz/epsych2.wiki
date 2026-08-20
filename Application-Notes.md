# Application Notes

Short field notes from working rigs: a measurement that surprised someone, a discrepancy between two instruments, a failure whose cause was not obvious from the code. Each answers **one question that cost real effort to answer**, in about a screen, with the numbers that settle it — so the next person to hit the same symptom reads the conclusion instead of re-deriving it.

These are **observations, not specifications**. A note records what was measured on a particular rig with particular hardware, and why it came out that way; your rig may differ. Where a note and the [reference documentation](https://github.com/dstolz/epsych2/tree/master/documentation) disagree about how the software *behaves*, the reference documentation wins.

<!-- app-notes:begin -->

### Calibration

| Note | What it covers |
|---|---|
| [Background noise reads high with a 1/4" microphone: instrument floor, not room noise](https://github.com/dstolz/stimgen/blob/main/documentation/calibration_notes/background_noise_mic_self_noise.md) | Why a 1/4" measurement mic reports ~10 dB more background than a 1/2" sound level meter, and when the panel's broadband figure is the instrument rather than the room |
| [Equalizer level applied twice in hardware: `Norm` = unityGainSpl and `Gain` = scale are the same correction](https://github.com/dstolz/stimgen/blob/main/documentation/calibration_notes/equalizer_hardware_level_double_correction.md) | Why an RPvds chain that sets both Norm to unityGainSpl and Gain to scale plays 12.7 dB too quiet, and which of the two numbers to keep |

<!-- app-notes:end -->

*The table above is generated from the note files themselves — edit a note, not this page.*

## When something here matters to you

Notes are worth reading in two situations. The first is diagnostic: a number on a screen looks wrong and you want to know whether the rig is broken, the software is wrong, or the instrument is simply at its limit. The second is interpretive — a measurement is correct but means something narrower than it appears, which is the usual case for noise floors, headroom figures, and anything measured near the bottom of an instrument's range.

If a note changes how the software should behave, that is a bug or a feature request, not a note. Raise it on the [issue tracker](https://github.com/dstolz/epsych2/issues) and the note becomes the evidence.

## Writing one

Notes live beside the code they describe — calibration notes in the [stimgen](https://github.com/dstolz/stimgen) submodule, since that is where the measurement code lives and where they are committed. The house structure is title-states-the-conclusion, a dated provenance line, then **Observation**, **Explanation**, and **Practical consequences**, with the arithmetic shown so the reader can check it.

Related reading: [[Stimuli and Calibration|Stimuli-and-Calibration]] for the calibration workflow itself, and [[Troubleshooting]] for problems with a known fix rather than a finding worth recording.
