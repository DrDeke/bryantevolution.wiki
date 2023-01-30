The following are my interpretations of messages I've seen on the RS485 bus that weren't already listed at [https://github.com/nebulous/infinitude/wiki/Infinity---interpreting-data](https://github.com/nebulous/infinitude/wiki/Infinity---interpreting-data)

  | Register | My Name  | Device Type | Fields | Notes |
  | ----- | ------------ | ----------- | ------ | ----- |
  | 0306  | AirHandler06   |  airhandler | uint8 unknown; uint16 blower_rpm; 3x uint8 unknown; uint8 gas_valve_status; 3x uint8 unknown | On my Bryant 987M, gas_valve_status appears to be 0xE6 when the gas valve is on, and 0xC8 when the gas valve is off
  | test  | test           | test        | test | test