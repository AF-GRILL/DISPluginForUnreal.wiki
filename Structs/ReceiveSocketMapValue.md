# Receive Socket Map Value

Contains info for UDP Receive sockets that have been set up and their associated UDP receivers.

```cpp
struct FReceiveSocketMapValue
```

[Back to Top](#receive-socket-map-value)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FSocket](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Sockets/FSocket/)*|[ReceiveSocket](#receive-socket)|The receive socket associated with this mapping value|
|[FUdpSocketReceiver](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Networking/Common/FUdpSocketReceiver/)*|[UDPReceiver](#udp-receiver)|The UDP socket receiver associated with this mapping value|

[Back to Top](#receive-socket-map-value)

---

## Constructors

|Access|Name|Description|
|---:|---|---|
||[FReceiveSocketMapValue](#freceivesocketmapvalue)()|Default constructor|
||[FReceiveSocketMapValue](#freceivesocketmapvalue-1)([FSocket](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Sockets/FSocket/)* NewReceiveSocket, [FUdpSocketReceiver](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Networking/Common/FUdpSocketReceiver/)* NewUdpReceiver)|Constructor taking in both the receive socket and UDP receiver|

## Functions

|Return|Name|Description|
|---:|---|---|
|bool|[CloseReceiveSocket](#closereceivesocket)()|Function that closes the receive socket specified by this struct|

[Back to Top](#receive-socket-map-value)

---

## Details

### Receive Socket

```cpp
FSocket* ReceiveSocket
```

The receive socket to be used alongside this struct mapping.

[Back to Top](#receive-socket-map-value)

---

### UDP Receiver

```cpp
FUdpSocketReceiver* UDPReceiver
```

The UDP socket receiver to be used alongside this struct mapping.

[Back to Top](#receive-socket-map-value)

---

### FReceiveSocketMapValue

```cpp
FReceiveSocketMapValue()
```

Default constructor. Initializes the receive socket and UDP receiver as null pointers.

[Back to Top](#receive-socket-map-value)

---

### FReceiveSocketMapValue

```cpp
FReceiveSocketMapValue
(
	FSocket* NewReceiveSocket, 
	FUdpSocketReceiver* NewUdpReceiver
)
```

Secondary constructor. Initializes the receive socket and UDP receiver with the given values.

|Parameter|Description|
|---|---|
|NewReceiveSocket|The pointer to the receive socket to use with this struct mapping.|
|NewUdpReceiver|The pointer to the UDP receiver to use with this struct mapping.|

[Back to Top](#receive-socket-map-value)

---

### CloseReceiveSocket

```cpp
bool CloseReceiveSocket()
```

Closes the receive socket and stops the associated UDP receiver.

|Returns|
|---|
|True if the socket and receiver were closed.|

[Back to Top](#receive-socket-map-value)

---
