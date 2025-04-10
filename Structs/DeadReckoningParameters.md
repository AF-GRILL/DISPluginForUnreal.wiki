# Dead Reckoning Parameters

Contains information for performing dead reckoning in the DIS standard.

```cpp
struct FDeadReckoningParameters
```

[Back to Top](#dead-reckoning-parameters)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[EDeadReckoningAlgorithm](../Enums/DeadReckoningAlgorithm)|[DeadReckoningAlgorithm](#dead-reckoning-algorithm)|The type of dead reackoning algorithm used by the entity (0 - 9).|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[EntityAngularVelocity](#entity-angular-velocity)|The entity's angular acceleration in radians per second about each of the entity's own coordinate axes. Positive acceleration is defined by the right hand rule.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[EntityLinearAcceleration](#entity-linear-acceleration)|The entity's linear acceleration in m/s^2 in either the World Coordinate System or the Entity's Coordinate System depending on the [DeadReckoningAlgorithm](#dead-reckoning-algorithm) field.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[OtherParameters](#other-parameters)|Field used to specify other dead reckoning parameters which are currently undefined.|

[Back to Top](#dead-reckoning-parameters)

---

## Constructors

|Name|Description|
|---|---|
|[FDeadReckoningParameters](#fdeadreckoningparameters)()|Default constructor|
|[FDeadReckoningParameters](#fdeadreckoningparameters-1)([DIS::DeadReckoningParameter](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1DeadReckoningParameter.html) DeadReckoningParameter)|Constructor that takes in an OpenDIS DeadReckoningParameter struct.|

## Functions

|Return|Name|Description|
|---:|---|---|
|[DIS::DeadReckoningParameter](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1DeadReckoningParameter.html)|[ToOpenDIS](#toopendis)()|Conversion to OpenDIS DeadReckoningParameter struct|

[Back to Top](#dead-reckoning-parameters)

---

## Details

### Dead Reckoning Algorithm

```cpp
EDeadReckoningAlgorithm DeadReckoningAlgorithm
```

The type of dead reackoning algorithm used by the entity (0 - 9).

Category: `GRILL DIS|Structs`

[Back to Top](#dead-reckoning-parameters)

---

### Entity Angular Velocity

```cpp
FVector EntityAngularVelocity
```

The entity's angular acceleration in radians per second about each of the entity's own coordinate axes. Positive acceleration is defined by the right hand rule.

Category: `GRILL DIS|Structs`

[Back to Top](#dead-reckoning-parameters)

---

### Entity Linear Acceleration

```cpp
FVector EntityLinearAcceleration
```

The entity's linear acceleration in m/s^2 in either the World Coordinate System or the Entity's Coordinate System depending on the [DeadReckoningAlgorithm](#dead-reckoning-algorithm) field.

Category: `GRILL DIS|Structs`

[Back to Top](#dead-reckoning-parameters)

---

### Other Parameters

```cpp
TArray<uint8> OtherParameters
```

Field used to specify other dead reckoning parameters which are currently undefined.

Category: `GRILL DIS|Structs`

[Back to Top](#dead-reckoning-parameters)

---

### FDeadReckoningParameters

```cpp
FDeadReckoningParameters()
```

Default constructor

[Back to Top](#dead-reckoning-parameters)

---

### FDeadReckoningParameters

```cpp
FDeadReckoningParameters(DIS::DeadReckoningParameter DeadReckoningParameter)
```

Constructor that takes in the OpenDIS DeadReckoningParameter struct

|Parameter|Description|
|---|---|
|DeadReckoningParameter|The OpenDIS DeadReckoningParameter struct to convert to an [FDeadReckoningParameters](#dead-reckoning-parameters) struct.|

[Back to Top](#dead-reckoning-parameters)

---

### ToOpenDIS

```cpp
DIS::DeadReckoningParameter ToOpenDIS() const
```

Conversion to OpenDIS DeadReckoningParameter struct.

|Returns|
|---|
|The OpenDIS DeadReckoningParameter struct representation of this [FDeadReckoningParameters](#dead-reckoning-parameters).|

[Back to Top](#dead-reckoning-parameters)

---
