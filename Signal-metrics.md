The `--metrics` option enables a couple of signal quality measurements that will be printed in every output group (JSON or hex).

## EVM

EVM (error vector magnitude) is a sensitive channel quality metric. Given as a percentage, it essentially measures how well the 'ones' and 'zeros' can be told apart, and depends on noise and interference level on the channel. Lower is better.

Typically, EVM values below 50 % should give you a clean reception. Locally generated "perfect" signals may go down to 1–3 %.

The reported value is the mean EVM over all symbols (bits) of one group. We measure it not from the BPSK symbol but from the biphase symbol. This implementation of EVM can sometimes go above 100 %, for very bad channels.

## BLER

BLER (block error rate) measures the percentage of erroneous blocks. The number of errors _in_ each block is not counted. Lower is better; 0 % is normal for a good channel.

Unlike EVM, BLER is averaged over the last second.

If BLER is higher than zero, redsea will use [forward error correction](https://github.com/windytan/redsea/wiki/Error-detection-and-correction) to cancel the bit errors, if at all possible. So you may still see completely error-free output.

Note that the error detection in RDS doesn't allow us to calculate the BER, or _bit error rate_. BLER is a more coarse measurement, on the block level.