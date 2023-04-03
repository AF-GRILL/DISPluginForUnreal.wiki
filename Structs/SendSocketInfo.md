# Send Socket Info

Contains information for setting up a send socket.

```cpp
struct FSendSocketInfo
```

[Back to Top](#send-socket-info)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FString](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/StringHandling/FString/)|[IpAddress](#ipaddress)|The IP Address to send UDP packets to. If Multicast is enabled, the IP Address should represent the Multicast Address. The valid Multicast Address range is 224.0.0.1 to 239.255.255.255.|
|int32|[Port](#port)|The Port to send UDP packets to. Valid Port ranges are from 1024 to 65535.|
|[FSendSocketSettings](#./SendSocketSettings)|[SocketSettings](#socketsettings)|The send socket settings for this send socket.|

[Back to Top](#send-socket-info)

---

## Details

### IpAddress

```cpp
FString IpAddress
```

The IP Address to send UDP packets to. If Multicast is enabled, the IP Address should represent the Multicast Address. The valid Multicast Address range is 224.0.0.1 to 239.255.255.255.

Category: `GRILL DIS|Game Manager|Structs`

[Back to Top](#send-socket-info)

---

### Port

```cpp
int32 Port
```

The Port to send UDP packets to. Valid Port ranges are from 1024 to 65535.

Category: `GRILL DIS|Game Manager|Structs`

Range: [1024, 65535]

[Back to Top](#send-socket-info)

---

### SocketSettings

```cpp
FReceiveSocketSettings SocketSettings
```

The send socket settings for this send socket.

Category: `GRILL DIS|Game Manager|Structs`

[Back to Top](#send-socket-info)

---