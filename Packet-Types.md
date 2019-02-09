**Advised Radio Settings**

LoRa Sync Word: 0x73

| Modulation Setting | Value | 
| ------------------ | ----- |
| Bandwidth          | 125KHz |
| Spreading Factor   | 9 |
| Coding Rate        | 7 |
| Preamble Length    | 8 |

**Packet Structure**

| Version | Len | Src  | Dest | Repeater | Counter | TTL | Options | Type | Data | CRC | 
| ------- | ------ | ------  | ----------- | ------------ | -------------- | --- | ------- | ---- | ------- | --- |
| 1 | | 1 | 12 |  12 | 12 | 1 | 1 | 1 | 1 | 0-211 | 2 |

