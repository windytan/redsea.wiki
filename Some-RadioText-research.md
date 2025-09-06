While developing a solution to [an issue](https://github.com/windytan/redsea/issues/77) it has turned out that there are a lot of different implementations of RadioText, not all of which strictly follow the RDS standard.

Below some statistic and research about those implementations based on 455 recorded stations from around the world from [walczakp/rds-spy-logs](https://github.com/walczakp/rds-spy-logs). Hopefully this research will lead to more robust RadioText reception!

## Is Group 2B used at all?
According to the standard, RadioText can be sent either in type 2A or 2B groups. 2A supports a maximum message length of 64 characters; 2B only supports 32-character messages but could be more robust.

In the sample data, there are:
* 122,968 occurrences of 2A from 308 stations
* 14 occurrences of 2B from 9 stations

So it's almost entirely 2A. But at least Radio Krka in Slovenia is using 2B for RadioText. Interestingly, they set block 3 to all zeroes and don't repeat the PI code:

```
9423 2800 0000 5052
9423 2801 0000 494A
9423 2802 0000 4554
```

## The string length problem

Because Redsea is designed to only print "complete" messages it needs to know the intended length of strings. There's no reliable way to signal this in RDS. The maximum length of a RadioText string is 64 characters, but it can be cut shorter with a `0x0D` character. Many stations fill up the rest of the 64 characters with empty spaces. Some stations stop sending text when the string ends but don't put a `0x0D` character there.

I have found at least three main methods of conveying the string length that are used in the wild. Out of the 308 stations that transmit RadioText,
* Method A: 94 stations make use of the end-of-string character.
* Method B: 204 stations pad their messages to 64 characters at least once, not using any end characters.
* Method A+B hybrid: [Some stations](https://github.com/windytan/redsea/issues/118) use and end-of-string character but add a bunch of empty spaces after it.
* Method C: Several (how many?) stations end their strings somewhere before 64 characters and use no string terminator.

We can currently deal with methods A, B, and C, but not method A+B. Method C is the hardest one to detect, and it will cause some false positives; in noisy conditions, messages from stations using Method A and Method B can sometimes get cut short and be detected as Method C.

If you want to help develop support for the remaining RadioText method, there are already test cases written to get things started (that currently are allowed to fail); see [CONTRIBUTING.md](https://github.com/windytan/redsea/blob/master/CONTRIBUTING.md#how-to-build-and-run-the-tests).

## Stations evading redsea's decoding powers

There are ~80 files in `rds-spy-logs` (out of 392 that carry 2A) where redsea will not output a radiotext message, unless you specify `--show-partial`. But why? We can filter out the logs that have a high block error rate (BLER), say, more than 20 %; and those with only a couple of spurious 2A detections. After that we still have 37 logs that resist decoding.

The main problems encountered are:
* ⏱ The recorded log is too short to capture a 64-character message.
* 🌀 The block error rate is too high (noisy reception).
* ⚽️ The transmitter is padding the message to fill 64 characters, even though it could use the string terminator. A short, terminated message is less likely to get interrupted by noise.
* 🧹 The transmitter unnecessarily clears the buffer at the start of every repeat using the A/B flag, even though the message does not change. This prevents accumulating the message over several repeats, to counter noise.
* ❗️ The transmitter requests a buffer reset at unexpected times, even after every transmitted *group*, preventing reconstruction of the string. This is clearly erroneous operation.
* 👾 Redsea is unable to decode any characters from an error-free 2A group. This could be a bug in Redsea and needs to be investigated.
* 🦠 The log seems to contain highly random data.

| File | PS | BLER | Main problem |
| ---- | -- | ---- | ------------ |
| 🇨🇦/[C5EF](https://github.com/walczakp/rds-spy-logs/blob/master/Canada/C5EF%20-%202019-05-05%2009-29-53.spy) |   Club   | 1 | ❗️ |
| 🇨🇿/[232E](https://github.com/walczakp/rds-spy-logs/blob/master/Czech%20Republic/232E%20-%202019-05-04%2016-00-06.spy) | R-DVOJKA | 16 | 🌀 |
| 🇨🇿/[2491](https://github.com/walczakp/rds-spy-logs/blob/master/Czech%20Republic/2491_-_2020-08-21_18-04-59.spy) | JIHLAVA  | 1 | ❗️ |
| 🇨🇿/[280A](https://github.com/walczakp/rds-spy-logs/blob/master/Czech%20Republic/280A%20-%202019-05-04%2016-26-42.spy) | R-HK     | 18 |  |
| 🇩🇰/[6699](https://github.com/walczakp/rds-spy-logs/blob/master/Denmark/6699%20-%202019-05-04%2018-23-59.spy) |   GULD   | 7 | ⚽️ 🧹 |
| 🇫🇷/[F212](https://github.com/walczakp/rds-spy-logs/blob/master/France/F212%20-%202019-05-04%2002-34-04.spy) | song     | 7 |  |
| 🇫🇷/[F216](https://github.com/walczakp/rds-spy-logs/blob/master/France/F216%20-%202019-05-04%2002-22-26.spy) |  RMC     | 1 | ⏱ 👾 |
| 🇫🇷/[F216](https://github.com/walczakp/rds-spy-logs/blob/master/France/F216_-_2020-08-21_16-19-16.spy) |    RMC   | 0 | 🦠 |
| 🇫🇷/[F219](https://github.com/walczakp/rds-spy-logs/blob/master/France/F219%20-%202019-05-04%2002-26-57.spy) |  VIRGIN  | 6 |  |
| 🇫🇷/[F220](https://github.com/walczakp/rds-spy-logs/blob/master/France/F220%20-%202019-05-04%2002-31-28.spy) |   NRJ    | 17 |  |
| 🇫🇷/[F225](https://github.com/walczakp/rds-spy-logs/blob/master/France/F225%20-%202019-05-04%2002-23-23.spy) | M RADIO  | 1 |  |
| 🇫🇷/[F22A](https://github.com/walczakp/rds-spy-logs/blob/master/France/F22A%20-%202019-05-04%2002-30-44.spy) |   NOVA   | 1 |  |
| 🇩🇪/[D315](https://github.com/walczakp/rds-spy-logs/blob/master/Germany/D315%20-%202019-05-04%2015-40-21.spy) | B5 akt   | 17 |  |
| 🇩🇪/[D383](https://github.com/walczakp/rds-spy-logs/blob/master/Germany/D383%20-%202019-05-05%2009-44-30.spy) | NDR Kult | 18 |  |
| 🇩🇪/[D3A3](https://github.com/walczakp/rds-spy-logs/blob/master/Germany/D3A3%20-%202019-05-04%2020-15-21.spy) |   SWR3   | 12 |  |
| 🇩🇪/[DA04](https://github.com/walczakp/rds-spy-logs/blob/master/Germany/DA04%20-%202019-05-04%2020-05-35.spy) |   SWR3   | 18 |  |
| 🇮🇹/[5202](https://github.com/walczakp/rds-spy-logs/blob/master/Italy/5202%20-%202019-05-04%2022-04-35.spy) | *Radio2  | 14 |  |
| 🇮🇹/[5208](https://github.com/walczakp/rds-spy-logs/blob/master/Italy/5208%20-%202019-05-04%2022-13-09.spy) | DIM*SOFT | 17 |  |
| 🇮🇹/[5241](https://github.com/walczakp/rds-spy-logs/blob/master/Italy/5241%20-%202019-05-04%2022-27-52.spy) |  VIRGIN  | 16 |  |
| 🇮🇹/[5244](https://github.com/walczakp/rds-spy-logs/blob/master/Italy/5244%20-%202019-05-04%2022-09-44.spy) | SPORTIVA | 18 |  |
| 🇮🇹/[5249](https://github.com/walczakp/rds-spy-logs/blob/master/Italy/5249%20-%202019-05-04%2022-28-49.spy) | LifeGate | 1 | 🌀 ⚽️ |
| 🇳🇱/[8531](https://github.com/walczakp/rds-spy-logs/blob/master/Netherlands/8531%20-%202019-05-05%2010-01-10.spy) | CONTINU  | 18 |  |
| 🇳🇱/[8563](https://github.com/walczakp/rds-spy-logs/blob/master/Netherlands/8563%20-%202019-05-05%2010-10-06.spy) | JOYRADIO | 17 |  |
| 🇳🇱/[94FF](https://github.com/walczakp/rds-spy-logs/blob/master/Netherlands/94FF%20-%202019-05-05%2010-08-29.spy) |   LIVE   | 5 | 🌀 ⚽️ |
| 🇵🇱/[3566](https://github.com/walczakp/rds-spy-logs/blob/master/Poland/3566%20-%202015-09-10%2023-54-31%20PL%20LODZ%20NIEPOKALANOW.rds) | BLEKITNE | 17 |  |
| 🇵🇱/[3ABC](https://github.com/walczakp/rds-spy-logs/blob/master/Poland/3ABC%20-%202019-05-04%2022-40-07.spy) | Miedzy-  | 11 |  |
| 🇷🇴/[E019](https://github.com/walczakp/rds-spy-logs/blob/master/Romania/E019%20-%202019-05-04%2002-38-16.spy) | 89,5 FM  | 19 |  |
| 🇷🇴/[EE01](https://github.com/walczakp/rds-spy-logs/blob/master/Romania/EE01_-_2021-07-28_21-21-36.spy) | CULTURAL | 0 | ⏱ |
| 🇷🇴/[EE02](https://github.com/walczakp/rds-spy-logs/blob/master/Romania/EE02_-_2021-07-28_21-08-22.spy) | MUZICAL  | 0 | ⏱ 👾 |
| 🇸🇪/[E220](https://github.com/walczakp/rds-spy-logs/blob/master/Sweden/E220%20-%202019-05-04%2002-42-16.spy) |   NRJ    | 6 |  |
| 🇨🇭/[4F14](https://github.com/walczakp/rds-spy-logs/blob/master/Switzerland/4F14%20-%202019-05-04%2020-01-06.spy) | ZUERISEE | 0 | ❗️ |
| 🇨🇭/[4F15](https://github.com/walczakp/rds-spy-logs/blob/master/Switzerland/4F15%20-%202019-05-04%2019-54-12.spy) | RADIO 24 | 4 | ❗️ |
| 🇺🇸/[7A44](https://github.com/walczakp/rds-spy-logs/blob/master/USA/7A44%20-%202019-05-04%2021-49-21.spy) |  FROGGY  | 9 | 🌀 ⚽️ |