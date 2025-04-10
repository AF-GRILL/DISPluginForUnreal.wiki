# Electromagnetic Emission Beam Data

Struct container for all information that is contained inside of DIS Electromagnetic Emission Beam Data.

```cpp
struct FElectromagneticEmissionBeamData
```

[Back to Top](#electromagnetic-emission-beam-data)

---

## Members

|Type|Name|Description|
|---:|---|---|
|uint8|[BeamDataLength](#beam-data-length)|This field shall specify the length of this beam's data (including track/jam information) in 32-bit words.|
|[EBeamFunction](../Enums/BeamFunction)|[BeamFunction](#beam-function)|The beam function of a particular beam|
|uint8|[BeamIDNumber](#beam-id-number)|This field shall specify a unique emitter database number assigned to differentiate between otherwise similar or identical emitter beams within an emitter system.|
|int32|[BeamParameterIndex](#beam-parameter-index)|This field shall specify a Beam Parameter Index number that shall be used by receiving entities in conjunction with the Emitter Name field to provide a pointer to the stored database parameters required to regenerate the beam.|
|[FFundamentalParameterData](./FundamentalParameterData)|[FundamentalParameterData](#fundamental-parameter-data)|This field shall specify dynamic parameters of the emitter|
|[EHighDensityTrackJam](../Enums/HighDensityTrackJam)|[HighDensityTrackJam](#high-density-track-jam)|This field shall be used to indicate whether or not the receiving simulation applications can assume that all targets, in the scan pattern which the sending emitter can track or jam, are being tracked or jammed respectively|
|int64|[JammingModeSequence](#jamming-mode-sequence)|This field shall be used to identify one or multiple jamming techniques being applied|
|int32|[Pad4](#pad4)|Padding.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<[FTrackJamTarget](./TrackJamTarget)\>|[TrackJamTargets](#track-jam-targets)|This field shall identify the targets in an emitter track or emitters a system is attempting to jam|

[Back to Top](#electromagnetic-emission-beam-data)

---

## Constructors

|Name|Description|
|---|---|
|[FElectromagneticEmissionBeamData](#felectromagneticemissionbeamdata)()|Default constructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)(const [DIS::ElectromagneticEmissionBeamData](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1ElectromagneticEmissionBeamData.html)& Data)|Converts an OpenDIS ElectromagneticEmissionBeamData struct to an [FElectromagneticEmissionBeamData](#electromagnetic-emission-beam-data) struct.|
||[ToOpenDIS](#toopendis)([DIS::ElectromagneticEmissionBeamData](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1ElectromagneticEmissionBeamData.html)& out)|Conversion to OpenDIS ElectromagneticEmissionBeamData struct|

[Back to Top](#electromagnetic-emission-beam-data)

---

## Details

### Beam Data Length

```cpp
uint8 BeamDataLength
```

This field shall specify a Beam Parameter Index number that shall be used by receiving entities in conjunction with the Emitter Name field to provide a pointer to the stored database parameters required to regenerate the beam.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emission-beam-data)

---

### Beam Function

```cpp
EBeamFunction BeamFunction
```

The beam function of a particular beam

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emission-beam-data)

---

### Beam ID Number

```cpp
uint8 BeamIDNumber
```

This field shall specify a unique emitter database number assigned to differentiate between otherwise similar or identical emitter beams within an emitter system.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emission-beam-data)

---

### Beam Parameter Index

```cpp
int32 BeamParameterIndex
```

This field shall specify a Beam Parameter Index number that shall be used by receiving entities in conjunction with the Emitter Name field to provide a pointer to the stored database parameters required to regenerate the beam.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

Range: [0, 65535]

[Back to Top](#electromagnetic-emission-beam-data)

---

### Fundamental Parameter Data

```cpp
FFundamentalParameterData FundamentalParameterData
```

This field shall specify dynamic parameters of the emitter.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emission-beam-data)

---

### High Density Track Jam

```cpp
EHighDensityTrackJam HighDensityTrackJam
```

This field shall be used to indicate whether or not the receiving simulation applications can assume that all targets, in the scan pattern which the sending emitter can track or jam, are being tracked or jammed respectively.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emission-beam-data)

---

### Jamming Mode Sequence

```cpp
int64 JammingModeSequence
```

This field shall be used to identify one or multiple jamming techniques being applied.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

Range: [0, 4294967295]

[Back to Top](#electromagnetic-emission-beam-data)

---

### Pad4

```cpp
int32 Pad4
```

Padding.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emission-beam-data)

---

### Track Jam Targets

```cpp
TArray<FTrackJamTarget> TrackJamTargets
```

This field shall identify the targets in an emitter track or emitters a system is attempting to jam.

Category: `GRILL DIS|Structs|PDUs|ElectromagneticEmissions`

[Back to Top](#electromagnetic-emission-beam-data)

---

### FElectromagneticEmissionBeamData

```cpp
FElectromagneticEmissionBeamData() 
```

Default constructor.

[Back to Top](#electromagnetic-emission-beam-data)

---

### SetupFromOpenDIS

```cpp
SetupFromOpenDIS
(
    const DIS::ElectromagneticEmissionBeamData& Data
)
```

Converts an OpenDIS ElectromagneticEmissionBeamData struct to an [FElectromagneticEmissionBeamData](#electromagnetic-emission-beam-data) struct.

|Parameter|Description|
|---|---|
|Data|The OpenDIS ElectromagneticEmissionBeamData struct to convert.|

[Back to Top](#electromagnetic-emission-beam-data)

---

### ToOpenDIS

```cpp
DIS::ElectromagneticEmissionBeamData ToOpenDIS()
```

Conversion to an array of bytes. Allows for an [FElectromagneticEmissionBeamData](#electromagnetic-emission-beam-data) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|out|The OpenDIS ElectromagneticEmissionBeamData struct representation of this [FElectromagneticEmissionBeamData](#electromagnetic-emission-beam-data).|

|Returns|
|---|
|The OpenDIS ElectromagneticEmissionBeamData struct.|

[Back to Top](#electromagnetic-emission-beam-data)

---
