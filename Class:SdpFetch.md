This class `SdpFetch` is for fetch raw SDP(Session Description Protocol) [RFC 4566](https://datatracker.ietf.org/doc/html/rfc4566) data. 

Using SAP（Session Announcement Protocol）[RFC 2974](https://datatracker.ietf.org/doc/html/rfc2974)

```C++
# SAP announcements MUST be sent on port 9875 and SHOULD be sent with
# an IP time-to-live of 255...

port 9875
```


***
# Testing

according to [RFC 2974](https://datatracker.ietf.org/doc/html/rfc2974)

```console
    0                   1                   2                   3
    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   | V=1 |A|R|T|E|C|   auth len    |         msg id hash           |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                                                               |
   :                originating source (32 or 128 bits)            :
   :                                                               :
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                    optional authentication data               |
   :                              ....                             :
   *-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*
   |                      optional payload type                    |
   +                                         +-+- - - - - - - - - -+
   |                                         |0|                   |
   + - - - - - - - - - - - - - - - - - - - - +-+                   |
   |                                                               |
   :                            payload                            :
   |                                                               |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

                     Figure 1: Packet format
```



## SAP Announcement v1 pkg

1. use code below to analyse raw udp package content
```C++
qDebug() << tr("SAP datagram: ");
qDebug() << sdpRaw;

qDebug() << tr("SAP header: ");
for (int i = 0; i < 8; ++i)
{
      qDebug().noquote() << QString("%1 ").arg(static_cast<quint8>(datagram[i]), 8, 2, QChar('0'));
}
```

2. get console 
```console
"SAP datagram: "
" \x00\x00\xAD\xC0\xA8\n\x11""application/sdp\x00v=0\r\no=- 1 2871560083 IN IP4 192.168.10.17\r\ns=BD12_stream_1\r\nt=0 0\r\nm=audio 5004 RTP/AVP 98\r\ni=Stream 1\r\nc=IN IP4 239.69.12.1/128\r\na=source-filter: incl IN IP4 239.69.12.1 192.168.10.17\r\na=rtpmap:98 L24/48000/8\r\na=sync-time:0\r\na=clock-domain:PTPv2 0\r\na=framecount:7\r\na=recvonly\r\na=mediaclk:direct=0\r\na=ts-refclk:ptp=IEEE1588-2008:A0-BB-3E-FF-FE-20-13-B8:0\r\na=ptime:0.14\r\na=maxptime:0.14\r\n"
"SAP header: "
00100000 
00000000 
00000000 
10101101 
11000000 
10101000 
00001010 
00010001 
```

3. compare with wireshark

![image](https://github.com/YANG-Mingcong/test_sdp_catch/assets/49844552/3531c29c-f6ec-45d9-aa1d-31bea3b2e11c)




## SAP Deletion v1 pkg

1. use code below to analyse raw udp package content
```C++
qDebug() << tr("SAP datagram: ");
qDebug() << sdpRaw;

qDebug() << tr("SAP header: ");
for (int i = 0; i < 8; ++i)
{
      qDebug().noquote() << QString("%1 ").arg(static_cast<quint8>(datagram[i]), 8, 2, QChar('0'));
}
```

2. get console 
```console
"SAP datagram: "
"$\x00\x00\xAD\xC0\xA8\n\x11""application/sdp\x00v=0\r\no=- 1 2871560083 IN IP4 192.168.10.17\r\ns=BD12_stream_1\r\nt=0 0\r\nm=audio 5004 RTP/AVP 98\r\ni=Stream 1\r\nc=IN IP4 239.69.12.1/128\r\na=source-filter: incl IN IP4 239.69.12.1 192.168.10.17\r\na=rtpmap:98 L24/48000/8\r\na=sync-time:0\r\na=clock-domain:PTPv2 0\r\na=framecount:7\r\na=recvonly\r\na=mediaclk:direct=0\r\na=ts-refclk:ptp=IEEE1588-2008:A0-BB-3E-FF-FE-20-13-B8:0\r\na=ptime:0.14\r\na=maxptime:0.14\r\n"
"SAP header: "
00100100 
00000000 
00000000 
10101101 
11000000 
10101000 
00001010 
00010001 
```

3. compare with wireshark

![image](https://github.com/YANG-Mingcong/test_sdp_catch/assets/49844552/4b066ed5-d8c8-49cb-bd84-f7c222e33da9)









***

# Warning !

Not support authentication header


