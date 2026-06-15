# Male Voice Changer - Setup Instructions

## Overview
This is a real-time voice changer that transforms your female voice to a deeper, more masculine-sounding voice with a subtle Asian accent character. Perfect for Discord calls and other voice chat applications.

## Prerequisites
- Python 3.8 or higher
- A microphone connected to your computer
- Headphones or speakers to hear the output

## Installation

### Step 1: Install Python Dependencies

```bash
pip install -r requirements.txt
```

If you get PyAudio installation errors, try:
- **Windows**: `pip install pipwin` then `pipwin install pyaudio`
- **macOS**: `brew install portaudio` then `pip install pyaudio`
- **Linux**: `sudo apt-get install portaudio19-dev python3-dev` then `pip install pyaudio`

### Step 2: Run the Voice Changer

```bash
python voice_changer.py
```

You should see:
```
============================================================
REAL-TIME MALE VOICE CHANGER
============================================================

Starting voice changer...
Sample Rate: 44100 Hz
Pitch Shift: -4 steps
Formant Shift: 0.92
Volume Boost: 1.1x

Listening to microphone and outputting transformed voice...
Press Ctrl+C to stop

✓ Voice changer is ACTIVE
```

## Configuration

Open `voice_changer.py` and modify the parameters in the `RealTimeVoiceChanger.__init__()` method:

```python
self.pitch_shift_steps = -4      # Range: -6 to -2 (lower = deeper voice)
self.formant_shift_factor = 0.92  # Range: 0.85 to 0.98 (lower = more masculine)
self.volume_boost = 1.1           # Range: 0.8 to 1.5 (volume multiplier)
```

### Recommended Settings for Asian Japanese Guy Voice:
```python
self.pitch_shift_steps = -4       # Good male voice depth
self.formant_shift_factor = 0.90  # Slightly more masculine
self.volume_boost = 1.1           # Natural volume level
```

## Using with Discord (and other apps)

### Option 1: Direct Output (Simplest)
1. Your transformed voice will play through your default speakers/headphones
2. Discord/games will pick it up from your microphone

### Option 2: Virtual Audio Cable (Advanced)

**Windows:**
1. Download VB-Audio Virtual Cable (free): https://vb-audio.com/Cable/
2. Install it and restart your computer
3. In Discord: Settings → Voice & Video → Input Device → "CABLE Output"
4. Run the voice changer script

**macOS:**
1. Install SoundFlower: https://github.com/mattingall/Soundflower
2. Set your Input to Soundflower and Output to Soundflower
3. Follow Discord setup above

**Linux:**
1. Use PulseAudio loopback module (usually pre-installed)
2. Configure your audio input/output as needed

## Troubleshooting

### No audio input detected
- Make sure your microphone is connected and set as default in system settings
- Check that other apps aren't using your microphone
- Try: `python -c "import sounddevice; print(sounddevice.query_devices())"`

### Sound is distorted/clipping
- Lower the `volume_boost` value
- Lower your microphone input level in system settings

### Audio is too quiet
- Increase `volume_boost`
- Raise your microphone input level

### Latency/delay issues
- The script uses `latency='low'` for minimal delay
- Close other applications to free up CPU
- Reduce your chunk size in the code if needed

### Can't hear your voice
- Make sure your speakers/headphones are connected
- Check audio output device settings
- Try unplugging and replugging your audio devices

## Fine-tuning Your Voice

Experiment with these combinations:

| Goal | Pitch | Formants | Volume |
|------|-------|----------|--------|
| Deeper voice | -5 to -6 | 0.85-0.88 | 1.0 |
| Natural guy voice | -4 | 0.90-0.92 | 1.1 |
| Lighter guy voice | -2 to -3 | 0.95-0.98 | 1.0 |
| Aggressive voice | -6 | 0.85 | 1.3 |

## Performance Tips

- Close Discord/games before starting the voice changer
- Run on an SSD for better performance
- Use a dedicated USB microphone if possible
- Keep your CPU temperature cool

## Common Issues & Solutions

**Q: The voice doesn't sound natural**
A: Adjust the pitch_shift_steps and formant_shift_factor gradually. The voice quality depends on your input audio quality too.

**Q: I hear echo/feedback**
A: Your microphone and speakers are too close. Move them apart or use noise cancellation.

**Q: It crashes when I start it**
A: Reinstall PyAudio or update your audio drivers.

## Enjoy!
Have fun with your new voice! Let me know if you need any adjustments.
