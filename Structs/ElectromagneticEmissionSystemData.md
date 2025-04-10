# Electromagnetic Emission System Data

Struct container for all information that is contained inside of DIS Electromagnetic Emission System Data.

```cpp
struct FElectromagneticEmissionSystemData
```

[Back to Top](#electromagnetic-emission-system-data)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<[FElectromagneticEmissionBeamData](./ElectromagneticEmissionBeamData)\>|[BeamDataRecords](#beamdatarecords)|Variable length list of track/jam targets|
|int32|[EmissionsPadding](#emissionspadding)|Padding|
|[FEmitterSystem](./EmitterSystem)|[EmitterSystem](#emittersystem)|This field shall specify information about a particular emitter system.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[Location](#location)|This field shall specify the location of the antenna beam source with respect to the emitting entity's coordinate system.|
|uint8|[SystemDataLength](#systemdatalength)|This field shall specify the length of this emitter system's data.|

[Back to Top](#electromagnetic-emission-system-data)

---

## Constructors

|Name|Description|
|---|---|
|[FElectromagneticEmissionSystemData](#felectromagneticemissionsystemdata)()|Default constructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)(const [DIS::ElectromagneticEmissionSystemData](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1ElectromagneticEmissionSystemData.html)& Data)|Converts an OpenDIS ElectromagneticEmissionSystemData struct to an [FElectromagneticEmissionSystemData](#electromagnetic-emission-system-data) struct.|
|[DIS::ElectromagneticEmissionSystemData](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1ElectromagneticEmissionSystemData.html)|[ToOpenDIS](#toopendis)()|Conversion to OpenDIS ElectromagneticEmissionSystemData struct|

[Back to Top](#electromagnetic-emission-system-data)

---

## Details

### BeamDataRecords

```cpp
TArray<FElectromagneticEmissionBeamData> BeamDataRecords
```

Array of beam data records.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emission-system-data)

---

### EmissionsPadding

```cpp
int32 EmissionsPadding
```

Padding.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emission-system-data)

---

### EmitterSystem

```cpp
FEmitterSystem EmitterSystem
```

This field shall specify information about a particular emitter system.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emission-system-data)

---

### Location

```cpp
FVector Location
```

This field shall specify the location of the antenna beam source with respect to the emitting entity's coordinate system.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emission-system-data)

---

### SystemDataLength

```cpp
uint8 SystemDataLength
```

This field shall specify the length of this emitter system's data.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emission-system-data)

---

### FElectromagneticEmissionSystemData

```cpp
FElectromagneticEmissionSystemData() 
```

Default constructor.

[Back to Top](#electromagnetic-emission-system-data)

---

### SetupFromOpenDIS

```cpp
SetupFromOpenDIS
(
    const DIS::ElectromagneticEmissionBeamData& Data
)
```

Converts an OpenDIS ElectromagneticEmissionSystemData struct to an [FElectromagneticEmissionSystemData](#electromagnetic-emission-system-data) struct.

|Parameter|Description|
|---|---|
|Data|The OpenDIS ElectromagneticEmissionSystemData struct to convert.|

[Back to Top](#electromagnetic-emission-system-data)

---

### ToOpenDIS

```cpp
DIS::ElectromagneticEmissionSystemData ToOpenDIS()
```

Conversion to an array of bytes. Allows for an [FElectromagneticEmissionSystemData](#electromagnetic-emission-system-data) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|out|The OpenDIS ElectromagneticEmissionSystemData struct representation of this [FElectromagneticEmissionSystemData](#electromagnetic-emission-system-data).|

|Returns|
|---|
|The OpenDIS ElectromagneticEmissionSystemData struct.|

[Back to Top](#electromagnetic-emission-system-data)

---
