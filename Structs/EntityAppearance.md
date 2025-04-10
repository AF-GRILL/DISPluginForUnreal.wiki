# Entity Appearance

Container for Entity Appearance information. This record is related to Platforms of the Air Domain.

```cpp
struct FEntityAppearance
```

[Back to Top](#entity-appearance)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[EEntityDamage](../Enums/EntityDamage)|[Damage](#damage)|Describes the damaged appearance of an entity|
|bool|[FirePowerKilled](#fire-power-killed)|Describes the visual effects characteristic of Fire-power kills|
|int|[HatchState](#hatch-state)|Describes the state of the hatch|
|bool|[IsDeactivated](#is-deactivated)|Describes the state if a platform|
|bool|[IsEngineSmoking](#is-engine-smoking)|Describes whether or not the engine is emitting smoke|
|bool|[IsFlaming](#is-flaming)|Describes whether flames are rising from an entity|
|bool|[IsFrozen](#is-frozen)|Describes the Frozen status of a platform|
|bool|[IsLandingGearExtended](#is-landing-gear-extended)|Describes whether the landing gear is wholly retracted or extended|
|bool|[IsSmoking](#is-smoking)|Describes status or location of smoke emanating from an entity|
|bool|[LightCollision](#light-collision)|Describes whether anti-collision lights are on or off|
|bool|[LightPrimary](#light-primary)|Describes whether landing lights are on or off|
|bool|[LightSecondary](#light-secondary)|Describes whether navigation lights are on or off|
|bool|[MobilityKilled](#mobility-killed)|Describes visual effects characteristic of Mobility Kills|
|[EPaintScheme]|[PaintScheme](#paint-scheme)|Describes the paint scheme of the entity|
|int32|[RawVal](#raw-val)|The raw value describing the Entity's Appearance|
|int|[Trailing](#trailing)|Describes the size of trailing effects from an entity. Trailing effects include dust clouds for land platforms, wakes for surface platforms, rocket flames for guided munitions, contrails and ionization trails for air platforms, etc.|

[Back to Top](#entity-appearance)

---

## Constructors

|Name|Description|
|---|---|
|[FEntityAppearance](#fentityappearance)()|Default constructor|
|[FEntityAppearance](#fentityappearance-1)(uint32 val)|Constructor that takes in the entity appearance as an unsigned integer.|

## Functions

|Return|Name|Description|
|---:|---|---|
|int|[getField](#get-field)(uint32 val, int mask, int pos)|Gets the bit at the given position of the given value using the given mask.|
|bool|[getField](#get-field-1)(uint32 val, int pos)|Gets the bit at the given position of the given value.|
|int32|[UpdateValue](#update-value)()|Updates [RawVal](#raw-val) based on the current variable conditions.|

[Back to Top](#entity-appearance)

---

## Details

### Damage

```cpp
EEntityDamage Damage = EEntityDamage::NoDamage
```

Describes the damaged appearance of an entity

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### Fire Power Killed

```cpp
bool FirePowerKilled = false
```

Describes the visual effects characteristic of Fire-power kills

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### Hatch State

```cpp
int HatchState = 0
```

Describes the state of the hatch

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### Is Deactivated

```cpp
bool IsDeactivated = false
```

Describes the state if a platform

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### Is Engine Smoking

```cpp
bool IsEngineSmoking = false
```

Describes whether or not the engine is emitting smoke

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### Is Flaming

```cpp
bool IsFlaming = false
```

Describes whether flames are rising from an entity

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### Is Frozen

```cpp
bool IsFrozen = false
```

Describes the Frozen status of a platform

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### Is Landing Gear Extended

```cpp
bool IsLandingGearExtended = false
```

Describes whether the landing gear is wholly retracted or extended

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### Is Smoking

```cpp
bool IsSmoking = false
```

Describes status or location of smoke emanating from an entity

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### Light Collision

```cpp
bool LightCollision = false
```

Describes whether anti-collision lights are on or off

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### Light Primary

```cpp
bool LightPrimary = false
```

Describes whether landing lights are on or off

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### Light Secondary

```cpp
bool LightSecondary = false
```

Describes whether navigation lights are on or off

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### Mobility Killed

```cpp
bool MobilityKilled = false
```

Describes visual effects characteristic of Mobility Kills

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### Paint Scheme

```cpp
EPaintScheme PaintScheme = false
```

Describes the paint scheme of the entity

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### Raw Val

```cpp
int32 RawVal = 0
```

The raw value describing the Entity's Appearance

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### Trailing

```cpp
int Trailing = 0
```

Describes the size of trailing effects from an entity. Trailing effects include dust clouds for land platforms, wakes for surface platforms, rocket flames for guided munitions, contrails and ionization trails for air platforms, etc.

Category: `GRILL DIS|Structs`

[Back to Top](#entity-appearance)

---

### FEntityAppearance

```cpp
FEntityAppearance()
```

Default constructor

[Back to Top](#entity-appearance)

---

### FEntityAppearance

```cpp
FEntityAppearance
(
  uint32 val
)
```

Constructor that takes in the entity appearance as an unsigned integer.

|Parameter|Description|
|---|---|
|val|The entity appearance as an unsigned integer.|

[Back to Top](#entity-appearance)

---

### Get Field

```cpp
static int getField
(
  uint32 val,
  int mask,
  int pos
)
```

Constructor that takes in the entity appearance as an unsigned integer.

|Parameter|Description|
|---|---|
|val|The value to get the bit position from.|
|mask|The mask to apply to the position.|
|pos|The position of the bit to get.|

|Returns|
|The integer value of the masked bits at the given position|

[Back to Top](#entity-appearance)

---

### Get Field

```cpp
static bool getField
(
  uint32 val,
  int pos
)
```

Constructor that takes in the entity appearance as an unsigned integer.

|Parameter|Description|
|---|---|
|val|The value to get check the specific bit of.|
|pos|The position of the bit to check.|

|Returns|
|Whether or not the bit at the given position is set|

[Back to Top](#entity-appearance)

---

### Update Value

```cpp
int32 UpdateValue()
```

Updates [RawVal](#raw-val) based on the current variable conditions.

|Returns|
|The updated [RawVal](#raw-val).|

[Back to Top](#entity-appearance)

---
