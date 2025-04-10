# Timestamp

Container for DIS PDU Timestamp information

```cpp
struct FTimestamp
```

[Back to Top](#timestamp)

---

## Members

|Type|Name|Description|
|---:|---|---|
|int32|[Milliseconds](#milliseconds)|The milliseconds that have elapsed since the beginning of the current second|
|int32|[Minutes](#minutes)|The minutes that have elapsed since the beginning of the current hour|
|int32|[Seconds](#seconds)|The seconds that have elapsed since the beginning of the current minute|
|private float|[timeConversion](#timeconversion)|The conversion value to use when converting the received DIS PDU timestamp value to/from seconds|
|[ETimestampFormat](../Enums/TimestampFormat)|[TimestampFormat](#timestampformat)|The format that this timestamp is represented in|

[Back to Top](#timestamp)

---

## Constructors

|Name|Description|
|---|---|
|[FTimestamp](#ftimestamp)()|Default constructor|
|[FTimestamp](#ftimestamp-1)(unsigned int Timestamp)|Constructor that takes in an unsigned int|

## Functions

|Return|Name|Description|
|---:|---|---|
|unsigned int|[ToOpenDIS](#toopendis)()|Conversion to unsigned int|

[Back to Top](#timestamp)

---

## Details

### Milliseconds

```cpp
int32 Milliseconds
```

The milliseconds that have elapsed since the beginning of the current second

Category: `GRILL DIS|Structs`

Range: [0, 999]

[Back to Top](#timestamp)

---

### Minutes

```cpp
int32 Minutes
```

The minutes that have elapsed since the beginning of the current hour

Category: `GRILL DIS|Structs`

Range: [0, 59]

[Back to Top](#timestamp)

---

### Seconds

```cpp
int32 Seconds
```

The seconds that have elapsed since the beginning of the current minute

Category: `GRILL DIS|Structs`

Range: [0, 59]

[Back to Top](#timestamp)

---

### timeConversion

```cpp
private float timeConversion = (3600.f / pow(2, 31))
```

The conversion value to use when converting the received DIS PDU timestamp value to/from seconds

Category: `GRILL DIS|Structs`

[Back to Top](#timestamp)

---

### TimestampFormat

```cpp
ETimestampFormat TimestampFormat
```

The format that this timestamp is represented in

Category: `GRILL DIS|Structs`

[Back to Top](#timestamp)

---

### FTimestamp

```cpp
FTimestamp()
```

Default constructor

[Back to Top](#timestamp)

---

### FTimestamp

```cpp
FTimestamp
(
	unsigned int Timestamp
)
```

Constructor that takes in the OpenDIS EntityID struct

|Parameter|Description|
|---|---|
|Timestamp|The unsigned int to convert to an [FTimestamp](#timestamp) struct.|

[Back to Top](#timestamp)

---

### ToOpenDIS

```cpp
unsigned int ToOpenDIS() const
```

Conversion to an unsigned int.

|Returns|
|---|
|The unsigned int representation of this [FTimestamp](#timestamp).|

[Back to Top](#timestamp)

---
