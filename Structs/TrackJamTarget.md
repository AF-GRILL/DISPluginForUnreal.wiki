# Track Jam Target

Container for Emission System Track Jam Target information.

```cpp
struct FTrackJamTarget
```

[Back to Top](#track-jam-target)

---

## Members

|Type|Name|Description|
|---:|---|---|
|uint8|[BeamID](#beamid)|The Beam Identifier shall be Beam ID number of the emitter beam for which the jamming emission is intended.|
|uint8|[EmitterID](#emitterid)|The Emitter Identifier shall be the Emitter ID number of the emitter for which the jamming emission is intended.|
|[FEntityID](./EntityID.md)|[TrackJam](#trackjam)|This field shall identify the targets in an emitter track or emitters a system is attempting to jam.|

[Back to Top](#track-jam-target)

---

## Constructors

|Name|Description|
|---|---|
|[FTrackJamTarget](#ftrackjamtarget)()|Default constructor|
|[FTrackJamTarget](#ftrackjamtarget-1)([DIS::TrackJamTarget](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1TrackJamTarget.html) TrackJamTarget)|Constructor that takes an OpenDIS Track Jam Target struct.|

[Back to Top](#track-jam-target)

## Functions

|Return|Name|Description|
|---:|---|---|
|[DIS::TrackJamTarget](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1TrackJamTarget.html)|[ToOpenDIS](#toopendis)()|Conversion to an OpenDIS TrackJamTarget struct|

---

## Details

### BeamID

```cpp
uint8 BeamID
```

The Beam Identifier shall be Beam ID number of the emitter beam for which the jamming emission is intended.

Category: `GRILL DIS|Structs`

[Back to Top](#track-jam-target)

---

### EmitterID

```cpp
uint8 EmitterID
```

The Emitter Identifier shall be the Emitter ID number of the emitter for which the jamming emission is intended.

Category: `GRILL DIS|Structs`

[Back to Top](#track-jam-target)

---

### TrackJam

```cpp
FEntityID TrackJam
```

This field shall identify the targets in an emitter track or emitters a system is attempting to jam.

Category: `GRILL DIS|Structs`

[Back to Top](#track-jam-target)

---

### FTrackJamTarget

```cpp
FTrackJamTarget()
```

Default constructor.

[Back to Top](#track-jam-target)

---

### FTrackJamTarget

```cpp
FTrackJamTarget(DIS::TrackJamTarget TrackJamTarget)
```

Constructor that takes in the OpenDIS TrackJamTarget struct

|Parameter|Description|
|---|---|
|TrackJamTarget|The OpenDIS TrackJamTarget struct to convert to an [FTrackJamTarget](#track-jam-target) struct.|

[Back to Top](#track-jam-target)

---

### ToOpenDIS

```cpp
DIS::EmitterSystem ToOpenDIS()
```

Conversion to an OpenDIS TrackJamTarget struct.

|Returns|
|---|
|The OpenDIS TrackJamTarget struct of this [FTrackJamTarget](#track-jam-target).|

[Back to Top](#track-jam-target)

---
