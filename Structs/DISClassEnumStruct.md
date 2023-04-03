# DISClassEnumStruct

```cpp
struct FDISClassEnumStruct
```

Mapping of a DIS enumeration to a friendly name and an Unreal actor

[Back to Top](#disclassenumstruct)

---

## Members

|Type|Name|Description|
|---|---|---|
|[FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/)|[FriendlyName](#friendlyname)|Name of the DIS entity to display to the user|
|[TSoftClassPtr](https://docs.unrealengine.com/4.27/en-US/API/Runtime/CoreUObject/UObject/TSoftClassPtr/)\<[AActor](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/GameFramework/AActor/)\>|[DISEntity](#disentity)|The Unreal actor that should display for this DIS enumeration|
|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<[FEntityType](../Structs/EntityType)\>|[AssociatedDISEnumerations](#associateddisenumerations)|The DIS enumeration to associate with the friendly name and actor|

[Back to Top](#disclassenumstruct)

---

## Details

### FriendlyName

```cpp
FString FriendlyName
```

Name of the DIS entity to display to the user.

Category: `GRILL DIS|Structs`

[Back to Top](#disclassenumstruct)

---

### DISEntity

```cpp
TSoftClassPtr<AActor> DISEntity
```

The Unreal actor that should display for this DIS enumeration.  The actor must implement the DISInterface interface.

Category: `GRILL DIS|Structs`

[Back to Top](#disclassenumstruct)

---

### AssociatedDISEnumerations

```cpp
TArray<FEntityType> AssociatedDISEnumerations
```

The DIS enumeration to associate with the friendly name and actor

Category: `GRILL DIS|Structs`

[Back to Top](#disclassenumstruct)

---
