# Stop Freeze PDU

Struct container for all information that is contained inside of DIS Stop Freeze PDUs.

```cpp
struct FStopFreezePDU
	: public FSimulationManagementFamilyPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/StopFreezePdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1StopFreezePdu.html)
* [PDUs/SimManagementFamily/GRILL_SimulationManagementFamilyPDU.h](./SimulationManagementFamilyPDU)

[Back to Top](#stop-freeze-pdu)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[EFrozenBehavior](../Enums/FrozenBehavior)|[FrozenBehavior](#frozenbehavior)|Specification of the internal behavior of the simulation and its appearance while frozen to other participants of the exercise|
|int32|[PaddingOne](#paddingone)|Unused padding|
|[FClockTime](./ClockTime)|[RealWorldTime](#realworldtime)|The real-world time at which the entity/exercise is to stop/freeze in the exercise.|
|[EReason](../Enums/Reason)|[Reason](#reason)|The reason that an entity or exercise was stopped/frozen.|
|int64|[RequestID](#requestid)|The specific and unique stop/freeze request being made by the simulation.|

[Back to Top](#stop-freeze-pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FStopFreezePDU](#fstopfreezepdu)()|Default constructor|

## Destructors

|Name|Description|
|---|---|
|[~FStopFreezePDU](#fstopfreezepdu-1)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)(const [DIS::StopFreezePdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1StopFreezePdu.html)& StopFreezePDUIn)|Converts an OpenDIS StopFreezePdu struct to an [FStopFreezePDU](#stop-freeze-pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for an [FStopFreezePDU](#stop-freeze-pdu) struct to be sent out with a UDP send socket.|
||[ToOpenDIS](#toopendis)([DIS::StopFreezePdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1StopFreezePdu.html)& StopFreezePDUOut)|Conversion to OpenDIS StopFreezePdu struct|

[Back to Top](#stop-freeze-pdu)

---

## Details

### FrozenBehavior

```cpp
EFrozenBehavior FrozenBehavior
```

Specification of the internal behavior of the simulation and its appearance while frozen to other participants of the exercise

Category: `GRILL DIS|Structs|PDUs|StopFreeze`

[Back to Top](#stop-freeze-pdu)

---

### PaddingOne

```cpp
int32 PaddingOne
```

Unused padding

[Back to Top](#stop-freeze-pdu)

---

### RealWorldTime

```cpp
FClockTime RealWorldTime
```

The real-world time at which the entity/exercise is to start/resume in the exercise.

Category: `GRILL DIS|Structs|PDUs|StopFreeze`

[Back to Top](#stop-freeze-pdu)

---

### Reason

```cpp
EReason Reason
```

The reason that an entity or exercise was stopped/frozen.

Category: `GRILL DIS|Structs|PDUs|StopFreeze`

[Back to Top](#stop-freeze-pdu)

---

### RequestID

```cpp
int64 RequestID
```

The specific and unique start/resume request being made by the simulation.

Category: `GRILL DIS|Structs|PDUs|StopFreeze`

Range: [0, 4294967295]

[Back to Top](#stop-freeze-pdu)

---

### FStopFreezePDU

```cpp
FStopFreezePDU() : FSimulationManagementFamilyPDU()
```

Default constructor.

[Back to Top](#stop-freeze-pdu)

---

### ~FStopFreezePDU

```cpp
virtual ~FStopFreezePDU()
```

Default destructor.

[Back to Top](#stop-freeze-pdu)

---

### SetupFromOpenDIS

```cpp
void SetupFromOpenDIS
(
	const DIS::StopFreezePdu& StopFreezePDUIn
)
```

Converts an OpenDIS StopFreezePdu struct to an [FStopFreezePDU](#stop-freeze-pdu) struct.

|Parameter|Description|
|---|---|
|StopFreezePDUIn|The OpenDIS StopFreezePdu struct to convert.|

[Back to Top](#stop-freeze-pdu)

---

### ToBytes

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS StopFreezePdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FStopFreezePDU](#stop-freeze-pdu).|

[Back to Top](#stop-freeze-pdu)

---

### ToOpenDIS

```cpp
void ToOpenDIS
(
	DIS::StopFreezePdu& StopFreezePDUOut
)
```

Conversion to an array of bytes. Allows for an [FStopFreezePDU](#stop-freeze-pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|StopFreezePDUOut|The OpenDIS StopFreezePdu struct representation of this [FStopFreezePDU](#stop-freeze-pdu).|

[Back to Top](#stop-freeze-pdu)

---
