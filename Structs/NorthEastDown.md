# North East Down

Container for vectors for north, east, and down directions.

```cpp
struct FNorthEastDown
```

[Back to Top](#north-east-down)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[DownVector](#down-vector)|Specifies the vector representing the downward direction.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[EastVector](#east-vector)|Specifies the vector representing the eastward direction.|
|[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[NorthVector](#north-vector)|Specifies the vector representing the northward direction.|

[Back to Top](#north-east-down)

---

## Constructors

|Name|Description|
|---|---|
|[FNorthEastDown](#fnortheastdown-default)()|Default constructor|
|[FNorthEastDown](#fnortheastdown)([FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) NorthVector, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) EastVector, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) DownVector)|Constructor that takes in the north, east, and down vectors|

[Back to Top](#north-east-down)

---

## Details

### Down Vector

```cpp
FVector DownVector
```

Specifies the vector representing the downward direction.

Category: `GRILL DIS|Structs`

[Back to Top](#north-east-down)

---

### East Vector

```cpp
FVector EastVector
```

Specifies the vector representing the eastward direction.

Category: `GRILL DIS|Structs`

[Back to Top](#north-east-down)

---

### North Vector

```cpp
FVector NorthVector
```

Specifies the vector representing the northward direction.

Category: `GRILL DIS|Structs`

[Back to Top](#north-east-down)

---

### FNorthEastDown (default)

```cpp
FNorthEastDown()
```

Default constructor

[Back to Top](#north-east-down)

---

### FNorthEastDown

```cpp
FNorthEastDown
(
	FVector NorthVector,
	FVector EastVector, 
	FVector DownVector
)
```

Constructor that takes in the north, east, and down vectors.

|Parameter|Description|
|---|---|
|NorthVector|Specifies the vector representing the northward direction.|
|EastVector|Specifies the vector representing the eastward direction.|
|DownVector|Specifies the vector representing the downward direction.|

[Back to Top](#north-east-down)

---