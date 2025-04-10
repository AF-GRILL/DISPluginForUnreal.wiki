# Entity ID

Container for Entity ID information. Each Entity in a DIS exercise shall be assigned an Entity ID unique to the exercise.

```cpp
struct FEntityID
```

[Back to Top](#entity-id)

---

## Members

|Type|Name|Description|
|---:|---|---|
|int32|[Application](#application)|The Application ID.|
|int32|[Entity](#entity)|The Entity ID.|
|int32|[Site](#site)|The Site ID.|

[Back to Top](#entity-id)

---

## Constructors

|Name|Description|
|---|---|
|[FEntityID](#fentityid)()|Default constructor|
|[FEntityID](#fentityid-1)([DIS::EntityID](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EntityID.html) EntityID)|Constructor that takes in the OpenDIS EntityID struct|
|[FEntityID](#fentityid-2)(int32 SiteID, int32 ApplicationID, int32 EntityID)|Constructor that takes in site, application, and entity IDs|

## Functions

|Return|Name|Description|
|---:|---|---|
|uint64|[GetTypeHash](#gettypehash)(const [FEntityID](#entity-id)& other)|Converts an Entity ID to be usable as a hash.|
|[DIS::EntityID](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EntityID.html)|[ToOpenDIS](#toopendis)()|Conversion to OpenDIS EntityID struct|
|[FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/)|[ToString](#tostring)()|Conversion of an Entity ID to an [FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/).|
|uint64|[ToUInt64](#touint64)()|Conversion of an Entity ID to a uint64.|

## Operator Overloads

|Return|Name|Description|
|---:|---|---|
|bool|[operator==](#operator)(const [FEntityID](#entity-id) Other)|Overloads the == operator. Compares two Entity IDs to see if they are equal.|
|bool|[operator!=](#operator-1)(const [FEntityID](#entity-id) Other)|Overloads the != operator. Compares two Entity IDs to see if they are not equal.|
|bool|[operator<](#operator-2)(const [FEntityID](#entity-id) Other)|Overloads the < operator. Compares two Entity IDs to see if this Entity ID is less than the passed Entity ID.|
|bool|[operator>](#operator-3)(const [FEntityID](#entity-id) Other)|Overloads the > operator. Compares two Entity IDs to see if this Entity ID is greater than the passed Entity ID.|
|bool|[operator<=](#operator-4)(const [FEntityID](#entity-id) Other)|Overloads the <= operator. Compares two Entity IDs to see if this Entity ID is less than or equal to the passed Entity ID.|
|bool|[operator>=](#operator-5)(const [FEntityID](#entity-id) Other)|Overloads the >= operator. Compares two Entity IDs to see if this Entity ID is greater than or equal to the passed Entity ID.|

[Back to Top](#entity-id)

---

## Details

### Application

```cpp
int32 Application
```

The Application ID.

Category: `GRILL DIS|Structs`

Range: [0, 65535]

[Back to Top](#entity-id)

---

### Entity

```cpp
int32 Entity
```

The Entity ID.

Category: `GRILL DIS|Structs`

Range: [0, 65535]

[Back to Top](#entity-id)

---

### Site

```cpp
int32 Site
```

The Site ID.

Category: `GRILL DIS|Structs`

Range: [0, 65535]

[Back to Top](#entity-id)

---

### FEntityID

```cpp
FEntityID()
```

Default constructor

[Back to Top](#entity-id)

---

### FEntityID

```cpp
FEntityID
(
	DIS::EntityID EntityID
)
```

Constructor that takes in the OpenDIS EntityID struct

|Parameter|Description|
|---|---|
|EntityID|The OpenDIS EntityID struct to convert to an [FEntityID](#entity-id) struct.|

[Back to Top](#entity-id)

---

### FEntityID

```cpp
FEntityID
(
	int32 SiteID, 
	int32 ApplicationID, 
	int32 EntityID
)
```

Constructor that takes in site, application, and entity IDs

|Parameter|Description|
|---|---|
|SiteID|The Site ID.|
|ApplicationID|The Application ID.|
|EntityID|The Entity ID.|

[Back to Top](#entity-id)

---

### GetTypeHash

```cpp
friend uint32 GetTypeHash
(
	const FEntityID& other
)
```

Converts an Entity ID to be usable as a hash

|Parameter|Description|
|---|---|
|other|The Entity ID to get the hash of.|

|Returns|
|---|
|The uint32 hash of the given [FEntityID](#entity-id).|

[Back to Top](#entity-id)

---

### ToOpenDIS

```cpp
DIS::EntityID ToOpenDIS() const
```

Conversion to OpenDIS EntityID struct.

|Returns|
|---|
|The OpenDIS EntityID struct representation of this [FEntityID](#entity-id).|

[Back to Top](#entity-id)

---

### ToString

```cpp
FString ToString()
```

Conversion of an Entity ID to an [FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/).

|Returns|
|---|
|The string representation of this [FEntityID](#entity-id).|

[Back to Top](#entity-id)

---

### ToUInt64

```cpp
uint64 ToUInt64() const
```

Conversion of an Entity ID to a uint64.

|Returns|
|---|
|The uint64 representation of this [FEntityID](#entity-id).|

[Back to Top](#entity-id)

---

### operator==

```cpp
bool operator== 
(
	const FEntityID other
) const
```

Overloads the == operator. Compares two Entity IDs to see if they are equal.

|Parameter|Description|
|---|---|
|other|The [FEntityID](#entity-id) struct to compare this [FEntityID](#entity-id) struct to.|

|Returns|
|---|
|Whether or not the two [FEntityID](#entity-id) structs are equivalent.|

[Back to Top](#entity-id)

---

### operator!=

```cpp
bool operator!= 
(
	const FEntityID other
) const
```

Overloads the != operator. Compares two Entity IDs to see if they are not equal.

|Parameter|Description|
|---|---|
|other|The [FEntityID](#entity-id) struct to compare this [FEntityID](#entity-id) struct to.|

|Returns|
|---|
|Whether or not the two [FEntityID](#entity-id) structs are not equivalent.|

[Back to Top](#entity-id)

---

### operator<

```cpp
bool operator< 
(
	const FEntityID other
) const
```

Overloads the < operator. Compares two Entity IDs to see if this Entity ID is less than the passed Entity ID.

|Parameter|Description|
|---|---|
|other|The [FEntityID](#entity-id) struct to compare this [FEntityID](#entity-id) struct to.|

|Returns|
|---|
|Whether or not this [FEntityID](#entity-id) struct is less than the passed [FEntityID](#entity-id).|

[Back to Top](#entity-id)

---

### operator>

```cpp
bool operator> 
(
	const FEntityID other
) const
```

Overloads the > operator. Compares two Entity IDs to see if this Entity ID is greater than the passed Entity ID.

|Parameter|Description|
|---|---|
|other|The [FEntityID](#entity-id) struct to compare this [FEntityID](#entity-id) struct to.|

|Returns|
|---|
|Whether or not this [FEntityID](#entity-id) struct is greater than the passed [FEntityID](#entity-id).|

[Back to Top](#entity-id)

---

### operator<=

```cpp
bool operator<= 
(
	const FEntityID other
) const
```

Overloads the <= operator. Compares two Entity IDs to see if this Entity ID is less than or equal to the passed Entity ID.

|Parameter|Description|
|---|---|
|other|The [FEntityID](#entity-id) struct to compare this [FEntityID](#entity-id) struct to.|

|Returns|
|---|
|Whether or not this [FEntityID](#entity-id) struct is less than or equal to the passed [FEntityID](#entity-id).|

[Back to Top](#entity-id)

---

### operator>=

```cpp
bool operator>= 
(
	const FEntityID other
) const
```

Overloads the >= operator. Compares two Entity IDs to see if this Entity ID is greater than or equal to the passed Entity ID.

|Parameter|Description|
|---|---|
|other|The [FEntityID](#entity-id) struct to compare this [FEntityID](#entity-id) struct to.|

|Returns|
|---|
|Whether or not this [FEntityID](#entity-id) struct is greater than or equal to the passed [FEntityID](#entity-id).|

[Back to Top](#entity-id)

---
