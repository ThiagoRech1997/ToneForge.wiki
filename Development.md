# Development

## Prerequisites

- Android Studio Hedgehog or newer
- Android SDK API 27+
- NDK (Native Development Kit)
- Android device with microphone

## Build

```bash
# Clone the repository
git clone <repository-url>
cd ToneForge

# Open in Android Studio or build via command line
./gradlew assembleDebug
```

## Project Structure

The project uses:
- **Gradle**: Build system
- **CMake**: Native code build
- **JNI**: Java-C++ interface
- **AudioRecord/AudioTrack**: Android audio API
- **Fragments**: Multi-screen navigation
- **RecyclerView**: Drag-and-drop interface
- **SharedPreferences**: Data persistence

## Compatibility

- **Minimum Android**: 8.1 (API 27)
- **Architectures**: ARM64, ARM32, x86, x86_64
- **Sample rate**: 48kHz
- **Format**: PCM Float 32-bit
- **Channels**: Mono (input and output)

## Troubleshooting

### Common Issues

1. **Audio not working**: Check microphone permissions
2. **High latency**: Use device with low audio latency
3. **Crash on startup**: Verify NDK is installed
4. **Effects not applying**: Restart audio
5. **Presets not saving**: Check disk space
6. **Order not persisting**: Restart app

### Logs

Use `adb logcat` to see detailed logs:
```bash
adb logcat | grep ToneForge
```

## Roadmap

### ✅ Completed
- [x] Real-time audio pipeline
- [x] Basic effects (Gain, Distortion, Delay, Reverb)
- [x] Real-time tuner
- [x] Preset system
- [x] Customizable effect order
- [x] Modulation effects (Chorus, Flanger, Phaser)
- [x] Advanced controls (dry/wet mix, distortion types)
- [x] Multi-screen interface with navigation
- [x] 3-band Equalizer (EQ)
- [x] Compressor with advanced controls
- [x] Informative tooltips system
- [x] Quick parameter reset
- [x] Export/import presets
- [x] Favorites system
- [x] Visual effect chain representation
- [x] Oversampling for better quality
- [x] Background processing with ForegroundService
- [x] Persistent notification with quick controls
- [x] Robust permission management
- [x] Automatic state recovery
- [x] Pipeline system with automatic recovery
- [x] Latency adjustment: Choose between lower latency or greater stability
- [x] MIDI Learn for external control
- [x] Automation system: Record and playback parameter changes

### 🚧 Partially Implemented
- [x] Metronome (UI + basic C++ integration)
- [x] Looper (UI + basic C++ integration)
- [x] Recorder (UI ready, basic functionality)

### 🔄 In Development
- [ ] Metronome improvements (animations, visualization)
- [ ] Looper improvements (timer, duration visualization)
- [ ] Complete recorder functionality

### 📋 Upcoming Features
- [ ] Complete automation persistence (save/load)
- [ ] Automation editing interface
- [ ] Automation synchronization with metronome
- [ ] Customizable response curves
- [ ] Interface improvements (animations, transitions)
- [ ] Support for different sample rates
- [ ] Integration with external DAWs

## Contributing

This project is open source. Feel free to contribute!

### Development Guidelines

1. **Code style**: Follow Android and C++ best practices
2. **Testing**: Test on multiple devices and Android versions
3. **Documentation**: Update documentation for new features
4. **Performance**: Consider audio latency and CPU usage
5. **Compatibility**: Ensure backward compatibility

---

See [Architecture](architecture.md) for technical details. 