# PDU Processor

A class to handle receiving PDUs and triggers the appropriate events

```cpp
class UPDUProcessor
  : public UGameInstaceSubsystem
```

## Includes

* [CoreMinimal.h](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* [PDUMasterInclude.h](./PDUMasterInclude)
* [Subsystems/GameInstanceSubsystem.h](https://docs.unrealengine.com/4.26/en-US/API/Runtime/Engine/Subsystems/UGameInstanceSubsystem/)

[Back to Top](#pdu-processor)

---

## Members

||||Name|Description|
|---|---|---:|---|---|
|Private||DIS::Endian|[BigEndian](#big-endian)|The state of the endianness|
|Private|const|unsigned int|[PDU_TYPE_POSITION](#pdu_type_position)||

[Back to Top](#pdu-processor)

---

## Events

|Delegate Name|Event Name|Description|
|---|---|---|
|FDetonationPDUProcessed|[OnDetonationPDUProcessed](#on-detonation-pdu-processed)([FDetonationPDU](../Structs/DetonationPDU) DetonationPDU)|Called after a Detonation PDU is processed|
|FEntityStatePDUProcessed|[OnEntityStatePDUProcessed](#on-entity-state-pdu-processed)([FEntityStatePDU](../Structs/EntityStatePDU) EntityStatePDU)|Called after an Entity State PDU is processed|
|FEntityStateUpdatePDUProcessed|[OnEntityStateUpdatePDUProcessed](#on-entity-state-update-pdu-processed)([FEntityStateUpdatePDU](../Structs/EntityStateUpdatePDU) EntityStateUpdatePDU)|Called after an Entity State Update PDU is processed|
|FFirePDUProcessed|[OnFirePDUProcessed](#on-fire-pdu-processed)([FFirePDU](../Structs/FirePDU) FirePDU)|Called after a Fire PDU is processed|
|FRemoveEntityPDUProcessed|[OnRemoveEntityPDUProcessed](#on-remove-entity-pdu-processed)([FRemoveEntityPDU](../Structs/RemoveEntityPDU) RemoveEntityPDU)|Called after a RemoveEntity PDU is processed|
|FStartResumePDUProcessed|[OnStartResumePDUProcessed](#on-start-resume-pdu-processed)([FStartResumePDU](../Structs/StartResumePDU) StartResumePDU)|Called after a Start/Resume PDU is processed|
|FStopFreezePDUProcessed|[OnStopFreezePDUProcessed](#on-stop-freeze-pdu-processed)([FStopFreezePDU](../Structs/StopFreezePDU) StopFreezePDU)|Called after a Stop/Freeze PDU is processed|

[Back to Top](#pdu-processor)

---

## Functions

||||Name|Description|
|---|---|---:|---|---|
|Public|virtual|void|[Deinitialize](#deinitialize)||
|Protected||void|[HandleOnReceivedUDPBytes](#handle-on-receive-udp-bytes)(const [TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>& Bytes, const [FString](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/FString/)& IPAddress)||
|Public|virtual|void|[Initialize](#initialize)([FSubsystemCollectionBase](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Subsystems/FSubsystemCollectionBase/)& Collection)||
|Public||void|[ProcessDISPacket](#process-dis-packets)([TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\> InData)||

[Back to Top](#pdu-processor)

---

## Details

### Big Endian

```cpp
private DIS::Endian BigEndian = DIS::BIG
```

The state of the endianness

[Back to Top](#pdu-processor)

---

### PDU_TYPE_POSITION

```cpp
private const unsigned int PDU_TYPE_POSITION = 2
```

[Back to Top](#pdu-processor)

---

### On Detonation PDU Processed

```cpp
public FDetonationPDUProcessed OnDetonationPDUProcessed
```

Category: `GRILL DIS|PDU Processor|Events`

Called after a Detonation PDU is processed.  
Passes the Detonation PDU as a parameter.

[Back to Top](#pdu-processor)

---

### On Entity State PDU Processed

```cpp
public FEntityStatePDUProcessed OnEntityStatePDUProcessed
```

Category: `GRILL DIS|PDU Processor|Events`

Description

[Back to Top](#pdu-processor)

---

### On Fire PDU Processed

```cpp
public FFirePDUProcessed OnFirePDUProcessed
```

Category: `GRILL DIS|PDU Processor|Events`

Called after a Fire PDU is processed.  
Passes the Fire PDU as a parameter.

[Back to Top](#pdu-processor)

---

### On Remove Entity PDU Processed

```cpp
public FRemoveEntityPDUProcessed OnRemoveEntityPDUProcessed
```

Category: `GRILL DIS|PDU Processor|Events`

Called after a Remove Entity PDU is processed.  
Passes the Remove Entity PDU as a parameter.

[Back to Top](#pdu-processor)

---

### On Start Resume PDU Processed

```cpp
public FStartResumePDUProcessed OnStartResumePDUProcessed
```

Category: `GRILL DIS|PDU Processor|Events`

Called after a Start/Resume PDU is processed.  
Passes the Start Resume PDU as a parameter.

[Back to Top](#pdu-processor)

---

### On Stop Freeze PDU Processed

```cpp
public FStopFreezePDUProcessed OnStopFreezePDUProcessed
```

Category: `GRILL DIS|PDU Processor|Events`

Called after a Stop/Freeze PDU is processed.  
Passes the Stop Freeze PDU as a parameter.

[Back to Top](#pdu-processor)

---

### Deinitialize

```cpp
public
```

Description

[Back to Top](#pdu-processor)

---

### Handle On Receive UDP Bytes

```cpp
protected
```

Description

[Back to Top](#pdu-processor)

---


### Initialize

```cpp
public
```

Description

[Back to Top](#pdu-processor)

---


### Process DIS Packets

```cpp
public
```

Category: `GRILL DIS|PDU Processor`

Description

[Back to Top](#pdu-processor)

---

