* The rx timestamps (`-t` option) refer to the time when the last bit of the group ended, like in the RDS standard.
* With live data, it refers to the time this bit was actually read in to the program. An effort is made to compensate for buffer delays (internal to redsea) when decoding live MPX.
* If there are large buffers between the radio and redsea, these cannot be compensated for, and the timestamp will lag behind.
* The time format is normal C `strftime` but an `%f` character can be used to insert hundredths of seconds: `%H:%M:%S.%f` becomes `12:34:56.78`.
* It takes about 0.09 seconds to transmit one group. That's why the transmitter time in 4A groups is only specified to be accurate to 0.1s.