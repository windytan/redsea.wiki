| short    |      long      |  argument | description |
|----------|----------------|-----------|-------------|
| -b       | --input-bits   |           | Decode an unsynchronized ASCII bit stream (011010110...) from standard input. All characters but '0' and '1' are ignored. |
| -c       | --channels     | number    | Number of channels in the raw input signal if more than 1. Channels are interleaved streams of samples that are demodulated independently. |
| -e       | --feed-through |           | Echo the input signal to stdout and print decoded groups to stderr. |
| -E       | --bler         |           | Display the average block error rate, or the percentage of blocks that had errors before error correction. Averaged over the last 12 groups. For hex input, this is the percentage of missing blocks. |
| -f       | --file         | file name | Use an audio file as MPX input. All formats readable by libsndfile should work. |
| -h       | --input-hex    |           | The input is in the RDS Spy hex format. |
| -l       | --loctable     | directory | Load a TMC location table from a directory in TMC Exchange format. This option can be specified multiple times to load several location tables. |
| -p       | --show-partial |           | Under noisy conditions, redsea may not be able to fully receive all information. Multi-group data such as PS names, RadioText, and alternative frequencies are especially vulnerable. This option makes it display them even if not fully received, as partial_{ps,radiotext,alt_kilohertz}. |
| -r       | --samplerate   | number    | Set stdin sample frequency in Hz. Will resample (slow) if this differs from 171000 Hz. |
| -t       | --timestamp    | format string | Add time of decoding to JSON groups; see `man strftime` for formatting options (or try "%c"). |
| -u       | --rbds         |           | RBDS mode; use North American program type names and "back-calculate" the station's call sign from its PI code. Note that this calculation gives an incorrect call sign for most stations that transmit TMC; and that the calculation does not make sense outside North America. |
| -v       | --version      |           | Print version string and exit.
| -x       | --output-hex   |           | Output hex groups in the RDS Spy format, suppressing JSON output.|