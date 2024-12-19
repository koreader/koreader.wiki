## :warning: Known Issues

- No binaries yet (you can download artifacts from each commit/PR tests)
- **App won't ever be sandboxed, hardened, notarized or signed**. 
  - If you don't trust the binaries please build from source. You still need to convince Apple you want to run the binary you just built.

## Installation

1. Choose a release from the [releases](https://github.com/koreader/koreader/releases/) page
2. Click on the release tag
<img width="150" alt="An arrow points to the tag field of a release" src="https://github.com/user-attachments/assets/373d4c8c-66ff-4f6e-b646-5b10b66e1c11">

3. View workflows for the latest commit and select details for any macOS release

<img width="700" alt="image" src="https://github.com/user-attachments/assets/867c09b6-3879-4e44-8b7d-936acc3d4bee" />

4. Select summary on the side and download the artifact appropriate for your device. Apple Silicon macs use arm64.
2. Decompress the zip file, then decompress the 7z file using [Keka](https://www.keka.io/en/) or [The Unarchiver](https://theunarchiver.com/).
3. Move the application somewhere outside ~/Downloads
4. Right click and open the application to bypass gatekeeper. You only need to do this for the first launch.

## CLI interface

If you want to access koreader using the commandline don't do a symlink. Just export the PATH.

For example: for `/Applications/KOReader.app` do `export PATH=$PATH:/Applications/KOReader.app/Contents/MacOS`

