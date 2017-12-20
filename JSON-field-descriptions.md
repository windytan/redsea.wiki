A list of RDS features decoded by redsea.

## Basic info

| Name               | Type          | Description  |
|:------------------ |:------------- |:----- |
| `alt_kilohertz`      | array of integers | Alternative frequencies for this program, often including the current carrier frequency. |
| `bler`               | integer       | Block error rate, or the percentage of blocks that had errors before error correction. Averaged over the last 12 groups. For hex input, this is the percentage of missing blocks. |
| `callsign`           | string        | (USA/RBDS only) The station's call sign letters, back-calculated from the PI code. |
| `callsign_uncertain` | string        | (USA/RBDS only) Call sign letters that may be incorrect due to incompatibility with RDS-TMC. |
| `clock_time`         | string        | Date and time at the transmitter, formatted to RFC 3339. |
| `country`            | string        | ISO 3166-1 country code for this program. |
| `group`              | string        | Group type for this group. |
| `has_linkage`        | boolean       | |
| `in_house_data`      | array of uint16_t | The contents of these bits are defined by the operator. |
| `is_music`           | boolean       | Music/speech flag; true if music is currently playing. |
| `language`           | string        | Language of this program, in English. |
| `partial_ps`         | string        | When `--show-partial` is specified, the value of the internal Program Service name variable is printed every 0A group. |
| `partial_radiotext`  | string        | When `--show-partial` is specified, the value of the internal RadioText variable is printed on every 2A group. |
| `pi`                 | string        | The station's 16-bit Program Identification code as a hexadecimal number ("0x12AB"). |
| `prog_type`          | string        | Type of programming running at the moment on this station. |
| `ps`                 | string        | Program Service name; an 8-character identifier for this station. |
| `rx_time`            | string        | Time at decoder when `--timestamp` is specified. |
| `radiotext`          | string        | A RadioText message of up to 64 characters. |
| `ta`                 | boolean       | Traffic Announcement flag. If this and `tp` are both true, a traffic announcement is currently being broadcast on this program. If only `ta` is true, this program specifies a traffic information frequency via EON. | 
| `tp`                 | boolean       | Traffic Program flag - true if this station broadcasts traffic announcements. |

## ODA info

These will be under the `open_data_app` object.

| Name               | Type          | Description  |
|:------------------ |:------------- |:----- |
| `oda_group`      | string | The group type that carries this Open Data Application. |
| `app_name`      | string | A human-readable name for this Open Data Application. |
| `message`      | array of uint16_t | Application-specific data. |

## RadioText Plus

RadioText+ (`radiotext_plus`) is broadcast by some stations to tag substrings of RadioText, like artist names and song titles.

| Name               | Type          | Description  |
|:------------------ |:------------- |:----- |
| `item_running`      | boolean | True if the item this RT+ is referring to is currently running. |
| `item_toggle`      | integer | Alternates between 0 and 1 to indicate that the item changed. |
| `tags`      | array of objects | One or more substrings tagged with content-types (see below). |

`tags` is an array of objects like so:

| Name               | Type          | Description  |
|:------------------ |:------------- |:----- |
| `content-type`      | string | One of many available RT+ content-types for this substring, such as `programme.homepage`, `item.composer`, or `info.news`. |
| `data`      | string | RadioText content tagged with the content-type. |

## TMC

Some stations broadcast traffic messages via TMC. An appropriate location database is required to make sense of the location codes. Additionally, the location codes may be encrypted.

### `system_info`

| Name               | Type          | Description  |
|:------------------ |:------------- |:----- |
| `activity_time`    | integer | (TMC enchanced mode) Position of the start of the activity/window sequence, referenced from the minute's edge, in seconds. |
| `delay_time`       | integer | (TMC enchanced mode) The time in a time slot during which 8A groups may be transmitted (seconds). |
| `encryption_id`    | integer | Encryption ID, when the service is encrypted. |
| `gap`              | integer | Number of groups between successive 8A groups; for battery saving purposes. |
| `is_encrypted`     | boolean | Location information of messages is encrypted. |
| `is_on_alt_freq`   | boolean | Alternative frequencies carry TMC. |
| `scope`            | array of string | One or more of inter-road, national, regional, urban. |
| `service_id`       | integer | Identifies this TMC service. |
| `window_time`      | integer | (TMC enchanced mode) The time in a time slot during which transmission of 8A groups is suspended (seconds). |

### `message`

| Name               | Type          | Description  |
|:------------------ |:------------- |:----- |
| `coordinates`    | array of objects | List of coordinate pairs along the affected route. A coordinate pair has a North latitude (`lat`) and East longitude (`lon`) as floating-point numbers. (requires location database) |
| `description`    | string | Human-readable description of the event. |
| `direction`      | string | Whether this event affects only one direction (`single` or `both`). |
| `encrypted_location`      | uint16_t | Location code in its encrypted form. |
| `event_codes`      | array of integers | List of event codes, or references to the event code list. |
| `extent`      | string | The event affects this many points from the point location. This is represented as a string to allow for negative-direction zero-extent events (`-0`). |
| `location`      | integer | Location code, or reference to the location database. |
| `road_number`   | string | Human-readable road number for the event (requires location database). |
| `span_from`   | string | Human-readable starting point for the event, for instance an intersection on a highway (requires location database). |
| `span_to`   | string | Human-readable end point for the event, for instance an intersection on a highway (requires location database). |
| `update_class`   | integer | Message replaces previous messages of this class. |
| `urgency`   | integer | Message urgency (0-2): normal/urgent/extremely urgent. |
