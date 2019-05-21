This document describes necessary adjustments to the code when upgrading to a higher major version. See also [Changelog](https://github.com/sillsdev/libpalaso/blob/master/CHANGELOG.md).

## Version 7.0

All the breaking changes are in the `SIL.Media` assembly:

- `IAudioRecorder.SelectedDevice` now returns a `IRecordingDevice` instead of `RecordingDevice`. This is implemented
  in both NAudio and AlsaAudio `RecordingDevice` classes. This allows to use the same assembly on both Windows and
  Linux (although the limitations what works and what doesn't work remain the same)
- rename `AudioIrrKlangSession` to `WindowsAudioSession`. `AudioAlsaSession` and `WindowsAudioSession` are now
  internal (they were never intended to be used directly)
- move some interfaces around so that they live in `SIL.Media` instead of `SIL.Media.Naudio`:
  `IAudioRecorder`, `RecordingState`, `IAudioPlayer`

