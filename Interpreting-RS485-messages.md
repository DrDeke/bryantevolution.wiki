The following are my interpretations of messages I've seen on the RS485 bus that weren't already listed at [https://github.com/nebulous/infinitude/wiki/Infinity---interpreting-data](https://github.com/nebulous/infinitude/wiki/Infinity---interpreting-data)

  | Register | My Name  | Device Type | Fields | Notes |
  | ----- | ------------ | ----------- | ------ | ----- |
  | 0306  | AirHandler06   |  airhandler | uint8 unknown; uint16 blower_rpm; 3x uint8 unknown; uint8 gas_valve_status; 3x uint8 unknown | test