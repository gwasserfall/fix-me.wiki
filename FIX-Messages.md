# FIX Protocol Used v 4.4

Delimiter : ascii <1 soh> (Start of Heading) non-printable character is used as the delimiter for all messages.


## Creating a message in Java 11

Timestamp : Field id :: 52


``` java
This is code?
```


import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyyMMdd-HH:mm:ss.SSS"))



## Heartbeat

The '^' character is used to represent SOH character.

`8=FIX.4.2^9=58^35=0^49=BuySide^56=SellSide^34=4^52=20190605-12:19:52.060^10=165^`
