# Entity Type

Container for Entity Type information. Specifies the type of an entity in a DIS exercise.

```cpp
struct FEntityType
```

[Back to Top](#entity-type)

---

## Members

|Type|Name|Description|
|---:|---|---|
|uint8|[Category](#category)|This field shall specify the main category that describes the entity. The enumerations of category depend upon both the Kind and Domain.|
|int32|[Country](#country)|This field shall specify the country to which the design of the entity is attributed. This field shall be represented by a 16-bit enumeration.|
|uint8|[Domain](#domain)|This field shall specify the domain in which the equipment operates except for munition entities. For Munition entities this field shall specify the domain of the target.|
|uint8 |[EntityKind](#entity-kind)|This field shall identify the Kind of Entity.|
|uint8|[Extra](#extra)|This field shall specify extra information required to describe a particular entity. The contents of this field shall depend on the type of entity represented.|
|uint8|[Specific](#specific)|This field shall specify specific information about an entity based upon the subcategory field to which it belongs.|
|uint8|[Subcategory](#subcategory)|This field shall specify a particular subcategory to which the entity belongs based on the category and the country.|
|bool|[UseSpecific_Category](#usespecific_category)|If the category should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.|
|bool|[UseSpecific_Country](#usespecific_country)|If the country should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.|
|bool|[UseSpecific_Domain](#usespecific_domain)|If the domain should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.|
|bool|[UseSpecific_EntityKind](#usespecific_entitykind)|If the entity kind should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.|
|bool|[UseSpecific_Extra](#usespecific_extra)|If the extra should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.|
|bool|[UseSpecific_Specific](#usespecific_specific)|If the specific should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.|
|bool|[UseSpecific_Subcategory](#usespecific_subcategory)|If the subcategory should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.|

[Back to Top](#entity-type)

---

## Constructors

|Name|Description|
|---|---|
|[FEntityType](#fentitytype)()|Default constructor|
|[FEntityType](#fentitytype-1)([DIS::EntityType](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EntityType.html) EntityType)|Constructor that takes in the OpenDIS EntityType struct.|
|[FEntityType](#fentitytype-2)(double EntityType)|Constructor that converts a given double into an FEntityType.|

## Functions

|Return|Name|Description|
|---:|---|---|
|bool|[EntityTypeFieldEqualTo](#entitytypefieldequalto)(int32 lhs, int32 rhs, bool lhsUseSpecific, bool rhsUseSpecific)|Utilized for determining if an entity type field is equivalent to another. Takes wildcards into account.|
|bool|[EntityTypeFieldGreaterThan](#entitytypefieldgreaterthan)(int32 lhs, int32 rhs, bool lhsUseSpecific, bool rhsUseSpecific)|Utilized for determining if an entity type field is greater than another. Takes wildcards into account.|
|bool|[EntityTypeFieldLessThan](#entitytypefieldlessthan)(int32 lhs, int32 rhs, bool lhsUseSpecific, bool rhsUseSpecific)|Utilized for determining if an entity type field is less than another. Takes wildcards into account.|
|[FEntityType](#entity-type)|[FillWildcards](#fillwildcards)(const [FEntityType](#entity-type) Other)|Utilized for wildcard Entity Types. Replaces wildcard placeholders with actual values.|
|uint64|[GetTypeHash](#gettypehash)(const [FEntityType](#entity-type)& other)|Converts an Entity Type to be usable as a hash.|
|bool|[HasWildcards](#haswildcards)()|Utilized for determining if an entity type has any wildcard values in it.|
|[FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/)|[ToBitString](#tobitstring)()|Conversion of an Entity Type to a bit string|
|double|[ToDouble](#todouble)()|Conversion of an Entity Type to a double.|
|[DIS::EntityType](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EntityType.html)|[ToOpenDIS](#toopendis)()|Conversion to OpenDIS EntityType struct|
|[FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/)|[ToString](#tostring)()|Conversion of an Entity Type to an [FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/).|
|uint64|[ToUInt64](#touint64)()|Conversion of an Entity Type to a uint64.|

## Operator Overloads

|Return|Name|Description|
|---:|---|---|
|bool|[operator==](#operator)(const [FEntityType](#entity-type) Other)|Overloads the == operator. Compares two Entity Types to see if they are equal.|
|bool|[operator!=](#operator-1)(const [FEntityType](#entity-type) Other)|Overloads the != operator. Compares two Entity Types to see if they are not equal.|
|bool|[operator<](#operator-2)(const [FEntityType](#entity-type) Other)|Overloads the < operator. Compares two Entity Types to see if this Entity Type is less than the passed Entity Type.|
|bool|[operator>](#operator-3)(const [FEntityType](#entity-type) Other)|Overloads the > operator. Compares two Entity Types to see if this Entity Type is greater than the passed Entity Type.|
|bool|[operator<=](#operator-4)(const [FEntityType](#entity-type) Other)|Overloads the <= operator. Compares two Entity Types to see if this Entity Type is less than or equal to the passed Entity Type.|
|bool|[operator>=](#operator-5)(const [FEntityType](#entity-type) Other)|Overloads the >= operator. Compares two Entity Types to see if this Entity Type is greater than or equal to the passed Entity Type.|

[Back to Top](#entity-type)

---

## Details

### Category

```cpp
uint8 Category
```

This field shall specify the main category that describes the entity. The enumerations of category depend upon both the Kind and Domain.

Category: `GRILL DIS|Structs`

[Back to Top](#entity-type)

---

### Country

```cpp
int32 Country
```

This field shall specify the country to which the design of the entity is attributed. This field shall be represented by a 16-bit enumeration.

Category: `GRILL DIS|Structs`

Range: [0, 65535]

[Back to Top](#entity-type)

---

### Domain

```cpp
uint8 Domain
```

This field shall specify the domain in which the equipment operates except for munition entities. For Munition entities this field shall specify the domain of the target.

Category: `GRILL DIS|Structs`

[Back to Top](#entity-type)

---

### Entity Kind

```cpp
uint8 EntityKind
```

This field shall identify the Kind of Entity.

Category: `GRILL DIS|Structs`

[Back to Top](#entity-type)

---

### Extra

```cpp
uint8 Extra
```

This field shall specify extra information required to describe a particular entity. The contents of this field shall depend on the type of entity represented.

Category: `GRILL DIS|Structs`

[Back to Top](#entity-type)

---

### Specific

```cpp
uint8 Specific
```

This field shall specify specific information about an entity based upon the subcategory field to which it belongs.

Category: `GRILL DIS|Structs`

[Back to Top](#entity-type)

---

### Subcategory

```cpp
uint8 Subcategory
```

This field shall specify a particular subcategory to which the entity belongs based on the category and the country.

Category: `GRILL DIS|Structs`

[Back to Top](#entity-type)

---

### UseSpecific_Category

```cpp
bool UseSpecific_Category
```

If the category should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.

Category: `Wildcards`

[Back to Top](#entity-type)

---

### UseSpecific_Country

```cpp
bool UseSpecific_Country
```

If the country should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.

Category: `Wildcards`

[Back to Top](#entity-type)

---

### UseSpecific_Domain

```cpp
bool UseSpecific_Domain
```

If the domain should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.

Category: `Wildcards`

[Back to Top](#entity-type)

---

### UseSpecific_EntityKind

```cpp
bool UseSpecific_EntityKind
```

If the entity kind should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.

Category: `Wildcards`

[Back to Top](#entity-type)

---

### UseSpecific_Extra

```cpp
bool UseSpecific_Extra
```

If the extra should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.

Category: `Wildcards`

[Back to Top](#entity-type)

---

### UseSpecific_Specific

```cpp
bool UseSpecific_Specific
```

If the specific should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.

Category: `Wildcards`

[Back to Top](#entity-type)

---

### UseSpecific_Subcategory

```cpp
bool UseSpecific_Subcategory
```

If the subcategory should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.

Category: `Wildcards`

[Back to Top](#entity-type)

---

### FEntityType

```cpp
FEntityType()
```

Default constructor

[Back to Top](#entity-type)

---

### FEntityType

```cpp
FEntityType
(
	DIS::EntityType EntityType
)
```

Constructor that takes in the OpenDIS EntityType struct.

|Parameter|Description|
|---|---|
|EntityType|The OpenDIS EntityType struct to convert to an [FEntityType](#entity-type) struct.|

[Back to Top](#entity-type)

---

### FEntityType

```cpp
FEntityType
(
	double EntityType
)
```

Constructor that converts a given double into an FEntityType.

|Parameter|Description|
|---|---|
|EntityType|The double to convert to an [FEntityType](#entity-type) struct.|

[Back to Top](#entity-type)

---

### EntityTypeFieldEqualTo

```cpp
bool EntityTypeFieldEqualTo
(
	int32 lhs,
	int32 rhs,
	bool lhsUseSpecific,
	bool rhsUseSpecific
) const
```

Utilized for determining if an entity type field is equivalent to another. Takes wildcards into account.

|Parameter|Description|
|---|---|
|lhs|The entity type field to act as the left hand side in the comparison.|
|rhs|The entity type field to act as the right hand side in the comparison.|
|lhsUseSpecific|Whether the left hand side field is acting as a specific value or a wildcard.|
|rhsUseSpecific|Whether the right hand side field is acting as a specific value or a wildcard.|

|Returns|
|---|
|A boolean specifying whether or not the lhs is equal to the rhs.|

[Back to Top](#entity-type)

---

### EntityTypeFieldGreaterThan

```cpp
bool EntityTypeFieldGreaterThan
(
	int32 lhs,
	int32 rhs,
	bool lhsUseSpecific,
	bool rhsUseSpecific
) const
```

Utilized for determining if an entity type field is greater than another. Takes wildcards into account.

|Parameter|Description|
|---|---|
|lhs|The entity type field to act as the left hand side in the comparison.|
|rhs|The entity type field to act as the right hand side in the comparison.|
|lhsUseSpecific|Whether the left hand side field is acting as a specific value or a wildcard.|
|rhsUseSpecific|Whether the right hand side field is acting as a specific value or a wildcard.|

|Returns|
|---|
|A boolean specifying whether or not the lhs is greater than the rhs.|

[Back to Top](#entity-type)

---

### EntityTypeFieldLessThan

```cpp
bool EntityTypeFieldLessThan
(
	int32 lhs,
	int32 rhs,
	bool lhsUseSpecific,
	bool rhsUseSpecific
) const
```

Utilized for determining if an entity type field is less than another. Takes wildcards into account.

|Parameter|Description|
|---|---|
|lhs|The entity type field to act as the left hand side in the comparison.|
|rhs|The entity type field to act as the right hand side in the comparison.|
|lhsUseSpecific|Whether the left hand side field is acting as a specific value or a wildcard.|
|rhsUseSpecific|Whether the right hand side field is acting as a specific value or a wildcard.|

|Returns|
|---|
|A boolean specifying whether or not the lhs is less than the rhs.|

[Back to Top](#entity-type)

---

### FillWildcards

```cpp
FEntityType FillWildcards
(
	const FEntityType Other
)
```

Utilized for wildcard Entity Types. Replaces wildcard placeholders with actual values.

|Parameter|Description|
|---|---|
|Other|The FEntityType to replace the wildcard placeholders of.|

|Returns|
|---|
|An [FEntityType](#entity-type) without and wildcard placeholders.|

[Back to Top](#entity-type)

---

### GetTypeHash

```cpp
friend uint32 GetTypeHash
(
	const FEntityType& other
)
```

Converts an Entity Type to be usable as a hash

|Parameter|Description|
|---|---|
|other|The Entity Type to get the hash of.|

|Returns|
|---|
|The uint32 hash of the given [FEntityType](#entity-type).|

[Back to Top](#entity-type)

---

### HasWildcards

```cpp
bool HasWildcards() const
```

Utilized for determining if an entity type has any wildcard values in it.

|Returns|
|---|
|A boolean specifying whether or not the entity type has any wildcards values in it.|

[Back to Top](#entity-type)

---

### ToBitString

```cpp
FString ToBitString() const
```

Conversion of an Entity Type to a bit string.

|Returns|
|---|
|The bit string representation of this [FEntityType](#entity-type) as an [FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/).|

[Back to Top](#entity-type)

---

### ToDouble

```cpp
double ToDouble() const
```

Conversion of an Entity Type to a double.

|Returns|
|---|
|The double representation of this [FEntityType](#entity-type).|

[Back to Top](#entity-type)

---

### ToOpenDIS

```cpp
DIS::FEntityType ToOpenDIS() const
```

Conversion to OpenDIS EntityType struct.

|Returns|
|---|
|The OpenDIS EntityType struct representation of this [FEntityType](#entity-type).|

[Back to Top](#entity-type)

---

### ToString

```cpp
FString ToString()
```

Conversion of an Entity Type to an [FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/).

|Returns|
|---|
|The string representation of this [FEntityType](#entity-type).|

[Back to Top](#entity-type)

---

### ToUInt64

```cpp
uint64 ToUInt64() const
```

Conversion of an Entity Type to a uint64.

|Returns|
|---|
|The uint64 representation of this [FEntityType](#entity-type).|

[Back to Top](#entity-type)

---

### operator==

```cpp
bool operator== 
(
	const FEntityType other
) const
```

Overloads the == operator. Compares two Entity Types to see if they are equal.

|Parameter|Description|
|---|---|
|other|The [FEntityType](#entity-type) struct to compare this [FEntityType](#entity-type) struct to.|

|Returns|
|---|
|Whether or not the two [FEntityType](#entity-type) structs are equivalent.|

[Back to Top](#entity-type)

---

### operator!=

```cpp
bool operator!= 
(
	const FEntityType other
) const
```

Overloads the != operator. Compares two Entity Types to see if they are not equal.

|Parameter|Description|
|---|---|
|other|The [FEntityType](#entity-type) struct to compare this [FEntityType](#entity-type) struct to.|

|Returns|
|---|
|Whether or not the two [FEntityType](#entity-type) structs not equivalent.|

[Back to Top](#entity-type)

---

### operator<

```cpp
bool operator< 
(
	const FEntityType other
) const
```

Overloads the < operator. Compares two Entity Types to see if this Entity Type is less than the passed Entity Type.

|Parameter|Description|
|---|---|
|other|The [FEntityType](#entity-type) struct to compare this [FEntityType](#entity-type) struct to.|

|Returns|
|---|
|Whether or not this [FEntityType](#entity-type) struct is less than the passed [FEntityType](#entity-type).|

[Back to Top](#entity-type)

---

### operator>

```cpp
bool operator> 
(
	const FEntityType other
) const
```

Overloads the > operator. Compares two Entity Types to see if this Entity Type is greater than the passed Entity Type.

|Parameter|Description|
|---|---|
|other|The [FEntityType](#entity-type) struct to compare this [FEntityType](#entity-type) struct to.|

|Returns|
|---|
|Whether or not this [FEntityType](#entity-type) struct is greater than the passed [FEntityType](#entity-type).|

[Back to Top](#entity-type)

---

### operator<=

```cpp
bool operator<= 
(
	const FEntityType other
) const
```

Overloads the <= operator. Compares two Entity Types to see if this Entity Type is less than or equal to the passed Entity Type.

|Parameter|Description|
|---|---|
|other|The [FEntityType](#entity-type) struct to compare this [FEntityType](#entity-type) struct to.|

|Returns|
|---|
|Whether or not this [FEntityType](#entity-type) struct is less than or equal to the passed [FEntityType](#entity-type).|

[Back to Top](#entity-type)

---

### operator>=

```cpp
bool operator>= 
(
	const FEntityType other
) const
```

Overloads the >= operator. Compares two Entity Types to see if this Entity Type is greater than or equal to the passed Entity Type.

|Parameter|Description|
|---|---|
|other|The [FEntityType](#entity-type) struct to compare this [FEntityType](#entity-type) struct to.|

|Returns|
|---|
|Whether or not this [FEntityType](#entity-type) struct is greater than or equal to the passed [FEntityType](#entity-type).|

[Back to Top](#entity-type)

---
