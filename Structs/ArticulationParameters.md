# ArticulationParameters

Articulation Parameters

```cpp
struct FArticulationParameters
```

[Back to Top](#articulationparameters)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FEntityType](EntityType)|[AttachedPartType](#attachedparttype)|The type of the entity. Will only be utilized if the Parameter Type Designator is an attached part (1)|
|int32|[ChangeIndicator](#changeindicator)|Indicates the change of any paramater for any articulated part. Increments by 1 for each change|
|int32|[ParameterType](#parametertype)|The type class (multiples of 32 in the range 1,024 - 4,294,967,264) and type metric (0 - 31) of the articulated part|
|int32|[ParameterTypeDesignator](#parametertypedesignator)|Identification of whether the Parameter Type Record is for an articulated (0) or attached part (1) shall be designated by this field|
|float|[ParameterValue](#parametervalue)|The parameter value as defined by the ParameterType variable. Will only be utilized if the Parameter Type Designator is an articulated part (0)|
|int32|[PartAttachedTo](#partattachedto)|The ID of the part to which this part is attached|

[Back to Top](#articulationparameters)

---

## Functions

||Name|Description|
|---:|---|---|
||[FArticulationParameters](#farticulationparameters)()|Default constructor|
|[DIS::ArticulationParameter](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1ArticulationParameter.html)|[ToOpenDIS](#toopendis)()|Conversion to OpenDIS ArticulationParameter struct|

[Back to Top](#articulationparameters)

---

## Details

### AttachedPartType

```cpp
FEntityType AttachedPartType
```

The type of the entity. Will only be utilized if the Parameter Type Designator is an attached part (1).

Category: `GRILL DIS|Structs`

[Back to Top](#articulationparameters)

---

### ChangeIndicator

```cpp
int32 ChangeIndicator
```

Indicates the change of any paramater for any articulated part. Increments by 1 for each change.

Category: `GRILL DIS|Structs`

Range: [0, 255]

[Back to Top](#articulationparameters)

---

### ParameterType

```cpp
int32 ParamterType
```

The type class (multiples of 32 in the range 1,024 - 4,294,967,264) and type metric (0 - 31) of the articulated part.

Category: `GRILL DIS|Structs`

[Back to Top](#articulationparameters)

---

### ParameterTypeDesignator

```cpp
int32 ParameterTypeDesignator
```

Identification of whether the Parameter Type Record is for an articulated (0) or attached part (1) shall be designated by this field.

Category: `GRILL DIS|Structs`

Range: [0, 1]

[Back to Top](#articulationparameters)

---

### ParameterValue

```cpp
float ParameterValue
```

The parameter value as defined by the ParameterType variable. Will only be utilized if the Parameter Type Designator is an articulated part (0).

Category: `GRILL DIS|Structs`

[Back to Top](#articulationparameters)

---

### PartAttachedTo

```cpp
int32 PartAttachedTo
```

The ID of the part to which this part is attached.

Category: `GRILL DIS|Structs`

Range: [0, 65535]

[Back to Top](#articulationparameters)

---

### FArticulationParameters

```cpp
FArctiulationParameters()
```

Default constructor

[Back to Top](#articulationparameters)

---

### ToOpenDIS

```cpp
DIS::ArticulationParameter ToOpenDIS() const
```

Conversion to OpenDIS ArticulationParameter struct.

[Back to Top](#articulationparameters)

---
