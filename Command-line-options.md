# Input options
If no options are given, the input is assumed to come via stdin as raw 16-bit signed-integer PCM at 171 kHz. 

| short    |      long      |  argument | description |
|----------|----------------|-----------|-------------|
| -c       | --channels     | number    | Number of channels in the raw input signal if more than 1. Channels are interleaved streams of samples that are demodulated independently. |
| -f       | --file         | file name | Use an audio file as MPX input. All formats readable by libsndfile should work; the file will be resampled if necessary. |
| -i       | --input        | {bits, hex, mpx, tef} | Decode stdin as FORMAT (see [Input formats](https://github.com/windytan/redsea/wiki/Input-formats) for more info). |
| -r       | --samplerate   | number    | Set stdin sample frequency in Hz. Will use CPU effort to resample if this differs from 171000 Hz. |

# Output options
| short    |      long      |  argument | description |
|----------|----------------|-----------|-------------|
| -e       | --feed-through |           | Echo the input signal to stdout and print decoded groups to stderr. |
| -E       | --bler         |           | Display the average block error rate, or the percentage of blocks that had errors before error correction. Averaged over the last 12 groups. For hex input, this is the percentage of missing blocks. |
| -p       | --show-partial |           | Under noisy conditions, redsea may not be able to fully receive all information. Multi-group data such as PS names, RadioText, and alternative frequencies are especially vulnerable. This option makes it display them even if not fully received, as partial_{ps,radiotext,alt_kilohertz}. |
| -R       | --show-raw     |           | Show raw group data as hex in the JSON stream. |
| -t       | --timestamp    | format string | Add [time of decoding](https://github.com/windytan/redsea/wiki/Rx-timestamps) to JSON groups; see `man strftime` for formatting options (or try "%c"). |
| -u       | --rbds         |           | RBDS mode; use North American program type names and "back-calculate" the station's call sign from its PI code. Note that this calculation gives an incorrect call sign for most stations that transmit TMC; and that the calculation does not make sense outside North America. |
| -x       | --output-hex   |           | Output hex groups in the RDS Spy format, suppressing JSON output.|

# General
| short    |      long      |  argument | description |
|----------|----------------|-----------|-------------|
| -l       | --loctable     | directory | Load a TMC location table from a directory in TMC Exchange format. This option can be specified multiple times to load several location tables. |
| -v       | --version      |           | Print version string and exit.