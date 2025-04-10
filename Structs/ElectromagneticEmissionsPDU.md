# Electromagnetic Emissions PDU

Struct container for all information that is contained inside of a DIS Electromagnetic Emissions PDU.

```cpp
struct FElectromagneticEmissionsPDU 
    : public FDistributedEmissionsFamilyPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/ElectromagneticEmissionsPdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1ElectromagneticEmissionsPdu.html)
* [PDUs/DistributedEmissionsFamily/GRILL_DistributedEmissionsFamilyPDU.h](./DistributedEmissionsFamilyPDU)

[Back to Top](#electromagnetic-emissions-pdu)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FEntityID](./EntityID)|[EmittingEntityID](#emitting-entity-id)|The site, application, and unique identifier for this entity.|
|[FEventID](./EventID)|[EventID](#event-id)|The event ID from the originating Electromagnetic Emissions PDU if one exist, otherwise the event number shall be 0.|
|int32|[PaddingForEmissionsPDU](#padding-for-emissions-pdu)|Padding.|
|[EStateUpdateIndicator](../Enums/StateUpdateIndicator)|[StateUpdateIndicator](#state-update-indicator)|This field shall be used to indicate if the data in the PDU represents a state update or just data that has changed since issuance of the last Emitter PDU.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<[FElectromagneticEmissionSystemData](./ElectromagneticEmissionSystemData)\>|[Systems](#systems)|Array of electromagnetic emissions systems data records.|

[Back to Top](#electromagnetic-emissions-pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FElectromagneticEmissionsPDU](#felectromagneticemissionspdu)()|Default constructor|

## Destructors

|Name|Description|
|---|---|
|[~FElectromagneticEmissionsPDU](#felectromagneticemissionspdu-1)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)(const [DIS::ElectromagneticEmissionsPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1ElectromagneticEmissionsPdu.html)& ElectromagneticEmissionsPDUIn)|Converts an OpenDIS ElectromagneticEmissionsPdu struct to an [FElectromagneticEmissionsPDU](#electromagnetic-emissions-pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for an [FElectromagneticEmissionsPDU](#electromagnetic-emissions-pdu) struct to be sent out with a UDP send socket.|
||[ToOpenDIS](#toopendis)([DIS::ElectromagneticEmissionBeamData](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1ElectromagneticEmissionBeamData.html)& out)|Conversion to OpenDIS ElectromagneticEmissionsPdu struct|

[Back to Top](#electromagnetic-emissions-pdu)

---

## Details

### Emitting Entity ID

```cpp
FEntityID EmittingEntityID
```

The site, application, and unique identifier for this entity.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emissions-pdu)

---

### Event ID

```cpp
FEventID EventID
```

The event ID from the originating Electromagnetic Emissions PDU if one exist, otherwise the event number shall be 0.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emissions-pdu)

---

### Padding for Emissions PDU

```cpp
int32 PaddingForEmissionsPDU
```

Padding.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emissions-pdu)

---

### State Update Indicator

```cpp
int StateUpdateIndicator
```

This field shall be used to indicate if the data in the PDU represents a state update or just data that has changed since issuance of the last Emitter PDU (relative to the identified entity and emission system(S)).

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emissions-pdu)

---

### Systems

```cpp
TArray<FElectromagneticEmissionSystemData> Systems
```

Array of system data records.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emissions-pdu)

---

### FElectromagneticEmissionsPDU

```cpp
FElectromagneticEmissionsPDU() 
    : FDistributedEmissionsFamilyPDU()
```

Default constructor.

[Back to Top](#electromagnetic-emissions-pdu)

---

### ~FElectromagneticEmissionsPDU

```cpp
virtual ~FElectromagneticEmissionsPDU()
```

Default constructor.

[Back to Top](#electromagnetic-emissions-pdu)

---

### SetupFromOpenDIS

```cpp
SetupFromOpenDIS
(
    const DIS::ElectromagneticEmissionsPdu& Data
)
```

Converts an OpenDIS ElectromagneticEmissionsPdu struct to an [FElectromagneticEmissionsPDU](#electromagnetic-emissions-pdu) struct.

|Parameter|Description|
|---|---|
|Data|The OpenDIS ElectromagneticEmissionsPdu struct to convert.|

[Back to Top](#electromagnetic-emissions-pdu)

---

### ToBytes

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS ElectromagneticEmissionsPdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FElectromagneticEmissionsPDU](#electromagnetic-emissions-pdu).|

[Back to Top](#electromagnetic-emissions-pdu)

---

### ToOpenDIS

```cpp
void ToOpenDIS
(
    DIS::ElectromagneticEmissionsPdu& out
)
```

Conversion to an array of bytes. Allows for an [FElectromagneticEmissionsPDU](#electromagnetic-emissions-pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|out|The OpenDIS ElectromagneticEmissionsPdu struct representation of this [FElectromagneticEmissionsPDU](#electromagnetic-emissions-pdu).|

[Back to Top](#electromagnetic-emissions-pdu)

---
