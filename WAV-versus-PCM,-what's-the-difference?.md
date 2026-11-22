Redsea can take in MPX in two different formats: 1) raw PCM and 2) audio file (e.g. WAV).

By default, with no options, redsea assumes you are giving raw PCM samples via stdin. This is equivalent to saying `redsea -i mpx`. This may cause a common confusion with similar WAV files.

(In a future release, the default input format will be removed.)

As a summary:

| | Raw PCM  | WAV |
| ------------- | ------------- | ------------- |
| redsea usage  | `redsea -i mpx -r <rate>` | `redsea -f file.wav` |
| Headers? | no  | yes |
| Sample format | mono s16le | any format (automatic) |
| If you use the wrong parameter | redsea won't start | warning; results will be noisy |

This default functionality may be removed in a future release.

## Raw PCM

Raw PCM ([Wikipedia](https://en.wikipedia.org/wiki/Raw_audio_format)) is specified using option `-i mpx`. It means a stream of samples without any header. In redsea's case, it's assumed to be a stream of real-valued (not IQ) 16-bit signed integers. Because raw PCM does not have any headers, you need to provide the sample rate as a command-line parameter:

```bash
redsea -i mpx -r 200k < input.pcm
```

This format is often used for streaming samples live from a receiver program.

Redsea will accept anything as raw PCM. It's not easy for redsea to detect that the input is, by accident, not really PCM. Because PCM can freely contain any values, it's possible (although highly unlikely) that a true signal sometimes masquerades as the header of some other format. This is why we are not doing many checks to the PCM bytes themselves; although we try to print a helpful warning if WAV headers are seen, starting from v1.3.0.

## WAV

A WAV file ([Wikipedia](https://en.wikipedia.org/wiki/WAV)) begins with a header, which is a short snippet of information containing the sample format, samplerate, number of channels, etc. It is followed by the raw samples. They can be in any format and redsea will convert internally (even MP3), but often this is PCM inside the WAV. That's why a WAV file may look a bit like PCM to many programs, including redsea.

If a WAV (or AIFF, AU, ...) file is fed to redsea but `-i mpx` is used, redsea thinks it's reading raw PCM. It will read the header and think, hey these are just normal PCM samples. But they are not, and they will give a big spurious energy spike to the AGC and timing synchronizer. The samplerate information will be ignored. Encoding information and byte order will be ignored. This all probably leads to a corrupted signal.

The correct way to read a WAV file is:

```bash
redsea -f input.wav
```

Or, if you need to feed it via stdin:

```bash
redsea -f - < input.wav
```

You can check yourself whether a file has a WAV (RIFF) header, by using `xxd file.wav | head -n 1`:

```
xxd file.wav|head -n 1

00000000: 5249 4646 2400 0f00 5741 5645 666d 7420  RIFF$...WAVEfmt 
```

If you accidentally feed redsea some PCM data by using `-f`, this will easily get detected as a mistake and redsea won't start.

## Other formats

Using the `-f` option, it's possible to provide MPX waveforms in many different formats, like AU or FLAC (for very efficient compression). Some of these may also contain PCM, so similar problems are possible. See [formats.html](https://libsndfile.github.io/libsndfile/formats.html) in the libsndfile project.