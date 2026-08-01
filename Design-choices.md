## Why redsea is different

Redsea is based around line-by-line output. For the most part, each received RDS packet ("group") triggers the printout of one JSON output line. We made the choice based on the [Unix philosophy](https://en.wikipedia.org/wiki/Unix_philosophy). This forced us to make some design choices that other RDS receivers didn't have to make.

Most RDS receivers have some kind of a real-time display that the user can see at all times. Users are not normally exposed to "groups". We only have lines in a terminal. Once a line has been printed (to a log file, serial console, etc.) it can't be updated any more, unlike an LCD display.

But RDS packets are short and can never fit even a single PS name. So we have to keep an internal state and, on each output line, show our current understanding of the "display" contents, so that it is useful to the user. And we still have to print, in real-time, the information that fits in a single packet (like PI code, etc.).

This leads to some unintuitive behavior.
1. By default, no text is shown until it has been "fully" received. But there is no universal RDS convention around when a text is "fully" received; here we had to make some guesses. ([Some RadioText research](Some-RadioText-research))
2. Some parts of the JSON line object are from the latest received group but many are concatenations of several groups. Some things like the PI code field even have additional protection against spurious errors. This can be confusing because each receive group (usually) triggers redsea to print a JSON object; user may believe all data is from this group.
3. We can't easily deviate from the line-per-group output, for instance, if we wanted to print general output like SNR measurements.