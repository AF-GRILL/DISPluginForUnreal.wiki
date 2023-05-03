# Entity State Update PDU

Struct container for all information that is contained inside of a DIS Entity State Update PDU.

```cpp
struct FEntityStateUpdatePDU 
	: public FEntityInformationFamilyPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/EntityStateUpdatePdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EntityStateUpdatePdu.html)
* [PDUs/EntityInfoFamily/GRILL_EntityInformationFamilyPDU.h](./EntityInformationFamilyPDU)

[Back to Top](#entity-state-update-pdu)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<[FArticulationParameters](./ArticulationParameters)\>|[ArticulationParameters](#articulationparameters)|A set of parameter values for each variable parameter record that is included.|
|int32|[EntityAppearance](#entityappearance)|A series of enumerations used to describe the appearance of the entity according to SISO-REF-010-2015 UIDs 31-43.|
|[FEntityID](./EntityID)|[EntityID](#entityid)|The site, application, and unique identifier for this entity.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[EntityLinearVelocity](#entitylinearvelocity)|The entity's linear velocity in meters per second.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[EntityLocation](#entitylocation)|The location of the entity in ECEF - floating point (32-bit) precision.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<double\>|[EntityLocationDouble](#entitylocationdouble)|The location of the entity in ECEF - double (64-bit) precision.|
|[FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/)|[EntityOrientation](#entityorientation)|The orientation of the entity in Psi (Yaw), Theta (Pitch), Phi (Roll) - in radians.|
|int32|[Padding1](#padding1)|An 8 bit field of unused padding|

[Back to Top](#entity-state-update-pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FEntityStateUpdatePDU](#fentitystateupdatepdu)()|Default constructor|

## Destructors

|Name|Description|
|---|---|
|[~FEntityStateUpdatePDU](#fentitystateupdatepdu-1)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)([DIS::EntityStateUpdatePdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EntityStateUpdatePdu.html)* EntityStateUpdatePDUIn)|Converts an OpenDIS EntityStateUpdatePdu struct to an [FEntityStateUpdatePDU](#entity-state-update-pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for an [FEntityStateUpdatePDU](#entity-state-update-pdu) struct to be sent out with a UDP send socket.|
||[ToOpenDIS](#toopendis)([DIS::EntityStateUpdatePdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EntityStateUpdatePdu.html)& EntityStateUpdatePDUOut)|Conversion to OpenDIS EntityStateUpdatePdu struct|

[Back to Top](#entity-state-update-pdu)

---

## Details

### ArticulationParameters

```cpp
TArray<FArticulationParameters> ArticulationParameters
```

A set of parameter values for each variable parameter record that is included.

Category: `GRILL DIS|Structs|PDUs|EntityStateUpdate`

[Back to Top](#entity-state-update-pdu)

---

### EntityAppearance

```cpp
int32 EntityAppearance
```

A series of enumerations used to describe the appearance of the entity according to SISO-REF-010-2015 UIDs 31-43.

Category: `GRILL DIS|Structs|PDUs|EntityStateUpdate`

[Back to Top](#entity-state-update-pdu)

---

## EntityID

```cpp
FEntityID EntityID
```

The site, application, and unique identifier for this entity.

Category: `GRILL DIS|Structs|PDUs|EntityStateUpdate`

[Back to Top](#entity-state-update-pdu)

---

### EntityLinearVelocity

```cpp
FVector EntityLinearVelocity
```

The entity's linear velocity in meters per second.

Category: `GRILL DIS|Structs|PDUs|EntityStateUpdate`

[Back to Top](#entity-state-update-pdu)

---

### EntityLocation

```cpp
FVector EntityLocation
```

The location of the entity in ECEF - floating point (32-bit) precision.

Category: `GRILL DIS|Structs|PDUs|EntityStateUpdate`

[Back to Top](#entity-state-update-pdu)

---

### EntityLocationDouble

```cpp
TArray<double> EntityLocationDouble
```

The location of the entity in ECEF - double (64-bit) precision.

[Back to Top](#entity-state-update-pdu)

---

### EntityOrientation

```cpp
FRotator EntityOrientation
```

The orientation of the entity in Psi (Yaw), Theta (Pitch), Phi (Roll) - in radians.

Category: `GRILL DIS|Structs|PDUs|EntityStateUpdate`

[Back to Top](#entity-state-update-pdu)

---

### Padding1

```cpp
int32 Padding1
```

An 8 bit field of unused padding

[Back to Top](#entity-state-update-pdu)

---

### FEntityStateUpdatePDU

```cpp
FEntityStateUpdatePDU() : FEntityInformationFamilyPDU()
```

Default constructor.

[Back to Top](#entity-state-update-pdu)

---

### ~FEntityStateUpdatePDU

```cpp
virtual ~FEntityStateUpdatePDU()
```

Default destructor.

[Back to Top](#entity-state-update-pdu)

---

### SetupFromOpenDIS

```cpp
void SetupFromOpenDIS
(
	DIS::EntityStateUpdatePdu* EntityStateUpdatePDUIn
)
```

Converts an OpenDIS EntityStateUpdatePdu struct to an [FEntityStateUpdatePDU](#entity-state-update-pdu) struct.

|Parameter|Description|
|---|---|
|EntityStateUpdatePDUIn|The OpenDIS EntityStateUpdatePdu struct to convert.|

[Back to Top](#entity-state-update-pdu)

---

### ToBytes

```cpp
void ToOpenDIS
(
	DIS::EntityStateUpdatePdu& EntityStateUpdatePDUOut
)
```

Conversion to an array of bytes. Allows for an [FEntityStateUpdatePDU](#entity-state-update-pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|EntityStateUpdatePDUOut|The OpenDIS EntityStateUpdatePdu struct representation of this [FEntityStateUpdatePDU](#entity-state-update-pdu).|

[Back to Top](#entity-state-update-pdu)

---

### ToOpenDIS

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS EntityStateUpdatePdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FEntityStateUpdatePDU](#entity-state-update-pdu).|

[Back to Top](#entity-state-update-pdu)

---
