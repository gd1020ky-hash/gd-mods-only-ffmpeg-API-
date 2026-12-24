# ffmpeg-api
A mod that lets developers easily interact with ffmpeg to record raw videos, and mix video and audio files.

## Usage

### Record videos

<details>
  <summary>Normal API</summary>

```cpp
#include <eclipse.ffmpeg-api/include/recorder.hpp>

void video() {
    ffmpeg::Recorder recorder;

    ffmpeg::RenderSettings settings;

    //ffmpeg-api will automatically handle conversion between the input pixel
    //format and the codec's pixel format
    settings.m_pixelFormat = PixelFormat::RGB0;
    settings.m_codec = "h264_nvenc"; //fetch codecs using recorder.getAvailableCodecs()
    settings.m_bitrate = 30000000;
    settings.m_width = 1920;
    settings.m_height = 1080;
    settings.m_fps = 60;
    settings.m_outputFile = "output_video.mp4";

    //insert your raw data here
    std::vector<uint8_t> frame;

    recorder.init(settings);

    for(int i = 0; i < 60; i++)
        recorder.writeFrame(frame);

    recorder.stop();
}
```

</details>

<details>
  <summary>Event-based API</summary>

```cpp
#include <events.hpp>

void video() {
    ffmpeg::events::Recorder recorder;

    ffmpeg::RenderSettings settings;

    //ffmpeg-api will automatically handle conversion between the input pixel
    //format and the codec's pixel format
    settings.m_pixelFormat = PixelFormat::RGB0;
    settings.m_codec = "h264_nvenc"; //fetch codecs using recorder.getAvailableCodecs()
    settings.m_bitrate = 30000000;
    settings.m_width = 1920;
    settings.m_height = 1080;
    settings.m_fps = 60;
    settings.m_outputFile = "output_video.mp4";

    //insert your raw data here
    std::vector<uint8_t> frame;

    recorder.init(settings);

    for(int i = 0; i < 60; i++)
        recorder.writeFrame(frame);

    recorder.stop();
}
```

</details>

### Mix audio

<details>
  <summary>Normal API</summary>

```cpp
#include <eclipse.ffmpeg-api/include/audio_mixer.hpp>

void audioFile() {
    ffmpeg::AudioMixer::mixVideoAudio("video.mp4", "audio.mp3", "output_mp3.mp4");
    ffmpeg::AudioMixer::mixVideoAudio("video.mp4", "audio.wav", "output_wav.mp4");
}

void audioRaw() {
    //insert your raw data here
    std::vector<float> raw;
    ffmpeg::AudioMixer::mixVideoRaw("video.mp4", raw, "output_raw.mp4");
}
```

</details>

<details>
  <summary>Event-based API</summary>

```cpp
#include <events.hpp>

void audioFile() {
    ffmpeg::events::AudioMixer::mixVideoAudio("video.mp4", "audio.mp3", "output_mp3.mp4");
    ffmpeg::events::AudioMixer::mixVideoAudio("video.mp4", "audio.wav", "output_wav.mp4");
}

void audioRaw() {
    //insert your raw data here
    std::vector<float> raw;
    ffmpeg::events::AudioMixer::mixVideoRaw("video.mp4", raw, "output_raw.mp4");
}
```

</details>

## Build instructions
The CI builds Android 32-bit/64-bit, Windows 64-bit, macOS, and iOS packages. FFmpeg 8.1.2 is linked statically on every platform.

### Windows, macOS, and iOS
These targets use the FFmpeg dependency pinned in `vcpkg.json`. Install it with vcpkg in manifest mode, then configure the Geode build with vcpkg's toolchain file:

```sh
cd ffmpeg-api
vcpkg install --triplet <platform-triplet>
geode build --platform <geode-platform> --config Release -- \
  -DCMAKE_TOOLCHAIN_FILE=<vcpkg-root>/scripts/buildsystems/vcpkg.cmake
```

Use `x64-windows-static-md` for Windows, `x64-osx` or `arm64-osx` for macOS, and `arm64-ios` for iOS. The project includes `vcpkg.json` so vcpkg installs FFmpeg 8.1.2 and the required codecs.

### Android
Android uses [ffmpeg-android-maker](https://github.com/EclipseMenu/ffmpeg-android-maker/). Install its prerequisites, including `pkg-config`, and follow the repository README:

```sh
git clone https://github.com/EclipseMenu/ffmpeg-android-maker/
cd ffmpeg-android-maker
./ffmpeg-android-maker.sh --enable-libaom --enable-libvpx --enable-libx264 --enable-libx265 --android-api-level=24
```

For Android 32-bit, set the minimum platform to 24 when building the mod:

```sh
geode build --path ffmpeg-api --platform android32 --config Release -- -DANDROID_PLATFORM=24
```