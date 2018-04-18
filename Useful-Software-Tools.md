
# Recording interviews

## Mobile apps
Android has a useful, simple audio recording application built-in since Android 7.

## Audio recorder
You can also purchase an audio recorder for little money (£€30-40).

# Transcribing interviews

If the volume of the recording is too low, [it can be amplified](https://trac.ffmpeg.org/wiki/AudioVolume) with:

    ffmpeg -i interview.mp3 -filter:a "volume=5.0" amplified.mp3

2 very good tools for helping with transcribing interviews are:
- [Parlatype](https://gkarsay.github.io/parlatype/) 
- [OTranscribe](http://otranscribe.com/)
  - adb pull /sdcard/Music/SoundRecords /tmp
  - ffmpeg -i SoundRecord-2018-03-29-12-36-18.wav -vn -ar 44100 -ac 2 -ab 192k -f mp3 interview.mp3
  - chromium http://otranscribe.com/

# Recording usability testing sessions

# Editing usability testing sessions 