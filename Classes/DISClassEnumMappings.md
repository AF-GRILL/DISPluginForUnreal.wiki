# DIS Class Enum Mappings

DIS Class Enumeration Mappings. Used to set up mappings between DIS Entity Types and their associated Unreal Engine actors.

```cpp
class UDISClasEnumMappings
  : public UObject
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [DISEnumsAndStructs.h](./DISEnumsAndStructs)
* [DISInterface.h](./DISInterface)

[Back to Top](#dis-class-enum-mappings)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Public||[TArray](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/TArrays/)\<[FDISClassEnumStruct](../Structs/DISClassEnumStruct)\>|[DISClassEnumArray](#disclassenumarray)|Array of mappings between DIS enumerations and associated actors|

[Back to Top](#dis-class-enum-mappings)

---

## Structs

|Name|Description|
|---|---|
|[DISClassEnumStruct](../Structs/DISClassEnumStruct)|Mapping of a DIS enumeration to a friendly name and an Unreal actor|

[Back to Top](#dis-class-enum-mappings)

---

## Details

### DISClassEnumArray

```cpp
public TArray<FDISClassEnumStruct> DISClassEnumArray
```

Array of mappings between DIS enumerations and associated actors.

Category: `GRILL DIS`

[Back to Top](#dis-class-enum-mappings)

---
