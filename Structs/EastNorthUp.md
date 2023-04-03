# East North Up

Container for vectors for east, north, and up directions.

```cpp
struct FEastNorthUp
```

[Back to Top](#east-north-up)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[EastVector](#east-vector)|Specifies the vector representing the eastward direction.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[NorthVector](#north-vector)|Specifies the vector representing the northward direction.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[UpVector](#up-vector)|Specifies the vector representing the upward direction.|

[Back to Top](#east-north-up)

---

## Constructors

|Name|Description|
|---|---|
|[FEastNorthUp](#feastnorthup-default)()|Default constructor|
|[FEastNorthUp](#feastnorthup)([FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) EastVector, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) NorthVector, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) UpVector)|Constructor that takes in the east, north and up vectors|

[Back to Top](#east-north-up)

---

## Details

### East Vector

```cpp
FVector EastVector
```

Specifies the vector representing the eastward direction.

Category: `GRILL DIS|Structs`

[Back to Top](#east-north-up)

---

### North Vector

```cpp
FVector NorthVector
```

Specifies the vector representing the northward direction.

Category: `GRILL DIS|Structs`

[Back to Top](#east-north-up)

---

### Up Vector

```cpp
FVector UpVector
```

Specifies the vector representing the upward direction.

Category: `GRILL DIS|Structs`

[Back to Top](#east-north-up)

---

### FEastNorthUp (default)

```cpp
FEastNorthUp()
```

Default constructor

[Back to Top](#east-north-up)

---

### FEastNorthUp

```cpp
FEastNorthUp
(
	FVector EastVector, 
	FVector NorthVector,
	FVector UpVector
)
```

Constructor that takes in the east, north and up vectors.

|Parameter|Description|
|---|---|
|EastVector|Specifies the vector representing the eastward direction.|
|NorthVector|Specifies the vector representing the northward direction.|
|UpVector|Specifies the vector representing the upward direction.|

[Back to Top](#east-north-up)

---