# UDP Subsystem

A class to handle receiving and sending data via UDP sockets and triggers the appropriate events

```cpp
class UUDPSubsystem
  : public UGameInstanceSubsystem
```

## Includes

* [Sockets/Public/IPAddress.h](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Sockets/)
* [Common/UdpSocketBuilder.h](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Networking/Common/FUdpSocketBuilder/)
* [Common/UdpSocketReceiver.h](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Networking/Common/FUdpSocketReceiver/)
* [Common/UdpSocketSender.h](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Networking/Common/FUdpSocketSender/)
* [CoreMinimal.h](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* [Subsystems/GameInstanceSubsystem.h](https://docs.unrealengine.com/4.26/en-US/API/Runtime/Engine/Subsystems/UGameInstanceSubsystem/)

[Back to Top](#udp-subsystem)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Protected||[TMap](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TMap/)\<int32, [FReceiveSocketMapValue](../Structs/ReceiveSocketMapValue)\>|[AllReceiveSockets](#all-receive-sockets)|Map containing all opened receive sockets.|
|Protected||[TMap](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TMap/)\<int32, [FSocket*](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Sockets/FSocket/)\>|[AllSendSockets](#all-send-sockets)|Map containing all opened send sockets.|
|Private||[FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/)|[LocalIPAddress](#local-ip-address)|The IP address of the local machine|
|Protected||ISocketSubsystem*|[SocketSubsystem](#socket-subsystem)|The socket subsystem. Used to open new sockets and close existing sockets.|
|Private||int|[TotalReceiveSocketIterator](#total-receive-socket-iterator)|The count of how many receive sockets have been opened whether closed or not.|
|Private||int|[TotalSendSocketIterator](#total-send-socket-iterator)|The count of how many send sockets have been opened whether closed or not.|

[Back to Top](#udp-subsystem)

---

## Events

|Delegate Name|Event Name|Description|
|---|---|---|
|FUDPMessageSignature|[OnReceivedBytes](#on-received-bytes)(const [TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>& Bytes, const [FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/)& IPAddress)|Called after bytes are received by a bound UDP socket.|
|FUDPReceiveSocketStateSignature|[OnReceiveSocketClosed](#on-receive-socket-closed)(int32 ReceiveSocketID, [FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/) IpListeningOn, int32 PortListeningOn)|Called after a receive UDP socket has been closed.|
|FUDPReceiveSocketStateSignature|[OnReceiveSocketOpened](#on-receive-socket-opened)(int32 ReceiveSocketID, [FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/) IpListeningOn, int32 PortListeningOn)|Called after a new receive UDP socket is opened.|
|FUDPSendSocketStateSignature|[OnSendSocketClosed](#on-send-socket-closed)(int32 SendSocketID, [FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/) LocalIp, int32 LocalPort, [FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/) PeerIp, int32 PeerPort)|Called after a send UDP socket has been closed.|
|FUDPSendSocketStateSignature|[OnSendSocketOpened](#on-send-socket-opened)(int32 SendSocketID, [FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/) LocalIp, int32 LocalPort, [FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/) PeerIp, int32 PeerPort)|Called after a send UDP socket has been opened.|

[Back to Top](#udp-subsystem)

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public||bool|[AnyConnectedSockets](#any-connected-sockets)|Checks whether there are any connected receive or send sockets.|
|Public||bool|[CloseAllReceiveSockets](#close-all-receive-sockets)()|Closes all opened receive sockets.|
|Public||bool|[CloseAllSendSockets](#close-all-send-sockets)()|Closes all opened send sockets.|
|Public||bool|[CloseReceiveSocket](#close-receive-socket)(int32 ReceiveSocketIdToClose)|Closes the specified receive socket.|
|Public||bool|[CloseSendSocket](#close-receive-socket)(int32 SendSocketIdToClose)|Closes the specified send socket.|
|Public|virtual|bool|[Deinitialize](#deinitialize)()|Deinitialization of the subsystem.|
|Public||bool|[EmitBytes](#emit-bytes)(const [TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>& Bytes)|Sends bytes over all opened send sockets.|
|Public||[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<int32\>|[GetConnectedReceiveSocketIDs](#get-connected-receive-socket-ids)()|Gets the IDs of the connected receive sockets, if any.|
|Public||[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<int32\>|[GetConnectedSendSocketIDs](#get-connected-send-socket-ids)()|Gets the IDs of the connected send sockets, if any.|
|Public|virtual|bool|[Initialize](#initialize)([FSubsystemCollectionBase](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Subsystems/FSubsystemCollectionBase/)& Collection)|Initialization of the subsystem.|
|Public||bool|[OpenReceiveSocket](#open-receive-socket)([FReceiveSocketSettings](../Structs/ReceiveSocketSettings) SocketSettings, int32& ReceiveSocketID, const [FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/)& IpToListenOn, const int32 PortToListenOn)|Opens a new UDP receive socket at the given IP address and port.|
|Public||bool|[OpenSendSocket](#open-send-socket)([FSendSocketSettings](../Structs/SendSocketSettings) SocketSettings, int32& SendSocketID, const [FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/)& IpToSendOn, const int32 PortToSendOn))|Opens a new UDP send socket at the given IP address and port.|

[Back to Top](#udp-subsystem)

---

## Stucts

|Name|Description|
|---|---|
|[FReceiveSocketMapValue](../Structs/ReceiveSocketMapValue)|Contains all needed information for UDP send sockets.|
|[FReceiveSocketSettings](../Structs/ReceiveSocketSettings)|Contains related settings needed for UDP receive sockets.|
|[FSendSocketSettings](../Structs/SendSocketSettings)|Contains related settings needed for UDP send sockets.|

[Back to Top](#udp-subsystem)

---

## Details

### All Receive Sockets

```cpp
protected TMap<int32, FReceiveSocketMapValue> AllReceiveSockets
```

The mapping between opened receive sockets and their unique IDs.

[Back to Top](#udp-subsystem)

---

### All Send Sockets

```cpp
protected TMap<int32, FSocket*> AllSendSockets
```

The mapping between opened send sockets and their unique IDs.

[Back to Top](#udp-subsystem)

---

### Local IP Address

```cpp
private FString LocalIPAddress
```

The IP address of the local machine.

[Back to Top](#udp-subsystem)

---

### Socket Subsystem

```cpp
protected ISocketSubsystem* SocketSubsystem
```

The socket subsystem. Used to open new sockets and close existing sockets.

[Back to Top](#udp-subsystem)

---

### Total Receive Socket Iterator

```cpp
private int TotalReceiveSocketIterator
```

The total number of receive sockets that have been opened whether closed or not.

[Back to Top](#udp-subsystem)

---

### Total Send Socket Iterator

```cpp
private int TotalSendSocketIterator
```

The total number of send sockets that have been opened whether closed or not.

[Back to Top](#udp-subsystem)

---

### On Received Bytes

```cpp
public FUDPMessageSignature OnReceivedBytes
```

Called after bytes are received by a bound UDP socket.

Category: `GRILL DIS|UDP Subsystem|Events`

|Parameter|Description|
|---|---|
|Bytes|The bytes that were received by the UDP receiver|
|IPAddress|The IP address that the message was received on|

[Back to Top](#udp-subsystem)

---

### On Receive Socket Closed

```cpp
public FUDPReceiveSocketStateSignature OnReceiveSocketClosed
```

Called after a receive UDP socket has been closed.

Category: `GRILL DIS|UDP Subsystem|Events`

|Parameter|Description|
|---|---|
|ReceiveSocketID|The receive socket ID that was closed|
|IpListeningOn|The IP address that the closed receive socket was listening on|
|PortListeningOn|The port that the closed receive socket was listening on|

[Back to Top](#udp-subsystem)

---

### On Receive Socket Opened

```cpp
public FUDPReceiveSocketStateSignature OnReceiveSocketOpened
```

Called after a new receive UDP socket is opened.

Category: `GRILL DIS|UDP Subsystem|Events`

|Parameter|Description|
|---|---|
|ReceiveSocketID|The receive socket ID that was opened|
|IpListeningOn|The IP address that the opened receive socket is listening on|
|PortListeningOn|The port that the opened receive socket is listening on|

[Back to Top](#udp-subsystem)

---

### On Send Socket Closed

```cpp
public FUDPSendSocketStateSignature OnSendSocketClosed
```

Called after a send UDP socket has been closed.

Category: `GRILL DIS|UDP Subsystem|Events`

|Parameter|Description|
|---|---|
|SendSocketID|The receive socket ID that was closed|
|LocalIp|The local IP address that the closed send socket was on|
|LocalPort|The local port that the closed send socket was on|
|PeerIp|The local IP address that the closed send socket was sending to|
|PeerPort|The local port that the closed send socket was sending to|

[Back to Top](#udp-subsystem)

---

### On Send Socket Opened

```cpp
public FUDPSendSocketStateSignature OnSendSocketOpened
```

Called after a send UDP socket has been opened.

Category: `GRILL DIS|UDP Subsystem|Events`

|Parameter|Description|
|---|---|
|SendSocketID|The receive socket ID that was opened|
|LocalIp|The local IP address that the opened send socket is on|
|LocalPort|The local port that the opened send socket is on|
|PeerIp|The local IP address that the opened send socket is sending to|
|PeerPort|The local port that the opened send socket is sending to|

[Back to Top](#udp-subsystem)

---

### Any Connected Sockets

```cpp
public bool AnyConnectedSockets()
```

Checks whether there are any connected receive or send sockets.

Category: `GRILL DIS|UDP Subsystem|Events`

|Returns|
|---|
|True if any sockets are connected, false otherwise|

[Back to Top](#udp-subsystem)

---

### Close All Receive Sockets

```cpp
public bool CloseAllReceiveSockets()
```

Closes all opened receive sockets.

Category: `GRILL DIS|UDP Subsystem|Events`

|Returns|
|---|
|True all of the receive sockets were closed successfully. If none are opened, returns true.|

[Back to Top](#udp-subsystem)

---

### Close All Send Sockets

```cpp
public bool CloseAllSendSockets()
```

Closes all opened send sockets.

Category: `GRILL DIS|UDP Subsystem|Events`

|Returns|
|---|
|True all of the send sockets were closed successfully. If none are opened, returns true.|

[Back to Top](#udp-subsystem)

---

### Close Receive Socket

```cpp
public bool CloseReceiveSocket
(
	int32 ReceiveSocketIdToClose
)
```

Closes the opened receive socket with the given ID.

Category: `GRILL DIS|UDP Subsystem|Events`

|Parameter|Description|
|---|---|
|ReceiveSocketIdToClose|The ID of the receive socket to close|

|Returns|
|---|
|True if the receive socket was closed successfully. If none exist with the ID, returns true.|

[Back to Top](#udp-subsystem)

---

### Close Send Socket

```cpp
public bool CloseSendSocket
(
	int32 SendSocketIdToClose
)
```

Closes the opened send socket with the given ID.

Category: `GRILL DIS|UDP Subsystem|Events`

|Parameter|Description|
|---|---|
|SendSocketIdToClose|The ID of the send socket to close|

|Returns|
|---|
|True if the send socket was closed successfully. If none exist with the ID, returns true.|

[Back to Top](#udp-subsystem)

---

### Deinitialize

```cpp
public virtual void Deinitialize() override
```

Deinitializes the subsystem.

[Back to Top](#udp-subsystem)

---

### Emit Bytes

```cpp
public bool EmitBytes
(
	const TArray<uint8>& Bytes
)
```

Sends bytes over all opened send sockets.

Category: `GRILL DIS|UDP Subsystem|Events`

|Parameter|Description|
|---|---|
|Bytes|The bytes to emit over the send sockets.|

|Returns|
|---|
|True if the sending was successful for every opened socket.|

[Back to Top](#udp-subsystem)

---

### Get Connected Receive Socket IDs

```cpp
public TArray<int32> GetConnectedReceiveSocketIDs()
```

Gets the IDs of the connected receive sockets, if any.

Category: `GRILL DIS|UDP Subsystem|Events`

|Returns|
|---|
|An array containing all of the IDs of the connected receive sockets.|

[Back to Top](#udp-subsystem)

---

### Get Connected Send Socket IDs

```cpp
public TArray<int32> GetConnectedSendSocketIDs()
```

Gets the IDs of the connected send sockets, if any.

Category: `GRILL DIS|UDP Subsystem|Events`

|Returns|
|---|
|An array containing all of the IDs of the connected send sockets.|

[Back to Top](#udp-subsystem)

---

### Initialize

```cpp
public virtual void Initialize
(
	FSubsystemCollectionBase& Collection
) override
```

Initialization of the subsystem.

|Parameter|Description|
|---|---|
|Collection|The collection of all subsystems.|

[Back to Top](#udp-subsystem)

---

### Open Receive Socket

```cpp
public bool OpenReceiveSocket
(
	FReceiveSocketSettings SocketSettings, 
	int32& ReceiveSocketID, 
	const FString& IpToListenOn = TEXT("0.0.0.0"), 
	const int32 PortToListenOn = 3001
)
```

Opens a new UDP receive socket at the given IP address and port. Closes an opened connection if there was one prior to creating a new one.

Category: `GRILL DIS|UDP Subsystem|Events`

|Parameter|Description|
|---|---|
|SocketSettings|The settings this seocket should utilize.|
|ReceiveSocketID|The ID of the opened receive socket.|
|IpToListenOn|The IP address to receive UDP packets to.|
|PortToListenOn|The port to receive UDP packets on.|

|Returns|
|---|
|Whether or not the receive socket was opened successfully.|

[Back to Top](#udp-subsystem)

---

### Open Send Socket

```cpp
public bool OpenSendSocket
(
	FSendSocketSettings SocketSettings, 
	int32& SendSocketID, 
	const FString& IpToSendOn = TEXT("127.0.0.1"), 
	const int32 PortToSendOn = 3000
)
```

Opens a new UDP send socket at the given IP address and port. Closes an opened connection if there was one prior to creating a new one.

Category: `GRILL DIS|UDP Subsystem|Events`

|Parameter|Description|
|---|---|
|SocketSettings|The settings this seocket should utilize.|
|SendSocketID|The ID of the opened send socket.|
|IpToSendOn|The IP address to send UDP packets to.|
|PortToSendOn|The port to send UDP packets on.|

|Returns|
|---|
|Whether or not the send socket was opened successfully.|

[Back to Top](#udp-subsystem)

---
