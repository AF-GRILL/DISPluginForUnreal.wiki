# PDU Processor

A class to handle receiving PDUs and triggers the appropriate events

```cpp
class UPDUProcessor
  : public UGameInstanceSubsystem
```

## Includes

* [CoreMinimal.h](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* [PDUMasterInclude.h](./PDUMasterInclude)
* [Subsystems/GameInstanceSubsystem.h](https://docs.unrealengine.com/4.26/en-US/API/Runtime/Engine/Subsystems/UGameInstanceSubsystem/)

[Back to Top](#pdu-processor)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Private||DIS::Endian|[BigEndian](#big-endian)|The state of the endianness|
|Private|const|unsigned int|[PDU_TYPE_POSITION](#pdu_type_position)||

[Back to Top](#pdu-processor)

---

## Events

|Delegate Name|Event Name|Description|
|---|---|---|
|FDesignatorPDUProcessed|[OnDesignatorPDUProcessed](#on-designator-pdu-processed)([FDesignatorPDU](../Structs/DesignatorPDU) DesignatorPDU)|Called after a Designator PDU is processed|
|FDetonationPDUProcessed|[OnDetonationPDUProcessed](#on-detonation-pdu-processed)([FDetonationPDU](../Structs/DetonationPDU) DetonationPDU)|Called after a Detonation PDU is processed|
|FElectromagneticEmissionsPDUProcessed|[OnElectromagneticEmissionsPDUProcessed](#on-electromagnetic-emissions-pdu-processed)([FElectromagneticEmissionsPDU](../Structs/ElectromagneticEmissionsPDU) ElectromagneticEmissionsPDU)|Called after an Electromagnetic Emissions PDU is processed.|
|FEntityStatePDUProcessed|[OnEntityStatePDUProcessed](#on-entity-state-pdu-processed)([FEntityStatePDU](../Structs/EntityStatePDU) EntityStatePDU)|Called after an Entity State PDU is processed|
|FEntityStateUpdatePDUProcessed|[OnEntityStateUpdatePDUProcessed](#on-entity-state-update-pdu-processed)([FEntityStateUpdatePDU](../Structs/EntityStateUpdatePDU) EntityStateUpdatePDU)|Called after an Entity State Update PDU is processed|
|FFirePDUProcessed|[OnFirePDUProcessed](#on-fire-pdu-processed)([FFirePDU](../Structs/FirePDU) FirePDU)|Called after a Fire PDU is processed|
|FRemoveEntityPDUProcessed|[OnRemoveEntityPDUProcessed](#on-remove-entity-pdu-processed)([FRemoveEntityPDU](../Structs/RemoveEntityPDU) RemoveEntityPDU)|Called after a RemoveEntity PDU is processed|
|FSignalPDUProcessed|[OnSignalPDUProcessed](#on-signal-pdu-processed)([FSignalPDU](../Structs/SignalPDU) SignalPDU)|Called after a Signal PDU is processed|
|FStartResumePDUProcessed|[OnStartResumePDUProcessed](#on-start-resume-pdu-processed)([FStartResumePDU](../Structs/StartResumePDU) StartResumePDU)|Called after a Start/Resume PDU is processed|
|FStopFreezePDUProcessed|[OnStopFreezePDUProcessed](#on-stop-freeze-pdu-processed)([FStopFreezePDU](../Structs/StopFreezePDU) StopFreezePDU)|Called after a Stop/Freeze PDU is processed|

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public|virtual|void|[Deinitialize](#deinitialize)()|Deinitializes the subsystem.|
|Protected||void|[HandleOnReceivedUDPBytes](#handle-on-receive-udp-bytes)(const [TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>& Bytes, const [FString](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/FString/)& IPAddress)|Helper function for processing DIS packets. Binds to OnReceivedBytes from the [UDPSubsystem](./UDPSubsystem).|
|Public|virtual|void|[Initialize](#initialize)([FSubsystemCollectionBase](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Subsystems/FSubsystemCollectionBase/)& Collection)|Initializes the subsystem.|
|Public||void|[ProcessDISPacket](#process-dis-packets)(const [TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>& InData)|Processes a given DIS packet to determine the type of packet. Delegates handling of the packet to whatever is bound to the associated PDU type's OnPDUProcessed event.|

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

The position of the PDU Type variable in a UDP packet.

[Back to Top](#pdu-processor)

---

### On Designator PDU Processed

```cpp
public FDesignatorPDUProcessed OnDesignatorPDUProcessed
```

Called after a Designator PDU is processed.

Category: `GRILL DIS|PDU Processor|Events`

|Parameter|Description|
|---|---|
|DesignatorPDU|The Designator PDU to be passed to the listeners.|

[Back to Top](#pdu-processor)

---

### On Detonation PDU Processed

```cpp
public FDetonationPDUProcessed OnDetonationPDUProcessed
```

Called after a Detonation PDU is processed.

Category: `GRILL DIS|PDU Processor|Events`

|Parameter|Description|
|---|---|
|DetonationPDU|The Detonation PDU to be passed to the listeners.|

[Back to Top](#pdu-processor)

---

### On Electromagnetic Emissions PDU Processed

```cpp
public FElectromagneticEmissionsPDUProcessed OnElectromagneticEmissionsPDUProcessed
```

Called after an Electromagnetic Emissions PDU is processed.

Category: `GRILL DIS|PDU Processor|Events`

|Parameter|Description|
|---|---|
|ElectromagneticEmissionsPDU|The Electromagnetic Emissions PDU to be passed to the listeners.|

[Back to Top](#pdu-processor)

---

### On Entity State PDU Processed

```cpp
public FEntityStatePDUProcessed OnEntityStatePDUProcessed
```

Called after an Entity State PDU is processed.

Category: `GRILL DIS|PDU Processor|Events`

|Parameter|Description|
|---|---|
|EntityStatePDU|The Entity State PDU to be passed to the listeners.|

[Back to Top](#pdu-processor)

---

### On Entity State Update PDU Processed

```cpp
public FEntityStateUpdatePDUProcessed OnEntityStateUpdatePDUProcessed
```

Called after an Entity State Update PDU is processed.

Category: `GRILL DIS|PDU Processor|Events`

|Parameter|Description|
|---|---|
|EntityStateUpdatePDU|The Entity State Update PDU to be passed to the listeners.|

[Back to Top](#pdu-processor)

---

### On Fire PDU Processed

```cpp
public FFirePDUProcessed OnFirePDUProcessed
```

Called after a Fire PDU is processed.

Category: `GRILL DIS|PDU Processor|Events`

|Parameter|Description|
|---|---|
|FirePDU|The Fire PDU to be passed to the listeners.|

[Back to Top](#pdu-processor)

---

### On Remove Entity PDU Processed

```cpp
public FRemoveEntityPDUProcessed OnRemoveEntityPDUProcessed
```

Called after a Remove Entity PDU is processed.

Category: `GRILL DIS|PDU Processor|Events`

|Parameter|Description|
|---|---|
|RemoveEntityPDU|The Remove Entity PDU to be passed to the listeners.|

[Back to Top](#pdu-processor)

---

### On Signal PDU Processed

```cpp
public FSignalPDUProcessed OnSignalPDUProcessed
```

Called after a Signal PDU is processed.

Category: `GRILL DIS|PDU Processor|Events`

|Parameter|Description|
|---|---|
|SignalPDU|The Signal PDU to be passed to the listeners.|

[Back to Top](#pdu-processor)

---

### On Start Resume PDU Processed

```cpp
public FStartResumePDUProcessed OnStartResumePDUProcessed
```

Called after a Start/Resume PDU is processed.

Category: `GRILL DIS|PDU Processor|Events`

|Parameter|Description|
|---|---|
|StartResumePDU|The Start Resume PDU to be passed to the listeners.|

[Back to Top](#pdu-processor)

---

### On Stop Freeze PDU Processed

```cpp
public FStopFreezePDUProcessed OnStopFreezePDUProcessed
```

Called after a Stop/Freeze PDU is processed.

Category: `GRILL DIS|PDU Processor|Events`

|Parameter|Description|
|---|---|
|StopFreezePDU|The Stop Freeze PDU to be passed to the listeners.|

[Back to Top](#pdu-processor)

---

### Deinitialize

```cpp
public virtual void Deinitialize() override
```

Deinitializes the subsystem.

[Back to Top](#pdu-processor)

---

### Handle On Receive UDP Bytes

```cpp
protected void HandleOnReceivedUDPBytes
(
	const TArray<uint8>& Bytes,
	const FString& IPAddress
)
```

Helper function for processing DIS packets. Binds to [OnReceivedBytes](./UDPSubsystem/#on-received-bytes) from the [UDPSubsystem](./UDPSubsystem).

|Parameter|Description|
|---|---|
|Bytes|The received UDP bytes to process into a DIS packet.|
|IPAddress|The IP address the UDP bytes were received from.|

[Back to Top](#pdu-processor)

---

### Initialize

```cpp
public virtual void Initialize(FSubsystemCollectionBase& Collection) override
```

Initializes the subsystem.

|Parameter|Description|
|---|---|
|Collection|The collection of all subsystems.|

[Back to Top](#pdu-processor)

---

### Process DIS Packets

```cpp
public void ProcessDISPacket
(
	TArray<uint8> InData
)
```

Processes a given DIS packet to determine the type of packet. Delegates handling of the packet to whatever is bound to the associated PDU type's OnPDUProcessed event.

Category: `GRILL DIS|PDU Processor`

|Parameter|Description|
|---|---|
|InData|The UDP data to process into a DIS packet.|

[Back to Top](#pdu-processor)

---
