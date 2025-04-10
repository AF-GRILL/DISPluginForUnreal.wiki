# Articulation Parameters

Represents the specification of articulation parameters for movable parts and attached parts of a DIS entity

```cpp
struct FArticulationParameters
```

[Back to Top](#articulation-parameters)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FEntityType](./EntityType)|[AttachedPartType](#attachedparttype)|The type of the entity. Will only be utilized if the Parameter Type Designator is an attached part (1)|
|uint8|[ChangeIndicator](#changeindicator)|Indicates the change of any paramater for any articulated part. Increments by 1 for each change|
|int32|[ParameterType](#parametertype)|The type class (multiples of 32 in the range 1,024 - 4,294,967,264) and type metric (0 - 31) of the articulated part|
|[EVariableParameterRecordType](../Enums/VariableParameterRecordType)|[ParameterTypeDesignator](#parametertypedesignator)|Identification of whether the Parameter Type Record is for an articulated (0) or attached part (1) shall be designated by this field|
|float|[ParameterValue](#parametervalue)|The parameter value as defined by the ParameterType variable. Will only be utilized if the Parameter Type Designator is an articulated part (0)|
|int32|[PartAttachedTo](#partattachedto)|The ID of the part to which this part is attached|

[Back to Top](#articulation-parameters)

---

## Constructors

|Name|Description|
|---|---|
|[FArticulationParameters](#farticulationparameters)()|Default constructor|

## Functions

|Return|Name|Description|
|---:|---|---|
|[DIS::ArticulationParameter](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1ArticulationParameter.html)|[ToOpenDIS](#toopendis)()|Conversion to OpenDIS ArticulationParameter struct|

[Back to Top](#articulation-parameters)

---

## Details

### AttachedPartType

```cpp
FEntityType AttachedPartType
```

The type of the entity. Will only be utilized if the Parameter Type Designator is an attached part (1).

Category: `GRILL DIS|Structs`

[Back to Top](#articulation-parameters)

---

### ChangeIndicator

```cpp
uint8 ChangeIndicator
```

Indicates the change of any paramater for any articulated part. Increments by 1 for each change.

Category: `GRILL DIS|Structs`

[Back to Top](#articulation-parameters)

---

### ParameterType

```cpp
int32 ParamterType
```

The type class (multiples of 32 in the range 1,024 - 4,294,967,264) and type metric (0 - 31) of the articulated part.

Category: `GRILL DIS|Structs`

[Back to Top](#articulation-parameters)

---

### ParameterTypeDesignator

```cpp
EVariableParameterRecordType ParameterTypeDesignator
```

Category: `GRILL DIS|Structs`

Identification of the Parameter Type Record shall be designated by this field.

[Back to Top](#articulation-parameters)

---

### ParameterValue

```cpp
float ParameterValue
```

Category: `GRILL DIS|Structs`

The parameter value as defined by the ParameterType variable. Will only be utilized if the Parameter Type Designator is an articulated part (0).

[Back to Top](#articulation-parameters)

---

### PartAttachedTo

```cpp
int32 PartAttachedTo
```

Category: `GRILL DIS|Structs`

Range: [0, 65535]

The ID of the part to which this part is attached.

[Back to Top](#articulation-parameters)

---

### FArticulationParameters

```cpp
FArctiulationParameters()
```

Default constructor

[Back to Top](#articulation-parameters)

---

### ToOpenDIS

```cpp
DIS::ArticulationParameter ToOpenDIS() const
```

Conversion to OpenDIS ArticulationParameter struct.

|Returns|
|---|
|The OpenDIS ArticulationParameter struct representation of this [FArctiulationParameters](#articulation-parameters).|

[Back to Top](#articulation-parameters)

---
