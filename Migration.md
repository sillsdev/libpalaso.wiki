This document describes necessary adjustments to the code when upgrading to a higher major version. See also [Changelog](https://github.com/sillsdev/libpalaso/blob/master/CHANGELOG.md).

## Migrating to version 7.0

All projects are now only compiled for `AnyCPU` and require VS2017+ or Mono 5+ to build. Almost all assemblies are now strong-named.

All breaking API changes are in the `SIL.Media` assembly:

- `IAudioRecorder.SelectedDevice` now returns a `IRecordingDevice` instead of `RecordingDevice`. This is implemented
  in both NAudio and AlsaAudio `RecordingDevice` classes. This allows to use the same assembly on both Windows and
  Linux (although the limitations what works and what doesn't work remain the same)
- rename `AudioIrrKlangSession` to `WindowsAudioSession`. `AudioAlsaSession` and `WindowsAudioSession` are now
  internal (they were never intended to be used directly)
- move some interfaces around so that they live in `SIL.Media` instead of `SIL.Media.Naudio`:
  `IAudioRecorder`, `RecordingState`, `IAudioPlayer`

### Additional things that changed for version 7

- All projects switched to the new sdk-style project files
- Added old-style `*-Designer.csproj` files for projects that implement dialogs or custom controls so that it’s possible to edit the forms/controls in Visual Studio’s designer
- Projects now require Visual Studio 2017, <= VS2015 won’t work. Using VS Code or Rider will also work. On Linux we require Mono 5.
- Check platform at runtime instead of compile-time - no more `#if MONO` statements in the code; same binary will work cross-platform.
- All projects are only compiled for `AnyCPU`
- Refactored SIL.Media:
  - Defined new `IRecordingDevice` interface which `IAudioRecorder.SelectedDevice` now returns. This interface is implemented in the `RecordingDevice` class of both NAudio and AlsaAudio. Since this is a breaking change the libpalaso version number went up to 7.0.
  - Load the correct 32- or 64-bit version of irrKlang.NET4 at runtime.
- (Almost) all assemblies are now strong-named. There’s only one or two where strong-naming is not possible because of mixed-platform dependencies.
- Added a [`CHANGELOG.md`](https://keepachangelog.com) file. Relevant changes and bugfixes should be documented in here. What gets added will show up as release notes on the nuget packages on nuget.org. What should go in this document is:
  - Any changes to the API
  - Bugfixes since the last released version
  - Other relevant changes that affect the consumers of the library
- Added [GitVersion](https://gitversion.readthedocs.io) to calculate the version number

See the [Google doc](https://docs.google.com/document/d/13KgAhU-UMVgbjRqVLbRpnBGMF45ph5JBuI8FzHNGRDA/edit?usp=sharing) for a more detailed discussion of the changes and the reasons why things were done a certain way.


