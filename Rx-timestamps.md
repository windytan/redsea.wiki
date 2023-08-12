Using the option `-t` it's possible to timestamp every JSON line up to the precision of 0.01 seconds. The time format is normal C `strftime` but an `%f` character can be used to insert hundredths of seconds: `-t %H:%M:%S.%f` gives `12:34:56.78`.

The time refers to the moment that the end of the last bit of the group was received. This is the same convention that's used in transmitter timestamps in group 4A, to make these comparable. An effort is made to compensate for buffer delays (internal to redsea) when decoding live MPX, so it should refer to the moment the bit was actually read in.

Note that it takes about 0.09 seconds to transmit one group. By specification, 4A groups are only accurate up to 0.1 seconds.

If there are large buffers between the radio and redsea, these cannot be compensated for, and the timestamp will lag behind.

