# DIS Game Manager

The DIS Game Manager contains the main portion of logic for the GRILL DIS plugin.
It handles the tracking of DIS Entities in the game, spawning of new ones, and delegation of DIS packets to the appropriate DIS Entity.
It also provides the main interface in the Details panel in Unreal Engine for users to modify DIS settings in.

```cpp
class ADISGameManager
  : public AInfo
```

## Includes

* [map](https://cplusplus.com/reference/map/map/)
* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* [DISEnumsAndStructs.h](./DISEnumsAndStructs)
* [PDUMasterInclude.h](./PDUMasterInclude)
* [DISClassEnumMappings](./DISClassEnumMappings)
* [UDPSubsystem](./UDPSubsystem)
* [GameFramework/Info.h](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/GameFramework/AInfo/)

[Back to Top](#dis-game-manager)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Public||int32|[ApplicationID](#applicationid)|The Application ID of this application instance|
|Protected||bool|[AutoConnectReceiveAddresses](#autoconnectreceiveaddresses)|Whether to automatically connect to all receive IP addresses|
|Protected||bool|[AutoConnectSendAddresses](#autoconnectsendaddresses)|Whether to automatically connect to all send IP addresses|
|Protected||[TMap](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TMap/)\<[FEntityID](../Structs/EntityID), [AActor](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/GameFramework/AActor/)*\>|[DISActorMappings](#disactormappings)|The mapping between DIS Entity IDs and corresponding entity actors|
|Public||[UDISClassEnumMappings](./DISClassEnumMappings)*|[DISClassEnum](#disclassenum)|The DIS Enumeration Mapping to use for this manager|
|Protected||[TMap](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TMap/)\<[FEntityType](../Structs/EntityType), [TSoftClassPtr](https://docs.unrealengine.com/4.27/en-US/API/Runtime/CoreUObject/UObject/TSoftClassPtr/__ctor/)\<[AActor](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/GameFramework/AActor/)\>\>|[DISClassMappings](#disclassmappings)|The mapping between DIS Enumerations and corresponding entity classes|
|Public||int32|[ExerciseID](#exerciseid)|The Exercise ID of the DIS sim|
|Private||[AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)*|[GeoReferencingSystem](#georeferencingsystem)|The Unreal GeoReferencing sytem to use for the DIS sim|
|Public||[TMap](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TMap/)\<[AActor](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/GameFramework/AActor/)*, [FInitialDISConditions](../Structs/InitialDISConditions)\>|[InitialEntityConditions](#initial-entity-conditions)|Mapping for actor components to look up info on themselves during initialization.|
|Protected||[TArray](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/TArrays/)\<[FReceiveSocketInfo](../Structs/ReceiveSocketInfo)\>|[ReceiveSocketsToSetup](#receivesocketstosetup)|Receive sockets to auto setup|
|Protected||[TArray](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/TArrays/)\<[FSendSocketInfo](../Structs/SendSocketInfo)\>|[SendSocketsToSetup](#sendsocketstosetup)|Send sockets to auto setup|
|Public||int32|[SiteID](#siteid)|The Site ID of this application instance|
|Protected||[TMap](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TMap/)\<[FEntityType](../Structs/EntityType), [TSoftClassPtr](https://docs.unrealengine.com/4.27/en-US/API/Runtime/CoreUObject/UObject/TSoftClassPtr/__ctor/)\<[AActor](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/GameFramework/AActor/)\>\>|[WildcardMappings](#wildcardmappings)|The mapping between DIS Wildcards and corresponding entity actors|

[Back to Top](#dis-game-manager)

---

## Constructors

|Name|Description|
|---|---|
|[ADISGameManager](#adisgamemanager)|Default constructor|

## Events

|Delegate Name|Event Name|Description|
|---|---|---|
|FNoSpecificEntityDetonationPDUReceived|[OnNoSpecificEntityDetonationPDUReceived](#on-no-specific-entity-detonation-pdu-received)([FDetonationPDU](../Structs/DetonationPDU) DetonationPDU)|Called after a Detonation PDU with NO_SPECIFIC_ENTITY as its Munition ID is received.|

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public||bool|[AddDISEntityToMap](#adddisentitytomap)([FEntityID](../Structs/EntityID) EntityIDToAdd, [AActor](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/GameFramework/AActor/) EntityToAdd)|Adds a new entry to the DIS Entity map|
|Protected|Virtual|void|[BeginPlay](#beginplay)()|Overridable native event for when play begins for this actor|
|Private||[UDISReceiveComponent](./DISReceiveComponent)*|[GetAssociatedDISComponent](#getassociateddiscomponent)([FEntityID](../Structs/EntityID) EntityIDIn)|Retrieves the DISReceiveComponent attached to the actor of the given ID|
|Public|Static|[ADISGameManager](./DISGameManager)|[GetDISGameManager](#getdisgamemanager)([UObject](https://docs.unrealengine.com/4.27/en-US/API/Runtime/CoreUObject/UObject/UObject/)* WorldContextObject)|Gets a reference to the DIS Game Manager actor in the current open level|
|Public||void|[HandleDesignatorPDU](#handledesignatorpdu)([FDesignatorPDU](../Structs/DesignatorPDU) DesignatorPDUIn)|Delegates the given Designator PDU to the appropriate DIS Entity actor|
|Public||void|[HandleDetonationPDU](#handledetonationpdu)([FDetonationPDU](../Structs/DetonationPDU) DetonationPDUIn)|Delegates the given Detonation PDU to the appropriate DIS Entity actor|
|Public||void|[HandleElectromagneticEmissionsPDU](#handleelectromagneticemissionspdu)([FElectromagneticEmissionsPDU](../Structs/ElectromagneticEmissionsPDU) ElectromagneticEmissionsPDUIn)|Delegates the given Electromagnetic Emissions PDU to the appropriate DIS Entity actor|
|Public||void|[HandleEntityStatePDU](#handleentitystatepdu)([FEntityStatePDU](../Structs/EntityStatePDU) EntityStatePDUIn)|Delegates the given Entity State PDU to the appropriate DIS Entity actor|
|Public||void|[HandleEntityStateUpdatePDU](#handleentitystateupdatepdu)([FEntityStateUpdatePDU](../Structs/EntityStateUpdatePDU) EntityStateUpdatePDUIn)|Delegates the given Entity State Update PDU to the appropriate DIS Entity actor|
|Public||void|[HandleFirePDU](#handlefirepdu)([FFirePDU](../Structs/FirePDU) FirePDUIn)|Delegates the given Fire PDU to the appropriate DIS Entity actor|
|Protected||void|[HandleOnDISEntityDestroyed](#handleondisentitydestroyed)([AActor](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/GameFramework/AActor/)* DestroyedActor)|Handles removal of the given actor from the DIS scenario mappings|
|Public||void|[HandleRemoveEntityPDU](#handleremoveentitypdu)([FRemoveEntityPDU](../Structs/RemoveEntityPDU) RemoveEntityPDUIn)|Delegates the given Remove Entity PDU to the appropriate DIS Entity actor|
|Public||void|[HandleSignalPDU](#handlesignalpdu)([FStartResumePDU](../Structs/SignalPDU) SignalIn)|Delegates the given Signal PDU to the appropriate DIS Entity actor|
|Public||void|[HandleStartResumePDU](#handlestartresumepdu)([FStartResumePDU](../Structs/StartResumePDU) StartResumePDUIn)|Delegates the given Start/Resume PDU to the appropriate DIS Entity actor|
|Public||void|[HandleStopFreezePDU](#handlestopfreezepdu)([FStopFreezePDU](../Structs/StopFreezePDU) StopFreezePDUIn)|Delegates the given Stop/Freeze PDU to the appropriate DIS Entity actor|
|Public||bool|[RemoveDISEntityFromMap](#removedisentityfrommap)([FEntityID](../Structs/EntityID) EntityIDToRemove)|Removes the entry correlating to the given Entity ID from the DIS Entity map|
|Private||void|[SpawnNewEntityFromEntityState](#spawnnewentityfromentitystate)([FEntityStatePDU](../Structs/EntityStatePDU) EntityStatePDUIn)|Spawns a new Unreal actor for given Entity State PDU if mapping exists|
|Protected|virtual|void|[Tick](#tick)(float DeltaTime)|Function called every frame on this Actor|

[Back to Top](#dis-game-manager)

---

## Structs

|Name|Description|
|---|---|
|[FInitialDISConditions](../Structs/InitialDISConditions)|Contains initial conditions for new DIS Entities. These are looked up on the [DIS Receive Component](./DISReceiveComponent) during initialization.|
|[FReceiveSocketInfo](../Structs/ReceiveSocketInfo)|Contains all needed information for UDP receive sockets.|
|[FSendSocketInfo](../Structs/SendSocketInfo)|Contains all needed information for UDP send sockets.|

[Back to Top](#dis-game-manager)

---

## Details

### ApplicationID

```cpp
int32 ApplicationID = 0
```

The Application ID of this application instance. Valid Application IDs range from 0 to 65535.

[Back to Top](#dis-game-manager)

---

### AutoConnectReceiveAddresses

```cpp
protected bool AutoconnectReceiveAddresses
```

Whether to automatically connect to all receive IP addresses.

Category: `GRILL DIS|Game Manager|Networking`

[Back to Top](#dis-game-manager)

---

### AutoConnectSendAddresses

```cpp
protected bool AutoconnectSendAddresses
```

Whether to automatically connect to all send IP addresses

Category: `GRILL DIS|Game Manager|Networking`

[Back to Top](#dis-game-manager)

---

### DISActorMappings

```cpp
protected TMap<FEntityID, AActor*> DISActorMappings
```

The mapping between DIS Entity IDs and corresponding entity actors.

Category: `GRILL DIS|Game Manager`

[Back to Top](#dis-game-manager)

---

### DISClassEnum

```cpp
public UDISCLassEnumMappings* DISClassEnum
```

The DIS Enumeration Mapping to use for this manager. This dictates the entity enumerations that will be recognized and managed by this DIS Game Manager.

Category: `GRILL DIS|Game Manager`

[Back to Top](#dis-game-manager)

---

### DISClassMappings

```cpp
protected TMap<FEntityType, TSoftClassPtr<AActor>> DISClassMappings
```

The mapping between DIS Enumerations and corresponding entity classes.

Category: `GRILL DIS|Game Manager`

[Back to Top](#dis-game-manager)

---

### ExerciseID

```cpp
public int32 ExerciseID
```

The Exercise ID of the DIS sim. Valid Exercise IDs range from 0 to 255.

Category: `GRILL DIS|Game Manager`

[Back to Top](#dis-game-manager)

---

### GeoReferencingSystem

```cpp
private AGeoReferencingSystem* GeoReferencingSystem
```

The Unreal GeoReferencing sytem to use for the DIS sim.

[Back to Top](#dis-game-manager)

---

### Initial Entity Conditions

```cpp
public TMap<AActor*, FInitialDISConditions> InitialEntityConditions
```

Mapping for actor components to look up info on themselves during initialization.

[Back to Top](#dis-game-manager)

---

### ReceiveSocketsToSetup

```cpp
protected TArray<FReceiveSocketInfo> ReceiveSocketsToSetup
```

Receive sockets to auto setup. Only available if [AutoConnectReceiveAddresses](#autoconnectreceiveaddresses) is set to true.

Category: `GRILL DIS|Game Manager|Networking`

[Back to Top](#dis-game-manager)

---

### SendSocketsToSetup

```cpp
protected TArray<FSendSocketInfo> SendSocketsToSetup
```

Send sockets to auto setup. Only available if [AutoConnectSendAddresses](#autoconnectsendaddresses) is set to true.

Category: `GRILL DIS|Game Manager|Networking`

[Back to Top](#dis-game-manager)

---

### SiteID

```cpp
public int32 SiteID = 0
```

The Site ID of this application instance. Valid Site IDs range from 0 to 65535.

Category: `GRILL DIS|Game Manager`

[Back to Top](#dis-game-manager)

---

### WildcardMappings

```cpp
protected TMap<FEntityType, TSoftClassPtr<AActor>> WildcardMappings
```

The mapping between DIS Wildcards and corresponding entity actors.

Category: `GRILL DIS|Game Manager`

[Back to Top](#dis-game-manager)

---

### ADISGameManager

```cpp
public ADISGameManager()
```

Default constructor.

[Back to Top](#dis-game-manager)

---

### On No Specific Entity Detonation PDU Received

```cpp
public FNoSpecificEntityDetonationPDUReceived OnNoSpecificEntityDetonationPDUReceived
```

Called after a Detonation PDU with NO_SPECIFIC_ENTITY as its Munition ID is received.

Category: `GRILL DIS|Game Manager|Events`

|Parameter|Description|
|---|---|
|DetonationPDU|The Detonation PDU to be passed to the listeners.|

[Back to Top](#dis-game-manager)

---

### AddDISEntityToMap

```cpp
public bool AddDISEntityToMap
(
    FEntityID EntityIDToAdd,
    AActor* EntityToAdd
)
```

Adds a new entry to the DIS Entity map.

Category: `GRILL DIS|Game Manager`

|Parameter|Description|
|---|---|
|EntityIDToAdd|The Entity ID to key the given entity under in the map|
|EntityToAdd|The entity to add to the entity map|

|Returns|
|---|
|True if the addition to the map was successful|

[Back to Top](#dis-game-manager)

---

### BeginPlay

```cpp
virtual void BeginPlay() override
```

Overridable native event for when play begins for this actor.

<https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/GameFramework/AActor/BeginPlay/>

[Back to Top](#dis-game-manager)

---

### GetAssociatedDISComponent

```cpp
private UDISReceiveComponent* GetAssociatedDISComponent
(
    FEntityID EntityIDIn
)
```

Retrieves the DISReceiveComponent attached to the actor of the given ID.

|Parameter|Description|
|---|---|
|EntityIDIn|The entity ID of the target actor|

|Returns|
|---|
|The DISReceiveComponent attached to the actor of the given ID|

[Back to Top](#dis-game-manager)

---

### GetDISGameManager

```cpp
public static ADISGameManager* GetDISGameManager
(
    UObject* WorldContextObject
)
```

Gets a reference to the DIS Game Manager actor in the current open level.

Category: `GRILL DIS|Game Manager`

|Parameter|Description|
|---|---|
|WorldContextObject|Object to get a world object pointer from|

|Returns|
|---|
|The reference to the Game Manager if one is found. Returns null if nothing is found or if multiple exist in the level|

[Back to Top](#dis-game-manager)

---

### HandleDesignatorPDU

```cpp
public void HandleDesignatorPDU
(
    FDesignatorPDU DesignatorPDUIn
)
```

Delegates the given Designator PDU to the appropriate DIS Entity actor.

Category: `GRILL DIS|Game Manager`

|Parameter|Description|
|---|---|
|DesignatorPDUIn|The Designator PDU to pass to the appropriate entity|

[Back to Top](#dis-game-manager)

---

### HandleDetonationPDU

```cpp
public void HandleDetonationPDU
(
    FDetonationPDU DetonationPDUIn
)
```

Delegates the given Detonation PDU to the appropriate DIS Entity actor.

Category: `GRILL DIS|Game Manager`

|Parameter|Description|
|---|---|
|DetonationPDUIn|The Detonation PDU to pass to the appropriate entity|

[Back to Top](#dis-game-manager)

---

### HandleElectromagneticEmissionsPDU

```cpp
public void HandleElectromagneticEmissionsPDU
(
    FElectromagneticEmissionsPDU ElectromagneticEmissionsPDUIn
)
```

Delegates the given Electromagnetic Emissions PDU to the appropriate DIS Entity actor.

Category: `GRILL DIS|Game Manager`

|Parameter|Description|
|---|---|
|ElectromagneticEmissionsPDUIn|The Electromagnetic Emissions PDU to pass to the appropriate entity|

[Back to Top](#dis-game-manager)

---

### HandleEntityStatePDU

```cpp
public void HandleEntityStatePDU
(
    FEntityStatePDU EntityStatePDUIn
)
```

Delegates the given Entity State PDU to the appropriate DIS Entity actor.

Category: `GRILL DIS|Game Manager`

|Parameter|Description|
|---|---|
|EntityStatePDUIn|The Entity State PDU to pass to the appropriate entity|

[Back to Top](#dis-game-manager)

---

### HandleEntityStateUpdatePDU

```cpp
public void HandleEntityStateUpdatePDU
(
    FEntityStateUpdatePDU EntityStateUpdatePDUIn
)
```

Delegates the given Entity State Update PDU to the appropriate DIS Entity actor.

Category: `GRILL DIS|Game Manager`

|Parameter|Description|
|---|---|
|EntityStateUpdatePDUIn|The Entity State Update PDU to pass to the appropriate entity|

[Back to Top](#dis-game-manager)

---

### HandleFirePDU

```cpp
public void HandleFirePDU
(
    FFirePDU FirePDUIn
)
```

Delegates the given Fire PDU to the appropriate DIS Entity actor.

Category: `GRILL DIS|Game Manager`

|Parameter|Description|
|---|---|
|FirePDUIn|The Fire PDU to pass to the appropriate entity|

[Back to Top](#dis-game-manager)

---

### HandleOnDISEntityDestroyed

```cpp
protected void HandleOnDISEntityDestroyed
(
    AActor* DestroyedActor
)
```

Handles removal of the given actor from the DIS scenario mappings.

|Parameter|Description|
|---|---|
|DestroyedActor|Actor that was destroyed as part of the DIS scenario|

[Back to Top](#dis-game-manager)

---

### HandleRemoveEntityPDU

```cpp
public void HandleRemoveEntityPDU
(
    FRemoveEntityPDU RemoveEntityPDUIn
)
```

Delegates the given Remove Entity PDU to the appropriate DIS Entity actor.

Category: `GRILL DIS|Game Manager`

|Parameter|Description|
|---|---|
|RemoveEntityPDUIn|The Remove Entity PDU to pass to the appropriate entity|

[Back to Top](#dis-game-manager)

---

### HandleSignalPDU

```cpp
public void HandleSignalPDU
(
    FSignalPDU SignalPDUIn
)
```

Delegates the given Signal PDU to the appropriate DIS Entity actor.

Category: `GRILL DIS|Game Manager`

|Parameter|Description|
|---|---|
|SignalPDUIn|The Signal PDU to pass to the appropriate entity|

[Back to Top](#dis-game-manager)

---

### HandleStartResumePDU

```cpp
public void HandleStartResumePDU
(
    FStartResumePDU StartResumePDUIn
)
```

Delegates the given Start/Resume PDU to the appropriate DIS Entity actor.

Category: `GRILL DIS|Game Manager`

|Parameter|Description|
|---|---|
|StartResumePDUIn|The Start/Resume PDU to pass to the appropriate entity|

[Back to Top](#dis-game-manager)

---

### HandleStopFreezePDU

```cpp
public void HandleStopFreezePDU
(
    FStopFreezePDU StopFreezePDUIn
)
```

Delegates the given Stop/Freeze PDU to the appropriate DIS Entity actor.

Category: `GRILL DIS|Game Manager`

|Parameter|Description|
|---|---|
|StopFreezePDUIn|The Stop/Freeze PDU to pass to the appropriate entity|

[Back to Top](#dis-game-manager)

---

### RemoveDISEntityFromMap

```cpp
public bool RemoveDISEntityFromMap
(
    FEntityID EntityIDToRemove
)
```

Removes the entry correlating to the given Entity ID from the DIS Entity map.

Category: `GRILL DIS|Game Manager`

|Parameter|Description|
|---|---|
|EntityIDToRemove|The Entity ID of the DIS entity that needs removed from the entity map|

|Returns|
|---|
|True if an entry was removed, false otherwise|

[Back to Top](#dis-game-manager)

---

### SpawnNewEntityFromEntityState

```cpp
private void SpawnNewEntityFromEntityState
(
    FEntityStatePDU EntityStatePDUIn
)
```

Spawns a new Unreal actor for given Entity State PDU if mapping exists.

|Parameter|Description|
|---|---|
|EntityStatePDUIn|The entity state PDU representing the entity to spawn|

[Back to Top](#dis-game-manager)

---

### Tick

```cpp
protected virtual void Tick
(
    float DeltaTime
) override
```

Function called every frame on this Actor. Override this function to implement custom logic to be executed every frame. Note that Tick is disabled by default, and you will need to check PrimaryActorTick.bCanEverTick is set to true to enable it.

<https://docs.unrealengine.com/4.26/en-US/API/Runtime/Engine/GameFramework/AActor/Tick/>

|Parameter|Description|
|---|---|
|DeltaTime|Game time elapsed during last frame modified by the time dilation|

[Back to Top](#dis-game-manager)

---
