# Entity State PDU

Struct container for all information that is contained inside of a DIS Entity State PDU.

```cpp
struct FEntityStatePDU 
	: public FEntityInformationFamilyPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/EntityStatePdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EntityStatePdu.html)
* [PDUs/EntityInfoFamily/GRILL_EntityStateUpdatePDU.h](./EntityStateUpdatePDU)

[Back to Top](#entity-state-pdu)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FEntityType](#./EntityType)|[AlternativeEntityType](#alternativeentitytype)|The type of the entity as it should appear to entities of other forces.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<[FArticulationParameters](#./ArticulationParameters)\>|[ArticulationParameters](#articulationparameters)|A set of parameter values for each variable parameter record that is included.|
|int32|[Capabilities](#capabilities)|A series of enumerations used to describe the capabilities of the entity according to SISO-REF-010-2015 UID 55.|
|[FDeadReckoningParameters](#./DeadReckoningParameters)|[DeadReckoningParameters](#deadreckoningparameters)|The dead reckoning algorithm to use for the entity accompanied by the required additional parameters.|
|int32|[EntityAppearance](#entityappearance)|A series of enumerations used to describe the appearance of the entity according to SISO-REF-010-2015 UIDs 31-43.|
|[FEntityID](#./EntityID)|[EntityID](#entityid)|The site, application, and unique identifier for this entity.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[EntityLinearVelocity](#entitylinearvelocity)|The entity's linear velocity in meters per second.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[EntityLocation](#location)|The location of the entity in ECEF - floating point (32-bit) precision.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<double\>|[EntityLocationDouble](#entitylocationdouble)|The location of the entity in ECEF - double (64-bit) precision.|
|[FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/)|[EntityOrientation](#entityorientation)|The orientation of the entity in Psi (Yaw), Theta (Pitch), Phi (Roll) - in radians.|
|[FEntityType](#./EntityType)|[EntityType](#entitytype)|The type of the entity|
|[EForceID](#../Enums/ForceID)|[ForceID](#forceid)|Enumeration to distinguish different teams or sides in a scenario.|
|[FString](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/StringHandling/FString/)|[Marking](#marking)|String representing the name of the entity (Maximum 11 characters).|

[Back to Top](#entity-state-pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FEntityStatePDU](#fentitystatepdu)()|Default constructor|

## Destructors
|Name|Description|
|---|---|
|[~FEntityStatePDU](#~fentitystatepdu)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)([DIS::EntityStatePdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EntityStatePdu.html)* EntityStatePDUIn)|Converts an OpenDIS EntityStatePdu struct to an [FEntityStatePDU](#entity-state-pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for an [FEntityStatePDU](#entity-state-pdu) struct to be sent out with a UDP send socket.|
|[FEntityStateUpdatePDU](#./EntityStateUpdatePDU)|[ToEntityStateUpdatePDU](#toentitystateupdatepdu)()|Converts this [FEntityStatePDU](#entity-state-pdu) struct to an [FEntityStateUpdatePDU](#entity-state-update-pdu) struct.|
||[ToOpenDIS](#toopendis)([DIS::EntityStatePdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EntityStatePdu.html)& EntityStatePDUOut)|Conversion to OpenDIS EntityStatePdu struct|

## Operator Overloads

|Return|Name|Description|
|---:|---|---|
|[FEntityStatePDU](#entity-state-pdu)&|[operator=](#operator=)([FEntityStateUpdatePDU](#./EntityStateUpdatePDU) EntityStateUpdatePDUIn)|Converts an [FEntityStateUpdatePDU](#./EntityStateUpdatePDU) struct to an [FEntityStatePDU](#entity-state-pdu) struct.|

[Back to Top](#entity-state-pdu)

---

## Details

### AlternativeEntityType

```cpp
FEntityType AlternativeEntityType
```

The type of the entity as it should appear to entities of other forces.

Category: `GRILL DIS|Structs|PDUs|EntityState`

[Back to Top](#entity-state-pdu)

---

### ArticulationParameters

```cpp
TArray<FArticulationParameters> ArticulationParameters
```

A set of parameter values for each variable parameter record that is included.

Category: `GRILL DIS|Structs|PDUs|EntityState`

[Back to Top](#entity-state-pdu)

---

### Capabilities

```cpp
int32 Capabilities
```

A series of enumerations used to describe the capabilities of the entity according to SISO-REF-010-2015 UID 55.

Category: `GRILL DIS|Structs|PDUs|EntityState`

[Back to Top](#entity-state-pdu)

---

### DeadReckoningParameters

```cpp
FDeadReckoningParameters DeadReckoningParameters
```

The dead reckoning algorithm to use for the entity accompanied by the required additional parameters.

Category: `GRILL DIS|Structs|PDUs|EntityState`

[Back to Top](#entity-state-pdu)

---

### EntityAppearance

```cpp
int32 EntityAppearance
```

A series of enumerations used to describe the appearance of the entity according to SISO-REF-010-2015 UIDs 31-43.

Category: `GRILL DIS|Structs|PDUs|EntityState`

[Back to Top](#entity-state-pdu)

---

## EntityID

```cpp
FEntityID EntityID
```

The site, application, and unique identifier for this entity.

Category: `GRILL DIS|Structs|PDUs|EntityState`

[Back to Top](#entity-state-pdu)

---

### EntityLinearVelocity

```cpp
FVector EntityLinearVelocity
```

The entity's linear velocity in meters per second.

Category: `GRILL DIS|Structs|PDUs|EntityState`

[Back to Top](#entity-state-pdu)

---

### EntityLocation

```cpp
FVector EntityLocation
```

The location of the entity in ECEF - floating point (32-bit) precision.

Category: `GRILL DIS|Structs|PDUs|EntityState`

[Back to Top](#entity-state-pdu)

---

### EntityLocationDouble

```cpp
TArray<double> EntityLocationDouble
```

The location of the entity in ECEF - double (64-bit) precision.

[Back to Top](#entity-state-pdu)

---

### EntityOrientation

```cpp
FRotator EntityOrientation
```

The orientation of the entity in Psi (Yaw), Theta (Pitch), Phi (Roll) - in radians.

Category: `GRILL DIS|Structs|PDUs|EntityState`

[Back to Top](#entity-state-pdu)

---

### EntityType

```cpp
FEntityType EntityType
```

The type of the entity.

Category: `GRILL DIS|Structs|PDUs|EntityState`

[Back to Top](#entity-state-pdu)

---

### ForceID

```cpp
EForceID ForceID
```

Enumeration to distinguish different teams or sides in a scenario.

[Back to Top](#entity-state-pdu)

---

### Marking

```cpp
FString Marking
```

String representing the name of the entity (Maximum 11 characters).

Category: `GRILL DIS|Structs|PDUs|EntityState`

[Back to Top](#entity-state-pdu)

---

### FEntityStatePDU

```cpp
FEntityStatePDU() : FEntityInformationFamilyPDU()
```

Default constructor.

[Back to Top](#entity-state-pdu)

---

### ~FEntityStatePDU

```cpp
virtual ~FEntityStatePDU()
```

Default destructor.

[Back to Top](#entity-state-pdu)

---

### SetupFromOpenDIS

```cpp
void SetupFromOpenDIS
(
	DIS::EntityStatePdu* EntityStatePDUIn
)
```

Converts an OpenDIS EntityStatePdu struct to an [FEntityStatePDU](#entity-state-pdu) struct.

|Parameter|Description|
|---|---|
|EntityStatePDUIn|The OpenDIS EntityStatePdu struct to convert.|

[Back to Top](#entity-state-pdu)

---

### ToBytes

```cpp
void ToOpenDIS
(
	DIS::EntityStatePdu& EntityStatePDUOut
)
```

Conversion to an array of bytes. Allows for an [FEntityStatePDU](#entity-state-pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|EntityStatePDUOut|The OpenDIS EntityStatePdu struct representation of this [FEntityStatePDU](#entity-state-pdu).|

[Back to Top](#entity-state-pdu)

---

### ToEntityStatePDU

```cpp
FEntityStateUpdatePDU ToEntityStateUpdatePDU()
```

Conversion to OpenDIS EntityStatePdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FEntityStatePDU](#entity-state-pdu).|

[Back to Top](#entity-state-pdu)

---

### ToOpenDIS

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS EntityStatePdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FEntityStatePDU](#entity-state-pdu).|

[Back to Top](#entity-state-pdu)

---

### Operator=

```cpp
FEntityStatePDU& operator= 
(
	FEntityStateUpdatePDU EntityStateUpdatePDUIn
)
```

Converts an [FEntityStateUpdatePDU](#./EntityStateUpdatePDU) struct to an [FEntityStatePDU](#entity-state-pdu) struct.

|Parameter|Description|
|---|---|
|EntityStateUpdatePDUIn|The [FEntityStateUpdatePDU](#entity-state-update-pdu) to convert.|

|Returns|
|---|
|The converted [FEntityStatePDU](#entity-state-pdu) struct.|

[Back to Top](#entity-state-pdu)

---