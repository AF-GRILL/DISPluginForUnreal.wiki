# Psi Theta Phi

Contains information for the 3-dimensional rotation values for psi, theta, and phi.

```cpp
struct FPsiThetaPhi
```

[Back to Top](#psi-theta-phi)

---

## Members

|Type|Name|Description|
|---:|---|---|
|float|[Phi](#phi)|The phi (roll) value.|
|float|[Psi](#psi)|The psi (heading) value.|
|float|[Theta](#theta)|The theta (pitch) value.|

[Back to Top](#psi-theta-phi)

---

## Constructors

|Name|Description|
|---|---|
|[FPsiThetaPhi](#fpsithetaphi)()|Default constructor|
|[FPsiThetaPhi](#fpsithetaphi-1)(const float Psi, const float Theta, const float Phi)|Constructor that takes in float-precision psi, theta, phi values.|
|[FPsiThetaPhi](#fpsithetaphi-2)([FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/) UnrealRotation)|Constructor that takes in an [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/) value.|

[Back to Top](#psi-theta-phi)

---

## Details

### Phi

```cpp
float Phi
```

The phi (roll) value.

Category: `GRILL DIS|Structs`

[Back to Top](#psi-theta-phi)

---

### Psi

```cpp
float Psi
```

The psi (heading) value.

Category: `GRILL DIS|Structs`

[Back to Top](#psi-theta-phi)

---

### Theta

```cpp
float Theta
```

The theta (pitch) value.

Category: `GRILL DIS|Structs`

[Back to Top](#psi-theta-phi)

---

### FPsiThetaPhi

```cpp
FPsiThetaPhi()
```

Default constructor

[Back to Top](#psi-theta-phi)

---

### FPsiThetaPhi

```cpp
FPsiThetaPhi
(
	const float Psi,
	const float Theta, 
	const float Phi
)
```

Constructor that takes in float-precision psi, theta, phi values

|Parameter|Description|
|---|---|
|Psi|The psi (heading) value.|
|Theta|The theta (pitch) value.|
|Phi|The phi (roll) value.|

[Back to Top](#psi-theta-phi)

---

### FPsiThetaPhi

```cpp
FPsiThetaPhi(FRotator UnrealRotation)
```

Constructor that takes in an FRotator value.

|Parameter|Description|
|---|---|
|UnrealRotation|The Unreal Engine rotation to form an [FPsiThetaPhi](#psi-theta-phi) from.|

[Back to Top](#psi-theta-phi)

---
