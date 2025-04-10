# Encoding Scheme

Container for Signal Encoding Scheme information.

```cpp
struct FEncodingScheme
```

[Back to Top](#encoding-scheme)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[EEncodingClass](../Enums/EncodingClass)|[EncodingClass](#encodingclass)|This field shall enumerate the encoding class of the encoding scheme.|
|[EEncodingType](../Enums/EncodingType)|[EncodingType](#encodingtype)|This field shall represent the encoding type of the encoding scheme.|

[Back to Top](#encoding-scheme)

---

## Constructors

|Name|Description|
|---|---|
|[FEncodingScheme](#fencodingscheme)()|Default constructor|
|[FEncodingScheme](#fencodingscheme-1)(unsigned short EncodingScheme)|Constructor that takes an unsigned short to form the [FEncodingScheme](#encoding-scheme).|

[Back to Top](#encoding-scheme)

## Functions

|Return|Name|Description|
|---:|---|---|
|[DIS::TrackJamTarget](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1TrackJamTarget.html)|[ToOpenDIS](#toopendis)()|Conversion to an OpenDIS TrackJamTarget struct|

---

## Details

### EncodingClass

```cpp
EEncodingClass EncodingClass
```

This field shall the following encoding class of the encoding scheme.

Category: `GRILL DIS|Structs`

[Back to Top](#encoding-scheme)

---

### EncodingType

```cpp
EEncodingType EncodingType
```

This field shall represent the encoding type of the encoding scheme.

Category: `GRILL DIS|Structs`

[Back to Top](#encoding-scheme)

---

### FEncodingScheme

```cpp
FEncodingScheme()
```

Default constructor.

[Back to Top](#encoding-scheme)

---

### FEncodingScheme

```cpp
FEncodingScheme(unsigned short EncodingScheme)
```

Constructor that takes an unsigned short to form the [FEncodingScheme](#encoding-scheme).

|Parameter|Description|
|---|---|
|EncodingScheme|An unsigned short to convert to an [FEncodingScheme](#encoding-scheme) struct.|

[Back to Top](#encoding-scheme)

---

### ToOpenDIS

```cpp
unsigned short ToOpenDIS()
```

Conversion to an unsigned short.

|Returns|
|---|
|The unsigned short representation of this [FEncodingScheme](#encoding-scheme).|

[Back to Top](#encoding-scheme)

---
