# Send Socket Settings

Settings that all UDP Send Sockets should contain.

```cpp
struct FSendSocketSettings
```

[Back to Top](#send-socket-settings)

---

## Members

|Type|Name|Description|
|---:|---|---|
|int32|[BufferSize](#buffer-size)|The byte size of the buffer for this send socket.|
|uint8|[MulticastTtl](#multicast-ttl)|The time to live for packets emitted via multicast.|
|[EConnectionType](../Enums/ConnectionType)|[SendSocketConnectionType](#send-socket-connection-type)|Connection type to use for this send socket.|
|[FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/)|[SocketDescription](#socket-description)|The description of this send socket.|

[Back to Top](#send-socket-settings)

---

## Constructors

|Access|Name|Description|
|---:|---|---|
||[FSendSocketSettings](#fsendsocketsettings)()|Default constructor|

[Back to Top](#send-socket-settings)

---

### Buffer Size

```cpp
int32 BufferSize
```

Category: `GRILL DIS|UDP Subsystem|Structs`

Byte size the buffer of the socket should have. Defaults to roughly 2MB.

[Back to Top](#send-socket-settings)

---

### Multicast Ttl

```cpp
uint8 MulticastTtl
```

Category: `GRILL DIS|UDP Subsystem|Structs`

The time to live for packets emitted via multicast.

---

### Send Socket Connection Type

```cpp
EConnectionType SendSocketConnectionType
```

Category: `GRILL DIS|UDP Subsystem|Structs`

Connection type to use for this send socket.

[Back to Top](#send-socket-settings)

---

### Socket Description

```cpp
FString SocketDescription
```

Category: `GRILL DIS|UDP Subsystem|Structs`

Friendly description of what this socket is to be used for.

[Back to Top](#send-socket-settings)

---

### FSendSocketSettings

```cpp
FSendSocketSettings()
```

Default constructor.

[Back to Top](#send-socket-settings)

---
