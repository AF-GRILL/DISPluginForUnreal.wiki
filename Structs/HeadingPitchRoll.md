# Heading Pitch Roll

Contains information for the 3-dimensional rotation values for heading, pitch, and roll.

```cpp
struct FHeadingPitchRoll
```

[Back to Top](#heading-pitch-roll)

---

## Members

|Type|Name|Description|
|---:|---|---|
|float|[Heading](#heading)|The heading (yaw) value.|
|float|[Pitch](#pitch)|The pitch value.|
|float|[Roll](#roll)|The roll value.|

[Back to Top](#heading-pitch-roll)

---

## Constructors

|Name|Description|
|---|---|
|[FHeadingPitchRoll](#fheadingpitchpoll-default)()|Default constructor|
|[FHeadingPitchRoll](#fheadingpitchpoll)(const float Heading, const float Pitch, const float Roll)|Constructor that takes in float-precision heading, pitch, and roll values|

[Back to Top](#heading-pitch-roll)

---

## Details

### Heading

```cpp
float Heading
```

The heading (yaw) value.

Category: `GRILL DIS|Structs`

[Back to Top](#heading-pitch-roll)

---

### Pitch

```cpp
float Pitch
```

The pitch value.

Category: `GRILL DIS|Structs`

[Back to Top](#heading-pitch-roll)

---

### Roll

```cpp
float Roll
```

The roll value.

Category: `GRILL DIS|Structs`

[Back to Top](#heading-pitch-roll)

---

### FHeadingPitchRoll (default)

```cpp
FHeadingPitchRoll()
```

Default constructor

[Back to Top](#heading-pitch-roll)

---

### FHeadingPitchRoll

```cpp
FHeadingPitchRoll
(
	const float Heading, 
	const float Pitch, 
	const float Roll
)
```

Constructor that takes in float-precision heading, pitch, and roll ECEF values

|Parameter|Description|
|---|---|
|Heading|The heading (yaw) value.|
|Pitch|The pitch value.|
|Roll|The roll value.|

[Back to Top](#heading-pitch-roll)

---