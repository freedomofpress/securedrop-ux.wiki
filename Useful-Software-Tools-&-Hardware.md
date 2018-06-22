
# Recording interviews

## Mobile apps

Android has a useful, simple audio recording application built-in since Android 7.

## Audio recorder

* an audio recorder for little money (£€30-40).
* a Galaxy Samsung SIII with the default recorder app from lineageos
* [TP8 Telephone Pick-Up](https://www.olympus-europa.com/site/en/a/audio_accessories/accessories_professional_dictation/microphones/tp8_telephone_pickup_pro/index.html) to record interviews done via mobile (software solutions are flaky or proprietary)

## Audio recorder on GNU/Linux

To record a conversation over jit.si for instance

* apt-get install [simplerecorder](http://www.maartenbaert.be/simplescreenrecorder/)
* simplerecorder # test it before the real interview, the interface is not super intuitive and it's easy to get it wrong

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