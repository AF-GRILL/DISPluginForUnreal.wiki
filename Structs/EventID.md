# Event ID

Container for Event ID information. An Event ID is utilized to identify various events that occur in a DIS scenario.

```cpp
struct FEventID
```

[Back to Top](#event-id)

---

## Members

|Type|Name|Description|
|---:|---|---|
|int32|[Application](#application)|Each simulation application at a DIS site shall be assigned an application identifier unique within that site. No simulation application shall be assigned an id containin all zeros, (2e16-1), or (2e16-2). One or more simulation applications may reside in a single host computer.|
|int32|[EventNumber](#event-number)|A general purpose Identifier used to uniquely identify up to 65535 items.|
|int32|[Site](#site)|Each DIS site shall be assigned a unique Site Identifier. No site shall be assigned an ID containin all zero's, (2e16-1) or (2e16-2).|

[Back to Top](#event-id)

---

## Constructors

|Name|Description|
|---|---|
|[FEventID](#feventid-default)()|Default constructor|
|[FEventID](#feventid)([DIS::EventID](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EventID.html) EventID)|Constructor that takes in the OpenDIS EventID struct|

## Functions

|Return|Name|Description|
|---:|---|---|
|[DIS::EventID](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EventID.html)|[ToOpenDIS](#toopendis)()|Conversion to OpenDIS EventID struct|

[Back to Top](#event-id)

---

## Details

### Application

```cpp
int32 Application
```

Each simulation application at a DIS site shall be assigned an application identifier unique within that site. No simulation application shall be assigned an id containin all zeros, (2e16-1), or (2e16-2). One or more simulation applications may reside in a single host computer.

Category: `GRILL DIS|Structs`

Range: [0, 65535]

[Back to Top](#event-id)

---

### Event Number

```cpp
int32 EventNumber
```

A general purpose Identifier used to uniquely identify up to 65535 items.

Category: `GRILL DIS|Structs`

Range: [0, 65535]

[Back to Top](#event-id)

---

### Site

```cpp
int32 Site
```

Each DIS site shall be assigned a unique Site Identifier. No site shall be assigned an ID containin all zero's, (2e16-1) or (2e16-2).

Category: `GRILL DIS|Structs`

Range: [0, 65535]

[Back to Top](#event-id)

---

### FEventID (default)

```cpp
FEventID()
```

Default constructor

[Back to Top](#event-id)

---

### FEventID

```cpp
FEventID
(
	DIS::EventID EventID
)
```

Constructor that takes in the OpenDIS EventID struct

|Parameter|Description|
|---|---|
|EventID|The OpenDIS EventID struct to convert to an [FEventID](#event-id) struct.|

[Back to Top](#event-id)

---

### ToOpenDIS

```cpp
DIS::ClockTime ToOpenDIS() const
```

Conversion to OpenDIS EventID struct.

|Returns|
|---|
|The OpenDIS EventID struct representation of this [FEventID](#event-id).|

[Back to Top](#event-id)

---