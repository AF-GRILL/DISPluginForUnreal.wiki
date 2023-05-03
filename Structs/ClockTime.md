# Clock Time

Represents time measurements for the DIS standard.

```cpp
struct FClockTime
```

[Back to Top](#clock-time)

---

## Members

|Type|Name|Description|
|---:|---|---|
|int32|[Hour](#hour)|This field shall specify the hours since 0000 hours January 1, 1970 UTC.|
|int64|[TimePastHour](#time-past-hour)|This field shall specify the time past the hour indicated in Hour field.|

[Back to Top](#clock-time)

---

## Constructors

|Name|Description|
|---|---|
|[FClockTime](#fclocktime)()|Default constructor|

## Functions

|Return|Name|Description|
|---:|---|---|
|[DIS::ClockTime](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1ClockTime.html)|[ToOpenDIS](#toopendis)()|Conversion to OpenDIS ClockTime struct|

[Back to Top](#clock-time)

---

## Details

### Hour

```cpp
int32 Hour
```

This field shall specify the hours since 0000 hours January 1, 1970 UTC.

Category: `GRILL DIS|Structs`

[Back to Top](#clock-time)

---

### Time Past Hour

```cpp
int64 TimePastHour
```

This field shall specify the time past the hour indicated in Hour field.

Category: `GRILL DIS|Structs`

Range: [0, 4294967295]

[Back to Top](#clock-time)

---

### FClockTime

```cpp
FClockTime()
```

Default constructor

[Back to Top](#clock-time)

---

### ToOpenDIS

```cpp
DIS::ClockTime ToOpenDIS() const
```

Conversion to OpenDIS ClockTime struct.

|Returns|
|---|
|The OpenDIS ClockTime struct representation of this [FClockTime](#clock-time).|

[Back to Top](#clock-time)

---
