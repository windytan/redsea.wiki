While developing a solution to [an issue](https://github.com/windytan/redsea/issues/77) it has turned out that there are a lot of different implementations of RadioText, not all of which strictly follow the RDS standard.

Below some statistic and research about those implementations based on 455 recorded stations from around the world from [walczakp/rds-spy-logs](https://github.com/walczakp/rds-spy-logs). Hopefully this research will lead to more robust RadioText reception!

## Group 2A vs. Group 2B
According to the standard, RadioText can be sent either in type 2A or 2B groups. 2A supports a maximum message length of 64 characters; 2B only supports 32-character messages.

In the sample data, there are:
* 122,968 occurrences of 2A from 308 stations
* 14 occurrences of 2B from 9 stations

It's pretty safe to say that in practice, RadioText is only transmitted in 2A groups.

## String termination

The end of a RadioText string can be signaled with the `0x0D` character. But many stations opt to pad the message up to 64 characters with blank spaces instead. Some use neither.

I have found at least three main methods of conveying the string length that are used in the wild. Out of the 308 stations that transmit RadioText,
* Method 1: 94 stations make use of the end-of-string character.
* Method 2: 204 stations pad their messages to 64 characters at least once, not using any end characters.
* Method 3: Several (how many?) stations end their strings somewhere before 64 characters and use no string terminator.

## Resistant to redsea

There are ~80 files in `rds-spy-logs` (out of 392 that carry 2A) where redsea will not output a radiotext message. 39 of these have a block error rate of less than 20 %. Here's a summary of those.

The main problems encountered are:
* The recorded log is too short to capture a 64-character message.
* The block error rate is too high (noisy reception).
* The station is not transmitting RadioText but a bit flip causes a spurious 2A detection.
* The transmitter is sending a 64-character message padded with spaces, even though it could use the string terminator to send a shorter message. Shorter messages are more resistant to noise.
* The transmitter unnecessarily clears the buffer at the start of every repeat using the A/B flag, even though the message stays the same. This prevents accumulating the message over several repeats, to counter noise.
* The transmitter clears the buffer after every transmitted group, preventing reconstruction of the string. This is clearly erroneous operation.
* Redsea is unable to decode any characters from an error-free 2A group. This could be a bug in Redsea and needs to be investigated.

| File | BLER | Main problem |
| ---- | ---- | ------------ |
| 🇨🇦/[C5EF](https://github.com/walczakp/rds-spy-logs/blob/master/Canada/C5EF%20-%202019-05-05%2009-29-53.spy) | 1 | The message gets cleared mid-transmission. Possibly by A/B change? |
| 🇨🇿/[232E](https://github.com/walczakp/rds-spy-logs/blob/master/Czech%20Republic/232E%20-%202019-05-04%2016-00-06.spy) | 16 | BLER might be too high. |
| 🇨🇿/[2491](https://github.com/walczakp/rds-spy-logs/blob/master/Czech%20Republic/2491_-_2020-08-21_18-04-59.spy) | 1 | The message gets cleared after each *group*. |
| 🇨🇿/[280A](https://github.com/walczakp/rds-spy-logs/blob/master/Czech%20Republic/280A%20-%202019-05-04%2016-26-42.spy) | 18 |  |
| 🇩🇰/[6699](https://github.com/walczakp/rds-spy-logs/blob/master/Denmark/6699%20-%202019-05-04%2018-23-59.spy) | 7 | 64-character message that gets A/B cleared after each repeat. |
| 🇫🇷/[F212](https://github.com/walczakp/rds-spy-logs/blob/master/France/F212%20-%202019-05-04%2002-34-04.spy) | 7 |  |
| 🇫🇷/[F212](https://github.com/walczakp/rds-spy-logs/blob/master/France/F212%20-%202019-05-04%2016-57-15.spy) | 4 |  |
| 🇫🇷/[F216](https://github.com/walczakp/rds-spy-logs/blob/master/France/F216%20-%202019-05-04%2002-22-26.spy) | 1 | Log is too short. But there are also a few non-decoding 2A groups. |
| 🇫🇷/[F216](https://github.com/walczakp/rds-spy-logs/blob/master/France/F216_-_2020-08-21_16-19-16.spy) | 0 | Spurious 2A groups. |
| 🇫🇷/[F219](https://github.com/walczakp/rds-spy-logs/blob/master/France/F219%20-%202019-05-04%2002-26-57.spy) | 6 |  |
| 🇫🇷/[F220](https://github.com/walczakp/rds-spy-logs/blob/master/France/F220%20-%202019-05-04%2002-31-28.spy) | 17 |  |
| 🇫🇷/[F225](https://github.com/walczakp/rds-spy-logs/blob/master/France/F225%20-%202019-05-04%2002-23-23.spy) | 1 |  |
| 🇫🇷/[F22A](https://github.com/walczakp/rds-spy-logs/blob/master/France/F22A%20-%202019-05-04%2002-30-44.spy) | 1 |  |
| 🇫🇷/[FE59](https://github.com/walczakp/rds-spy-logs/blob/master/France/FE59_-_2020-08-21_16-06-14.spy) | 0 | Spurious 2A. |
| 🇩🇪/[D315](https://github.com/walczakp/rds-spy-logs/blob/master/Germany/D315%20-%202019-05-04%2015-40-21.spy) | 17 |  |
| 🇩🇪/[D383](https://github.com/walczakp/rds-spy-logs/blob/master/Germany/D383%20-%202019-05-05%2009-44-30.spy) | 18 |  |
| 🇩🇪/[D3A3](https://github.com/walczakp/rds-spy-logs/blob/master/Germany/D3A3%20-%202019-05-04%2020-15-21.spy) | 12 |  |
| 🇩🇪/[DA04](https://github.com/walczakp/rds-spy-logs/blob/master/Germany/DA04%20-%202019-05-04%2020-05-35.spy) | 18 |  |
| 🇮🇹/[5202](https://github.com/walczakp/rds-spy-logs/blob/master/Italy/5202%20-%202019-05-04%2022-04-35.spy) | 14 |  |
| 🇮🇹/[5208](https://github.com/walczakp/rds-spy-logs/blob/master/Italy/5208%20-%202019-05-04%2022-13-09.spy) | 17 |  |
| 🇮🇹/[5241](https://github.com/walczakp/rds-spy-logs/blob/master/Italy/5241%20-%202019-05-04%2022-27-52.spy) | 16 |  |
| 🇮🇹/[5244](https://github.com/walczakp/rds-spy-logs/blob/master/Italy/5244%20-%202019-05-04%2022-09-44.spy) | 18 |  |
| 🇮🇹/[5249](https://github.com/walczakp/rds-spy-logs/blob/master/Italy/5249%20-%202019-05-04%2022-28-49.spy) | 1 | Non-zero error rate with long message. |
| 🇳🇱/[8531](https://github.com/walczakp/rds-spy-logs/blob/master/Netherlands/8531%20-%202019-05-05%2010-01-10.spy) | 18 |  |
| 🇳🇱/[8563](https://github.com/walczakp/rds-spy-logs/blob/master/Netherlands/8563%20-%202019-05-05%2010-10-06.spy) | 17 |  |
| 🇳🇱/[94FF](https://github.com/walczakp/rds-spy-logs/blob/master/Netherlands/94FF%20-%202019-05-05%2010-08-29.spy) | 5 |  |
| 🇵🇱/[3566](https://github.com/walczakp/rds-spy-logs/blob/master/Poland/3566%20-%202015-09-10%2023-54-31%20PL%20LODZ%20NIEPOKALANOW.rds) | 17 |  |
| 🇵🇱/[3ABC](https://github.com/walczakp/rds-spy-logs/blob/master/Poland/3ABC%20-%202019-05-04%2022-40-07.spy) | 11 |  |
| 🇷🇴/[E019](https://github.com/walczakp/rds-spy-logs/blob/master/Romania/E019%20-%202019-05-04%2002-38-16.spy) | 19 |  |
| 🇷🇴/[E029](https://github.com/walczakp/rds-spy-logs/blob/master/Romania/E029_-_2021-07-28_21-19-00.spy) | 0 | 2A groups are transmitted but no text content, why? |
| 🇷🇴/[E132](https://github.com/walczakp/rds-spy-logs/blob/master/Romania/E132_-_2021-07-28_20-56-59.spy) | 0 | Spurious 2A groups. |
| 🇷🇴/[EE01](https://github.com/walczakp/rds-spy-logs/blob/master/Romania/EE01_-_2021-07-28_21-21-36.spy) | 0 | The log is not long enough to capture a full 64-character repeat. |
| 🇷🇴/[EE02](https://github.com/walczakp/rds-spy-logs/blob/master/Romania/EE02_-_2021-07-28_21-08-22.spy) | 0 | Log is too short + non-decoding 2A groups. |
| 🇷🇺/[7848](https://github.com/walczakp/rds-spy-logs/blob/master/Russia/7848%20-%202019-05-04%2001-26-57.spy) | 7 |  |
| 🇷🇺/[7AA1](https://github.com/walczakp/rds-spy-logs/blob/master/Russia/7AA1%20-%202019-05-04%2001-27-45.spy) | 5 |  |
| 🇸🇪/[E220](https://github.com/walczakp/rds-spy-logs/blob/master/Sweden/E220%20-%202019-05-04%2002-42-16.spy) | 6 |  |
| 🇨🇭/[4F14](https://github.com/walczakp/rds-spy-logs/blob/master/Switzerland/4F14%20-%202019-05-04%2020-01-06.spy) | 0 | Message cleared after every *group*. |
| 🇨🇭/[4F15](https://github.com/walczakp/rds-spy-logs/blob/master/Switzerland/4F15%20-%202019-05-04%2019-54-12.spy) | 4 |  |
| 🇺🇸/[7A44](https://github.com/walczakp/rds-spy-logs/blob/master/USA/7A44%20-%202019-05-04%2021-49-21.spy) | 9 | High error rate with long message. |