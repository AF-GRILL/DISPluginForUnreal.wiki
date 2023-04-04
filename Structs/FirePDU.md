# Fire PDU

Struct container for all information that is contained inside of a DIS Fire PDU.

```cpp
struct FFirePDU
    : public FWarfareFamilyPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/FirePdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1FirePdu.html)
* [PDUs/WarfareFamily/GRILL_WarfareFamilyPDU.h](#./WarfareFamilyPDU)

[Back to Top](#fire-pdu)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FBurstDescriptor](#./BurstDescriptor)|[BurstDescriptor](#burstdescriptor)|Description of the detonation in the form of a munition descriptor, an explosion descriptor, or an expendable descriptor|
|[FEventID](#./EventID)|[EventID](#eventid)|The event ID from the originating Fire PDU if one exist, otherwise the event number shall be 0.|
|int32|[FireMissionIndex](#firemissionindex)|The index number of the fire mission.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[Location](#location)|The location from which the munition was launched in world coordinates in float-precision.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<double\>|[LocationDouble](#locationdouble)|The location from which the munition was launched in world coordinates in double-precision.|
|[FEntityID](#./EntityID)|[MunitionEntityID](#munitionentityid)|The ID of the munition or expendable entity.|
|float|[Range](#range)|The range that an entity's fire control system has assumed in computing the fire control solution in meters. For systems where the range is unknown, range shall be 0|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[Velocity](#velocity)|The velocity of the fired munition at the point when the issuing simulation application intends the externally visable effects of the launch to first become apparent represented in world coordinates in meters per second.|

[Back to Top](#fire-pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FFirePDU](#ffirepdu)()|Default constructor|

## Destructors
|Name|Description|
|---|---|
|[~FFirePDU](#~ffirepdu)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)([DIS::FirePdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1FirePdu.html)* FirePDUIn)|Converts an OpenDIS FirePdu struct to an [FFirePDU](#fire-pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for an [FFirePDU](#fire-pdu) struct to be sent out with a UDP send socket.|
||[ToOpenDIS](#toopendis)([DIS::FirePdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1FirePdu.html)& FirePDUOut)|Conversion to OpenDIS FirePdu struct|

[Back to Top](#fire-pdu)

---

## Details

### BurstDescriptor

```cpp
FBurstDescriptor BurstDescriptor
```

Description of the detonation in the form of a munition descriptor, an explosion descriptor, or an expendable descriptor

Category: `GRILL DIS|Structs|PDUs|Fire`

[Back to Top](#fire-pdu)

---

### EventID

```cpp
FEventID EventID
```

The event ID from the originating Fire PDU if one exist, otherwise the event number shall be 0.

Category: `GRILL DIS|Structs|PDUs|Fire`

[Back to Top](#fire-pdu)

---

### FireMissionIndex

```cpp
int32 FireMissionIndex
```

The index number of the fire mission

Category: `GRILL DIS|Structs|PDUs|Fire`

[Back to Top](#fire-pdu)

---

### Location

```cpp
FVector Location
```

The location of the detonation in world coordinates in float-precision.

Category: `GRILL DIS|Structs|PDUs|Fire`

[Back to Top](#fire-pdu)

---

### LocationDouble

```cpp
TArray<double> LocationDouble
```

The location of the detonation in world coordinates in double-precision.

[Back to Top](#fire-pdu)

---

### MunitionEntityID

```cpp
FEntityID MunitionEntityID
```

The ID of the munition or expendable entity.

Category: `GRILL DIS|Structs|PDUs|Fire`

[Back to Top](#fire-pdu)

---

### Range

```cpp
float Range
```

The range that an entity's fire control system has assumed in computing the fire control solution in meters. For systems where the range is unknown, range shall be 0

[Back to Top](#fire-pdu)

---

### Velocity

```cpp
FVector Velocity
```

The velocity of the fired munition at the point when the issuing simulation
application intends the externally visable effects of the launch to first become
apparent represented in world coordinates in meters per second.

Category: `GRILL DIS|Structs|PDUs|Fire`

[Back to Top](#fire-pdu)

---

### FFirePDU

```cpp
FFirePDU() : FWarfareFamilyPDU()
```

Default constructor.

[Back to Top](#fire-pdu)

---

### ~FFirePDU

```cpp
virtual ~FFirePDU()
```

Default destructor.

[Back to Top](#fire-pdu)

---

### SetupFromOpenDIS

```cpp
void SetupFromOpenDIS
(
	DIS::FirePdu* FirePDUIn
)
```

Converts an OpenDIS FirePdu struct to an [FFirePDU](#fire-pdu) struct.

|Parameter|Description|
|---|---|
|FirePDUIn|The OpenDIS FirePdu struct to convert.|

[Back to Top](#fire-pdu)

---

### ToBytes

```cpp
void ToOpenDIS
(
	DIS::FirePdu& FirePDUOut
)
```

Conversion to an array of bytes. Allows for an [FFirePDU](#fire-pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|FirePDUOut|The OpenDIS FirePdu struct representation of this [FFirePDU](#fire-pdu).|

[Back to Top](#fire-pdu)

---

### ToOpenDIS

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS FirePdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FFirePDU](#fire-pdu).|

[Back to Top](#fire-pdu)

---