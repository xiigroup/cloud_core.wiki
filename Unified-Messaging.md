# Welcome to the messaging wiki!

Definition of payload values needed to send different type of messages.

| Key           | SMS  | Whatsapp  | Messenger  | Options                                                     |
|---------------|------|-----------|------------|-------------------------------------------------------------|
| `endpoint`    | Yes  | Yes       | N/A        | sms, whatsapp                                               |
| `action`      | Yes  | Yes       | N/A        | send                                                        |
| `repliable`   | Yes  | N/A       | N/A        | true, false                                                 |
| `type`        | Yes  | Yes       | N/A        | text, image, audio, video, document, list, buttons, location          |
| `button[int]` | N/A  | No        | N/A        | Required if type is set to buttons                          |
| `list[Str]`   | N/A  | No        | N/A        | Required if type is set to list                             |
| `latitude`    | N/A  | Yes       | N/A        | Required if type is set to location                         |
| `longitude`   | N/A  | Yes       | N/A        | Required if type is set to location                         |
| `nid`         | Yes  | Yes       | N/A        | Number ID, Found From provider                              |
| `to`          | Yes  | Yes       | N/A        | Recepient number (e.g. 27712345678).                        |
| `from`        | Yes  | Yes       | N/A        | Recepient number (e.g. 27712345678).                        |
| `name`        | Yes  | Yes       | N/A        | Recepient name, (e.g. John Man).                            |
| `body`        | Yes  | Yes       | N/A        | Message contents, Max char is 140 for sms.                  |
| `link`        | N/A  | No        | N/A        | Required if type is set to image, audio, video or document. |