# Designator PDU

Struct container for all information that is contained inside of a DIS Designator PDU.

```cpp
struct FDesignatorPDU 
    : public FDistributedEmissionsFamilyPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/DesignatorPdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1DesignatorPdu.html)
* [PDUs/DistributedEmissionsFamily/GRILL_DistributedEmissionsFamilyPDU.h](./DistributedEmissionsFamilyPDU)

[Back to Top](#designator-pdu)

---

## Members

|Type|Name|Description|
|---:|---|---|
|int32|[CodeName](#code-name)|This field shall identify the code name for the designator system.|
|[EDeadReckoningAlgorithm](../Enums/DeadReckoningAlgorithm)|[DeadReckoningAlgorithm](#dead-reckoning-algorithm)|This field will be used to provide parameters for dead reckoning the position of the designator spot.|
|[FEntityID](./EntityID)|[DesignatedEntityID](#designated-entity-id)|The site, application, and unique identifier for the entity that is currently being designated.|
|[FEntityID](./EntityID)|[DesignatingEntityID](#designating-entity-id)|The site, application, and unique identifier for the entity that is positioning the designator.|
|int32|[DesignatorCode](#designator-code)|This field shall identify the designator code being used by the designating entity.|
|float|[DesignatorPower](#designator-power)|This field shall identify the designator output power in watts.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[DesignatorSpotLocation](#designator-spot-location)|This field shall identify the location of the designator spot with respect to the world coordinate system.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[DesignatorSpotWrtDesignated](#designator-spot-wrt-designated)|This field shall specify the location of the designator spot with respect to the designated entity's coordinate system when the spot is on an entity. If the Designated Entity is D-SPOT_NO_ENTITY, then this field shall contain the location [0, 0, 0].|
|float|[DesignatorWavelength](#designator-wavelength)|This field shall identify the designator wavelength in units of microns.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[EntityLinearAcceleration](#entity-linear-acceleration)|This field shall specify the designator spot's linear acceleration.|
|int32|[Padding1](#padding-1)|Padding.|
|uint8|[Padding2](#padding-2)|Padding.|

[Back to Top](#designator-pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FDesignatorPDU](#fdesignatorpdu)()|Default constructor|

## Destructors

|Name|Description|
|---|---|
|[~FDesignatorPDU](#fdesignatorpdu-1)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)(const [DIS::DesignatorPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1DesignatorPdu.html)& DesignatorPDUIn)|Converts an OpenDIS DesignatorPdu struct to an [FDesignatorPDU](#designator-pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for an [FDesignatorPDU](#designator-pdu) struct to be sent out with a UDP send socket.|
||[ToOpenDIS](#toopendis)([DIS::ElectromagneticEmissionBeamData](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1ElectromagneticEmissionBeamData.html)& out)|Conversion to OpenDIS DesignatorPdu struct|

[Back to Top](#designator-pdu)

---

## Details

### Code Name

```cpp
int32 CodeName = 0
```

This field shall identify the code name for the designator system.

Category: `GRILL DIS|Structs|PDUs|Designator`

[Back to Top](#designator-pdu)

---

### Dead Reckoning Algorithm

```cpp
EDeadReckoningAlgorithm DeadReckoningAlgorithm = EDeadReckoningAlgorithm::Static
```

This field will be used to provide parameters for dead reckoning the position of the designator spot.

Category: `GRILL DIS|Structs|PDUs|Designator`

[Back to Top](#designator-pdu)

---

### Designated Entity ID

```cpp
FEntityID DesignatedEntityID
```

The site, application, and unique identifier for the entity that is currently being designated.

Category: `GRILL DIS|Structs|PDUs|Designator`

[Back to Top](#designator-pdu)

---

### Designating Entity ID

```cpp
FEntityID DesignatingEntityID
```

The site, application, and unique identifier for the entity that is positioning the designator.

Category: `GRILL DIS|Structs|PDUs|Designator`

[Back to Top](#designator-pdu)

---

### Designator Code

```cpp
int32 DesignatorCode = 0
```

This field shall identify the designator code being used by the designating entity.

Category: `GRILL DIS|Structs|PDUs|Designator`

[Back to Top](#designator-pdu)

---

### Designator Power

```cpp
float DesignatorPower = 0
```

This field shall identify the designator output power in watts.

Category: `GRILL DIS|Structs|PDUs|Designator`

[Back to Top](#designator-pdu)

---

### Designator Spot Location

```cpp
FVector DesignatorSpotLocation
```

This field shall identify the location of the designator spot with respect to the world coordinate system.

Category: `GRILL DIS|Structs|PDUs|Designator`

[Back to Top](#designator-pdu)

---

### Designator Spot Wrt Designated

```cpp
FVector DesignatorSpotWrtDesignated
```

This field shall specify the location of the designator spot with respect to the designated entity's coordinate system when the spot is on an entity. If the Designated Entity is D-SPOT_NO_ENTITY, then this field shall contain the location [0, 0, 0].

Category: `GRILL DIS|Structs|PDUs|Designator`

[Back to Top](#designator-pdu)

---

### Designator Wavelength

```cpp
float DesignatorWavelength = 0
```

This field shall identify the designator wavelength in units of microns.

Category: `GRILL DIS|Structs|PDUs|Designator`

[Back to Top](#designator-pdu)

---

### Entity Linear Acceleration

```cpp
FVector EntityLinearAcceleration
```

This field shall specify the designator spot's linear acceleration.

Category: `GRILL DIS|Structs|PDUs|Designator`

[Back to Top](#designator-pdu)

---

### Padding 1

```cpp
int32 Padding1 = 0
```

Padding

Category: `GRILL DIS|Structs|PDUs|Designator`

[Back to Top](#designator-pdu)

---

### Padding 2

```cpp
uint8 Padding2 = 0
```

Padding

Category: `GRILL DIS|Structs|PDUs|Designator`

[Back to Top](#designator-pdu)

---

### FDesignatorPDU

```cpp
FDesignatorPDU() 
    : FDistributedEmissionsFamilyPDU()
```

Default constructor.

[Back to Top](#designator-pdu)

---

### ~FDesignatorPDU

```cpp
virtual ~FDesignatorPDU()
```

Default constructor.

[Back to Top](#designator-pdu)

---

### SetupFromOpenDIS

```cpp
SetupFromOpenDIS
(
    const DIS::DesignatorPdu& Data
)
```

Converts an OpenDIS DesignatorPdu struct to an [FDesignatorPDU](#designator-pdu) struct.

|Parameter|Description|
|---|---|
|Data|The OpenDIS DesignatorPdu struct to convert.|

[Back to Top](#designator-pdu)

---

### ToBytes

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS DesignatorPdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FDesignatorPDU](#designator-pdu).|

[Back to Top](#designator-pdu)

---

### ToOpenDIS

```cpp
void ToOpenDIS
(
    DIS::DesignatorPdu& out
)
```

Conversion to an array of bytes. Allows for an [FDesignatorPDU](#designator-pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|out|The OpenDIS DesignatorPdu struct representation of this [FDesignatorPDU](#designator-pdu).|

[Back to Top](#designator-pdu)

---
