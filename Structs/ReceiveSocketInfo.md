# Receive Socket Info

Contains information for setting up a receive socket.

```cpp
struct FReceiveSocketInfo
```

[Back to Top](#receive-socket-info)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FString](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/StringHandling/FString/)|[IpAddress](#ipaddress)|The IP Address to receive UDP packets from. An IP Address of 0.0.0.0 listens to all connection on the specified port. If Multicast is enabled, the IP Address should represent the Multicast Address. The valid Multicast Address range is 224.0.0.1 to 239.255.255.255.|
|int32|[Port](#port)|The Port to receive UDP packets from. Valid Port ranges are from 1024 to 65535.|
|[FReceiveSocketSettings](#./ReceiveSocketSettings)|[SocketSettings](#socketsettings)|The receive socket settings for this receive socket.|

[Back to Top](#receive-socket-info)

---

## Details

### IpAddress

```cpp
FString IpAddress
```

The IP Address to receive UDP packets from. An IP Address of 0.0.0.0 listens to all connection on the specified port. If Multicast is enabled, the IP Address should represent the Multicast Address. The valid Multicast Address range is 224.0.0.1 to 239.255.255.255.

Category: `GRILL DIS|Game Manager|Structs`

[Back to Top](#receive-socket-info)

---

### Port

```cpp
int32 Port
```

The Port to receive UDP packets from. Valid Port ranges are from 1024 to 65535.

Category: `GRILL DIS|Game Manager|Structs`

Range: [1024, 65535]

[Back to Top](#receive-socket-info)

---

### SocketSettings

```cpp
FReceiveSocketSettings SocketSettings
```

The receive socket settings for this receive socket.

Category: `GRILL DIS|Game Manager|Structs`

[Back to Top](#receive-socket-info)

---