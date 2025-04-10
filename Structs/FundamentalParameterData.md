# Fundamental Parameter Data

Container for Fundamental Parameter Data information.

```cpp
struct FFundamentalParameterData
```

[Back to Top](#fundamental-parameter-data)

---

## Members

|Type|Name|Description|
|---:|---|---|
|float|[BeamAzimuthCenter](#beamazimuthcenter)|Specifies the beam azimuth an elevation centers and corresponding half-angles to describe the scan volume.|
|float|[BeamAzimuthSweep](#beamazimuthsweep)|Specifies the beam azimuth sweep to determine scan volume.|
|float|[BeamElevationCenter](#beamelevationcenter)|Specifies the beam elevation center to determine scan volume.|
|float|[BeamElevationSweep](#beamelevationsweep)|Specifies the beam elevation sweep to determine scan volume.|
|float|[BeamSweepSync](#beamsweepsync)|This field is provided to allow a receiver to synchronize its regenerated scan pattern to that of the emitter. This field when employed shall specify the percentage of time a scan is through its pattern from its origin.|
|float|[EffectiveRadiatedPower](#effectiveradiatedpower)|Effective radiated power for the emission in DdBm. For a radar noise jammer, indicates the peak of the transmitted power.|
|float|[Frequency](#frequency)|Center frequency of the emission in hertz.|
|float|[FrequencyRange](#frequencyrange)|Bandwidth of the frequencies corresponding to the fequency field.|
|float|[PulseRepetitionFrequency](#pulserepetitionfrequency)|Average repetition frequency of the emission in hertz.|
|float|[PulseWidth](#pulsewidth)|Average pulse width  of the emission in microseconds.|

[Back to Top](#fundamental-parameter-data)

---

## Constructors

|Name|Description|
|---|---|
|[FFundamentalParameterData](#ffundamentalparameterdata)()|Default constructor|
|[FFundamentalParameterData](#ffundamentalparameterdata-1)([DIS::FundamentalParameterData](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1FundamentalParameterData.html) FundamentalParameterData)|Constructor that takes an OpenDIS Fundamental Parameter Data struct.|

[Back to Top](#fundamental-parameter-data)

## Functions

|Return|Name|Description|
|---:|---|---|
|[DIS::FundamentalParameterData](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1FundamentalParameterData.html)|[ToOpenDIS](#toopendis)()|Conversion to an OpenDIS FundamentalParameterData struct|

---

## Details

### BeamAzimuthCenter

```cpp
float BeamAzimuthCenter
```

Specifies the beam azimuth an elevation centers and corresponding half-angles to describe the scan volume.

Category: `GRILL DIS|Structs`

[Back to Top](#fundamental-parameter-data)

---

### BeamAzimuthSweep

```cpp
float BeamAzimuthSweep
```

Specifies the beam azimuth sweep to determine scan volume.

Category: `GRILL DIS|Structs`

[Back to Top](#fundamental-parameter-data)

---

### BeamElevationCenter

```cpp
float BeamElevationCenter
```

Specifies the beam elevation center to determine scan volume.

Category: `GRILL DIS|Structs`

[Back to Top](#fundamental-parameter-data)

---

### BeamElevationSweep

```cpp
float BeamElevationSweep
```

Specifies the beam elevation sweep to determine scan volume.

Category: `GRILL DIS|Structs`

[Back to Top](#fundamental-parameter-data)

---

### BeamSweepSync

```cpp
float BeamSweepSync
```

This field is provided to allow a receiver to synchronize its regenerated scan pattern to that of the emitter. This field when employed shall specify the percentage of time a scan is through its pattern from its origin.

Category: `GRILL DIS|Structs`

[Back to Top](#fundamental-parameter-data)

---

### EffectiveRadiatedPower

```cpp
float EffectiveRadiatedPower
```

Effective radiated power for the emission in DdBm. For a radar noise jammer, indicates the peak of the transmitted power.

Category: `GRILL DIS|Structs`

[Back to Top](#fundamental-parameter-data)

---

### Frequency

```cpp
float Frequency
```

Center frequency of the emission in hertz.

Category: `GRILL DIS|Structs`

[Back to Top](#fundamental-parameter-data)

---

### FrequencyRange

```cpp
float FrequencyRange
```

Bandwidth of the frequencies corresponding to the fequency field.

Category: `GRILL DIS|Structs`

[Back to Top](#fundamental-parameter-data)

---

### PulseRepetitionFrequency

```cpp
float PulseRepetitionFrequency
```

Average repetition frequency of the emission in hertz.

Category: `GRILL DIS|Structs`

[Back to Top](#fundamental-parameter-data)

---

### PulseWidth

```cpp
float PulseWidth
```

Average pulse width  of the emission in microseconds.

Category: `GRILL DIS|Structs`

[Back to Top](#fundamental-parameter-data)

---

### FFundamentalParameterData

```cpp
FFundamentalParameterData()
```

Default constructor.

[Back to Top](#fundamental-parameter-data)

---

### FFundamentalParameterData

```cpp
FFundamentalParameterData(DIS::FundamentalParameterData FundamentalParameterData)
```

Constructor that takes in the OpenDIS FundamentalParameterData struct

|Parameter|Description|
|---|---|
|FundamentalParameterData|The OpenDIS FundamentalParameterData struct to convert to an [FFundamentalParameterData](#fundamental-parameter-data) struct.|

[Back to Top](#fundamental-parameter-data)

---

### ToOpenDIS

```cpp
DIS::FundamentalParameterData ToOpenDIS()
```

Conversion to an OpenDIS FundamentalParameterData struct.

|Returns|
|---|
|The OpenDIS FundamentalParameterData struct of this [FFundamentalParameterData](#fundamental-parameter-data).|

[Back to Top](#fundamental-parameter-data)

---
