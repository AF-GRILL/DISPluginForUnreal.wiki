# Beam Data

Container for Beam Data information.

```cpp
struct FBeamData
```

[Back to Top](#beam-data)

---

## Members

|Type|Name|Description|
|---:|---|---|
|float|[BeamAzimuthCenter](#beamazimuthcenter)|Specifies the beam azimuth an elevation centers and corresponding half-angles to describe the scan volume.|
|float|[BeamAzimuthSweep](#beamazimuthsweep)|Specifies the beam azimuth sweep to determine scan volume.|
|float|[BeamElevationCenter](#beamelevationcenter)|Specifies the beam elevation center to determine scan volume.|
|float|[BeamElevationSweep](#beamelevationsweep)|Specifies the beam elevation sweep to determine scan volume.|
|float|[BeamSweepSync](#beamsweepsync)|This field is provided to allow a receiver to synchronize its regenerated scan pattern to that of the emitter. This field when employed shall specify the percentage of time a scan is through its pattern from its origin.|

[Back to Top](#beam-data)

---

## Constructors

|Name|Description|
|---|---|
|[FBeamData](#fbeamdata)()|Default constructor|
|[FBeamData](#fbeamdata-1)([DIS::BeamData](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1BeamData.html) BeamData)|Constructor that takes an OpenDIS Beam Data struct.|

[Back to Top](#beam-data)

## Functions

|Return|Name|Description|
|---:|---|---|
|[DIS::BeamData](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1BeamData.html)|[ToOpenDIS](#toopendis)()|Conversion to an OpenDIS BeamData struct|

---

## Details

### BeamAzimuthCenter

```cpp
float BeamAzimuthCenter
```

Specifies the beam azimuth an elevation centers and corresponding half-angles to describe the scan volume.

Category: `GRILL DIS|Structs`

[Back to Top](#beam-data)

---

### BeamAzimuthSweep

```cpp
float BeamAzimuthSweep
```

Specifies the beam azimuth sweep to determine scan volume.

Category: `GRILL DIS|Structs`

[Back to Top](#beam-data)

---

### BeamElevationCenter

```cpp
float BeamElevationCenter
```

Specifies the beam elevation center to determine scan volume.

Category: `GRILL DIS|Structs`

[Back to Top](#beam-data)

---

### BeamElevationSweep

```cpp
float BeamElevationSweep
```

Specifies the beam elevation sweep to determine scan volume.

Category: `GRILL DIS|Structs`

[Back to Top](#beam-data)

---

### BeamSweepSync

```cpp
float BeamSweepSync
```

This field is provided to allow a receiver to synchronize its regenerated scan pattern to that of the emitter. This field when employed shall specify the percentage of time a scan is through its pattern from its origin.

Category: `GRILL DIS|Structs`

[Back to Top](#beam-data)

---

### FBeamData

```cpp
FBeamData()
```

Default constructor.

[Back to Top](#beam-data)

---

### FBeamData

```cpp
FBeamData(DIS::BeamData BeamData)
```

Constructor that takes in the OpenDIS BeamData struct

|Parameter|Description|
|---|---|
|BeamData|The OpenDIS BeamData struct to convert to an [FBeamData](#beam-data) struct.|

[Back to Top](#beam-data)

---

### ToOpenDIS

```cpp
DIS::BeamData ToOpenDIS()
```

Conversion to an OpenDIS BeamData struct.

|Returns|
|---|
|The OpenDIS BeamData struct of this [FBeamData](#beam-data).|

[Back to Top](#beam-data)

---
