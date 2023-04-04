# Detonation PDU

Struct container for all information that is contained inside of a DIS Detonation PDU.

```cpp
struct FDetonationPDU
    : public FWarfareFamilyPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/DetonationPdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1DetonationPdu.html)
* [PDUs/WarfareFamily/GRILL_WarfareFamilyPDU.h](./WarfareFamilyPDU)

[Back to Top](#detonation-pdu)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<[FArticulationParameters](#./ArticulationParameters)\>|[ArticulationParameters](#articulationparameters)|A set of parameter values for each variable parameter record that is included.|
|[FBurstDescriptor](#./BurstDescriptor)|[BurstDescriptor](#burstdescriptor)|Description of the detonation in the form of a munition descriptor, an explosion descriptor, or an expendable descriptor|
|[EDetonationResult](#../Enums/DetonationResult)|[DetonationResult](#detonationresult)|The result of the detonation as denoted in SISO-REF-010-2015 UID 62|
|[FEventID](#./EventID)|[EventID](#eventid)|The event ID from the originating Fire PDU if one exist, otherwise the event number shall be 0.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[Location](#location)|The location of the detonation in world coordinates in float-precision.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<double\>|[LocationDouble](#locationdouble)|The location of the detonation in world coordinates in double-precision.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[LocationInEntityCoords](#locationinentitycoords)|The location of the munition detonation, the expendaable detonation, or the non-munition explosion in the entity coordinate system (right-hand system).|
|[FEntityID](#./EntityID)|[MunitionEntityID](#munitionentityid)|The ID of the munition or expendable entity.|
|int32|[Pad](#pad)|Unused padding|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[Velocity](#velocity)|The velocity of the munition immediately before detonation/impact, the velocity of a non-munition entity immediately before exploding, or the velocity of an expendable immediately before a chaff burst or ignition of a flare. Velocity is represented in world coordinates in meters per second.|

[Back to Top](#detonation-pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FDetonationPDU](#fdetonationpdu)()|Default constructor|

## Destructors
|Name|Description|
|---|---|
|[~FDetonationPDU](#~fdetonationpdu)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)([DIS::DetonationPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1DetonationPdu.html)* DetonationPDUIn)|Converts an OpenDIS DetonationPdu struct to an [FDetonationPDU](#detonation-pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for an [FDetonationPDU](#detonation-pdu) struct to be sent out with a UDP send socket.|
||[ToOpenDIS](#toopendis)([DIS::DetonationPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1DetonationPdu.html)& DetonationPDUOut)|Conversion to OpenDIS DetonationPdu struct|

[Back to Top](#detonation-pdu)

---

## Details

### ArticulationParameters

```cpp
TArray<FArticulationParameters> ArticulationParameters
```

A set of parameter values for each variable parameter record that is included.

Category: `GRILL DIS|Structs|PDUs|Detonation`

[Back to Top](#detonation-pdu)

---

### BurstDescriptor

```cpp
FBurstDescriptor BurstDescriptor
```

Description of the detonation in the form of a munition descriptor, an explosion descriptor, or an expendable descriptor

Category: `GRILL DIS|Structs|PDUs|Detonation`

[Back to Top](#detonation-pdu)

---

### DetonationResult

```cpp
EDetonationResult DetonationResult
```

The result of the detonation as denoted in SISO-REF-010-2015 UID 62

Category: `GRILL DIS|Structs|PDUs|Detonation`

[Back to Top](#detonation-pdu)

---

### EventID

```cpp
FEventID EventID
```

The event ID from the originating Fire PDU if one exist, otherwise the event number shall be 0.

Category: `GRILL DIS|Structs|PDUs|Detonation`

[Back to Top](#detonation-pdu)

---

### Location

```cpp
FVector Location
```

The location of the detonation in world coordinates in float-precision.

Category: `GRILL DIS|Structs|PDUs|Detonation`

[Back to Top](#detonation-pdu)

---

### LocationDouble

```cpp
TArray<double> LocationDouble
```

The location of the detonation in world coordinates in double-precision.

[Back to Top](#detonation-pdu)

---

### LocationInEntityCoords

```cpp
FVector LocationInEntityCoords
```

The location of the munition detonation, the expendaable detonation, or the non-munition explosion in the entity coordinate system (right-hand system).

Category: `GRILL DIS|Structs|PDUs|Detonation`

[Back to Top](#detonation-pdu)

---

### MunitionEntityID

```cpp
FEntityID MunitionEntityID
```

The ID of the munition or expendable entity.

Category: `GRILL DIS|Structs|PDUs|Detonation`

[Back to Top](#detonation-pdu)

---

### Pad

```cpp
int32 Pad
```

Unused padding

[Back to Top](#detonation-pdu)

---

### Velocity

```cpp
FVector Velocity
```

The velocity of the munition immediately before detonation/impact, the velocity of a non-munition entity
immediately before exploding, or the velocity of an expendable immediately before a chaff burst or ignition
of a flare. Velocity is represented in world coordinates in meters per second.

Category: `GRILL DIS|Structs|PDUs|Detonation`

[Back to Top](#detonation-pdu)

---

### FDetonationPDU

```cpp
FDetonationPDU() : FWarfareFamilyPDU()
```

Default constructor.

[Back to Top](#detonation-pdu)

---

### ~FDetonationPDU

```cpp
virtual ~FDetonationPDU()
```

Default destructor.

[Back to Top](#detonation-pdu)

---

### SetupFromOpenDIS

```cpp
void SetupFromOpenDIS
(
	DIS::DetonationPdu* DetonationPDUIn
)
```

Converts an OpenDIS DetonationPdu struct to an [FDetonationPDU](#detonation-pdu) struct.

|Parameter|Description|
|---|---|
|DetonationPDUIn|The OpenDIS DetonationPdu struct to convert.|

[Back to Top](#detonation-pdu)

---

### ToBytes

```cpp
void ToOpenDIS
(
	DIS::DetonationPdu& DetonationPDUOut
)
```

Conversion to an array of bytes. Allows for an [FDetonationPDU](#detonation-pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|DetonationPDUOut|The OpenDIS DetonationPdu struct representation of this [FDetonationPDU](#detonation-pdu).|

[Back to Top](#detonation-pdu)

---

### ToOpenDIS

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS DetonationPdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FDetonationPDU](#detonation-pdu).|

[Back to Top](#detonation-pdu)

---