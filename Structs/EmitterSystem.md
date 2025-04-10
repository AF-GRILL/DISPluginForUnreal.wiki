# Emitter System

Container for Emitter System information.

```cpp
struct FEmitterSystem
```

[Back to Top](#emitter-system)

---

## Members

|Type|Name|Description|
|---:|---|---|
|uint8|[EmitterIDNumber](#emitteridnumber)|This field shall specify the emitter identification number for a specific emitter system.|
|int32|[EmitterName](#emittername)|This field shall specify the emitter name for a particular emitter.|
|[EEmitterSystemFunction](../Enums/EmitterSystemFunction)|[Function](#function)|This field shall specify the function for a particular emitter.  This field is intended to help receiving entities determine if the Electromagnetic Emission PDU is of interest to the systems simulated by that entity.|

[Back to Top](#emitter-system)

---

## Constructors

|Name|Description|
|---|---|
|[FEmitterSystem](#femittersystem)()|Default constructor|
|[FEmitterSystem](#femittersystem-1)([DIS::EmitterSystem](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EmitterSystem.html) EmitterSystem)|Constructor that takes an OpenDIS Emitter System struct.|

[Back to Top](#emitter-system)

## Functions

|Return|Name|Description|
|---:|---|---|
|[DIS::EmitterSystem](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EmitterSystem.html)|[ToOpenDIS](#toopendis)()|Conversion to an OpenDIS EmitterSystem struct|

---

## Details

### EmitterIDNumber

```cpp
uint8 EmitterIDNumber
```

This field shall specify the emitter identification number for a specific emitter system.

Category: `GRILL DIS|Structs`

[Back to Top](#emitter-system)

---

### EmitterName

```cpp
int32 EmitterName
```

This field shall specify the emitter name for a particular emitter.

Category: `GRILL DIS|Structs`

Range: [0, 65535]

[Back to Top](#emitter-system)

---

### Function

```cpp
EEmitterSystemFunction Function
```

This field shall specify the function for a particular emitter.  This field is intended to help receiving entities determine if the Electromagnetic Emission PDU is of interest to the systems simulated by that entity.

Category: `GRILL DIS|Structs`

[Back to Top](#emitter-system)

---

### FEmitterSystem

```cpp
FEmitterSystem()
```

Default constructor.

[Back to Top](#emitter-system)

---

### FEmitterSystem

```cpp
FEmitterSystem(DIS::EmitterSystem EmitterSystem)
```

Constructor that takes in the OpenDIS EmitterSystem struct

|Parameter|Description|
|---|---|
|EmitterSystem|The OpenDIS EmitterSystem struct to convert to an [FEmitterSystem](#emitter-system) struct.|

[Back to Top](#emitter-system)

---

### ToOpenDIS

```cpp
DIS::EmitterSystem ToOpenDIS()
```

Conversion to an OpenDIS EmitterSystem struct.

|Returns|
|---|
|The OpenDIS EmitterSystem struct of this [FEmitterSystem](#emitter-system).|

[Back to Top](#emitter-system)

---
