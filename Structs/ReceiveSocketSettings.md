# Receive Socket Settings

Settings that all UDP Receive Sockets should contain.

```cpp
struct FReceiveSocketSettings
```

[Back to Top](#receive-socket-settings)

---

## Members

|Type|Name|Description|
|---:|---|---|
|bool|[AllowLoopback](#allow-loopback)|Whether or not this receive socket should receive traffic loopback.|
|int32|[BufferSize](#buffer-size)|The byte size of the buffer for this receive socket.|
|bool|[ReceiveDataOnGameThread](#receive-data-on-game-thread)| Whether we should process our data on the gamethread or the UDP thread.|
|[FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/)|[SocketDescription](#socket-description)|The description of this receive socket.|
|bool|[UseMulticast](#use-multicast)|Whether or not this receive socket will be utilizing multicast.|

[Back to Top](#receive-socket-settings)

---

## Constructors

|Access|Name|Description|
|---:|---|---|
||[FReceiveSocketSettings](#freceivesocketsettings)()|Default constructor|

[Back to Top](#receive-socket-settings)

---

## Details

### Allow Loopback

```cpp
bool bAllowLoopback
```

Category: `GRILL DIS|UDP Subsystem|Structs`

Set to true to process packets sent by the local machine.

[Back to Top](#receive-socket-settings)

---

### Buffer Size

```cpp
int32 BufferSize
```

Category: `GRILL DIS|UDP Subsystem|Structs`

Byte size the buffer of the socket should have. Defaults to roughly 2MB.

[Back to Top](#receive-socket-settings)

---

### Receive Data On Game Thread

```cpp
bool bReceiveDataOnGameThread
```

Category: `GRILL DIS|UDP Subsystem|Structs`

Whether we should process our data on the gamethread or the UDP thread.

[Back to Top](#receive-socket-settings)

---

### Socket Description

```cpp
FString SocketDescription
```

Category: `GRILL DIS|UDP Subsystem|Structs`

Friendly description of what this socket is to be used for.

[Back to Top](#receive-socket-settings)

---

### Use Multicast

```cpp
bool bUseMulticast
```

Category: `GRILL DIS|UDP Subsystem|Structs`

Whether or not multicast should be used with this receive socket.

[Back to Top](#receive-socket-settings)

---

### FReceiveSocketSettings

```cpp
FReceiveSocketSettings()
```

Default constructor.

[Back to Top](#receive-socket-settings)

---
