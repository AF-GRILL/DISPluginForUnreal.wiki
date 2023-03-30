# DIS Receive Component

The DISReceiveComponent handles basic receiving DIS functionality.  
It should be attached to actors where receiving DIS is desired.  

By default the DISReceiveComponent offers packet handling for the associated DIS entity,  
basic dead reckoning, basic ground clamping, and maintains a living list of appropriate  
DIS variables (such as Entity ID).  

```cpp
class UDISReceiveComponent
  : public UActorComponent
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* [Components/ActorComponent.h](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Components/UActorComponent/)
* [DISEnumsAndStructs.h](./DISEnumsAndStructs)
* [PDUMasterInclude.h](./PDUMasterInclude)
* [GeoReferencingSystem.h](https://docs.unrealengine.com/4.27/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)

[Back to Top](#dis-receive-component)

---

## Members

||||Name|Description|
|---|---|---:|---|---|
|Public||float|[DeadReckoningSmoothingPeriodSeconds](#dead-reckoning-smoothing-period-seconds)|Number of seconds to smooth between dead reckoned information and packet information if dead reckoning is enabled|
|Private||float|[DeltaTimeSinceLastPDU](#delta-time-since-last-pdu)|The time in seconds since the last PDU was received|
|Public||float|[DISCullingDistance](#dis-culling-distance)|The distance in Unreal units from the camera that culling should begin happening|
|Public||[EDISCullingMode](../Enums/DISCullingMode)|DISCullingMode|Determines what all DIS info should be culled|
|Public||float|[DISTimeoutSeconds](#dis-timeout-seconds)|The time to live for the entity. Gets reset every time a new Entity State PDU is received by the sim|
|Private||[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<double\>|[EntityECEFLocationDifference](#entity-ecef-location-difference)|The difference between the entity's current and previous ECEF locations|
|Public||[EForceID](../Enums/ForceID)|[EntityForceID](#entity-force-id)|The Force ID of the associated entity. Specifies the team or side the DIS entity is on|
|Public||[FEntityID](../Structs/EntityID)|[EntityID](#entity-id)|A unique identifier to this entity in the sim.|
|Public||[FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/)|[EntityMarking](#entity-marking)|A friendly name for the DIS entity|
|Private||[FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/)|[EntityRotationDifference](#entity-rotation-difference)|The difference between the entity's current and previous rotations|
|Public||[FEntityType](../Structs/EntityType)|[EntityType](#entity-type)|Specifies the kind of entity, the country of design, the domain, the specific identification of the entity, and any extra information necessary for describing the entity|
|Private||[AGeoReferencingSystem](https://docs.unrealengine.com/4.27/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)*|[GeoReferenceingSystem](#geo-referencing-system)|A reference to the Unreal Engine georeferencing system|
|Public||[TEnumAsByte](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TEnumAsByte/)\<[ETraceTypeQuery](https://docs.unrealengine.com/4.26/en-US/API/Runtime/Engine/Engine/ETraceTypeQuery/)\>|[GroundClampingCollisionChannel](#ground-clamping-collision-channel)|The collision channel to use for ground clamping|
|Public||[FDateTime](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Misc/FDateTime/)|[LatestEntityStatePDUTimestamp](#latest-entity-state-pdu-timestamp)|The timestamp that the most recent Entity State PDU was received at by the DISComponent|
|Public||[FEntityStatePDU](../Structs/EntityStatePDU)|[MostRecentDeadReckonedEntityStatePDU](#most-recent-dead-reckoned-entity-state-pdu)|The most recent Dead Reckoned Entity State PDU that has been calculated|
|Public||[FEntityStatePDU](../Structs/EntityStatePDU)|[MostRecentEntityStatePDU](#most-recent-entity-state-pdu)|The most recent Entity State PDU that has been received|
|Private||int|[NumberEntityStatePDUsReceived](#number-entity-state-pdus-received)|The number of entity state pdus that have been received for this entity|
|Public||bool|[PerformDeadReckoning](#perform-dead-reckoning)|Whether or not dead reckoning should be performed for this entity|
|Public||bool|[PerformDeadReckoningSmoothing](#perform-deadreckoning-smoothing)|Whether or not dead reckoning should be locally smoothed for this entity|
|Public||[EGroundClampingMode](../Enums/GroundClampingMode)|[PerformGroundClamping](#perform-ground-clamping)|Determines how this entity should be ground clamped|
|Public||bool|[SpawnedFromNetwork](#spawned-from-network)|Whether or not the associated entity was spawned by the network or not|

[Back to Top](#dis-receive-component)

---

## Events

|Delegate Name|Event Name|Description|
|---|---|---|
|FDeadReckoningUpdate|[OnDeadReckoningUpdate](#on-dead-reckoning-update)([FEntityStatePDU](../Structs/EntityStatePDU) DeadReckonedEntityStatePDU)|Passes out an Entity State PDU with updated dead reckoning variables as a parameter|
|FGroundClampingUpdate|[OnGroundClampingUpdate](#on-ground-clamping-update)([TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<[FTransform](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FTransform/)\> ClampTransforms)|Passes ground clamp transforms (if clamping multiple points) as a parameter|
|FReceivedDetonationPDU|[OnReceivedDetonationPDU](#on-received-detonation-pdu)([FDetonationPDU](../Structs/DetonationPDU) DetonationPDU)|Passes the Detonation PDU that was received as a parameter|
|FReceivedEntityStatePDU|[OnReceivedEntityStatePDU](#on-received-entity-state-pdu)([FEntityStatePDU](../Structs/EntityStatePDU) EntityStatePDU)|Passes the Entity State PDU that was received as a parameter|
|FReceivedEntityStateUpdatePDU|[OnReceivedEntityStateUpdatePDU](#on-received-entity-state-update-pdu)([FEntityStateUpdatePDU](../Structs/EntityStateUpdatePDU) EntityStateUpdatePDU)|Called after an Entity State Update PDU is received by the component|
|FReceivedFirePDU|[OnReceivedFirePDU](#on-received-fire-pdu)([FFirePDU](../Structs/FirePDU) FirePDU)|Called after a Fire PDU is received by the component|
|FReceivedRemoveEntityPDU|[OnReceivedRemoveEntityPDU](#on-received-remove-entity-pdu)([FRemoveEntityPDU] RemoveEntityPDU)|Called after a Remove Entity PDU is received by the component|
|FReceivedStartResumePDU|[OnReceivedStartResumePDU](#on-received-start-resume-pdu)([FStartResumePDU](../Structs/StartResumePDU) StartResumePDU)|Called after a Start/Resume PDU is received by the component|
|FReceivedStopFreezePDU|[OnReceivedStopFreezePDU](#on-received-stop-freeze-pdu)([FStopFreezePDU](../Structs/StopFreezePDU) StopFreezePDU)|Called after a Stop/Freeze PDU is received by the component|

## Constructors

||Name|Description|
|---|---|---|
|Public|[UDISReceiveComponent](#udisreceivecompontent-default-constructor)()|Default constructor|

## Functions

||||Name|Description|
|---|---|---:|---|---|
|Protected|virtual|void|[BeginPlay](#begin-play)()|Called when the game starts|
|Public||void|[DoDeadReckoning](#do-dead-reckoning)(float DeltaTime)|Calculates the dead reckoned PDU with given time DeltaTime|
|Public||void|[GroundClamping](#ground-clamping)()|Clamps an entity to the ground|
|Private|virtual|void|[GroundClamping_Implementation](#ground-clamping_implementation)()|Clamps an entity to the ground|
|Public||void|[HandleDetonationPDU](#handle-detonation-pdu)([FDetonationPDU](../Structs/DetonationPDU) DetonationPDUIn)|Handles receipt of a new detonation PDU|
|Public||void|[HandleEntityStatePDU](#handle-entity-state-pdu)([FEntityStatePDU](../Structs/EntityStatePDU) NewEntityStatePDU)|Handles receipt of a new entity state PDU|
|Public||void|[HandleEntityStateUpdatePDU](#handle-entity-state-update-pdu)([FEntityStatePDU](../Structs/EntityStatePDU) NewEntityStateUpdatePDU)|Handles receipt of a new entity state update PDU|
|Public||void|[HandleFirePDU](#handle-fire-pdu)([FFirePDU](../Structs/FirePDU) FirePDUIn)|Handles receipt of a new fire PDU|
|Public||void|[HandleRemoveEntityPDU](#handle-remove-entity-pdu)([FRemoveEntityPDU](../Structs/RemoveEntityPDU) RemoveEntityPDUIn)|Handles receipt of a new remove entity PDU|
|Public||void|[HandleStartResumePDU](#handle-start-resume-pdu)([FStartResumePDU](../Structs/StartResumePDU) StartResumePDUIn)|Handles receipt of a new start resume PDU|
|Public||void|[HandleStopFreezePDU](#handle-stop-freeze-pdu)([FStopFreezePDU](../Structs/StopFreezePDU) StopFreezePDUIn)|Handles receipt of a new stop freeze PDU|
|Public|virutal|void|[InitializeComponent](#initialize-component)()|Initializes the component|
|Private||[FEntityStatePDU](../Structs/EntityStatePDU)|[SmoothDeadReckoning](#smooth-dead-reckoning)([FEntityStatePDU](../Structs/EntityStatePDU) DeadReckonPDUToSmooth)|Smooths the dead reckoned PDUs over a set time frame|
|Public|virtual|void|[TickComponent](#tick-component)(float DeltaTime, [ELevelTick](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Engine/ELevelTick/) TickType, [FActorComponentTickFunction](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Engine/FActorComponenttickFunction/)* ThisTickFunction)|Function called every frame on this ActorComponent|
|Private||void|[UpdateCommoneEntityStateInfo](#update-common-entity-state-info)([FEntityStatePDU](../Structs/EntityStatePDU) NewEntityStatePDU)|Updates information from an entity state PDU to this actor|

[Back to Top](#dis-receive-component)

---

## Details

### Dead Reckoning Smoothing Period Seconds

```cpp
public float DeadReckoningSmoothingPeriodSeconds = 0.5f
```

Category: `GRILL DIS|DIS Receive Component|DIS Settings`  
Edit Condition: ```PerformDeadReckoning && PerformDeadReckoningSmoothing```

Number of seconds to smooth between dead reckoned information and packet information if dead reckoning is enabled.

[Back to Top](#dis-receive-component)

---

### Delta Time Since Last PDU

```cpp
private float DeltaTimeSinceLastPDU = 0
```

The time in seconds since the last PDU was received.

[Back to Top](#dis-receive-component)

---

### DIS Culling Distance

```cpp
public float DISCullingDistance = 0.0f
```

Category: `GRILL DIS|DIS Receive Component|DIS Settings`

The distance in Unreal units from the camera that culling should begin happening.

[Back to Top](#dis-receive-component)

---

### DIS Culling Mode

```cpp
EDISCullingMode DISCullingMode = EDISCullingMode::None
```

Category: `GRILL DIS|DIS Receive Component|DIS Settings`

Determines what all DIS info should be culled. Allows for updates to happen less frequently for entities that aren't currently important.  
The distance that culling should happen is handled by the DISCullingDistance variable.

[Back to Top](#dis-receive-component)

---

### DIS Timeout Seconds

```cpp
public float DISTimeoutSeconds = 30.0f
```

Category: `GRILL DIS|DIS Receive Component|DIS Settings`

The time to live for the entity. Gets reset every time a new Entity State PDU is received by the sim.

[Back to Top](#dis-receive-component)

---

### Entity ECEF Location Difference

```cpp
private TArray<double> EntityECEFLocationDifference
```

The difference between the entity's current and previous ECEF locations.

[Back to Top](#dis-receive-component)

---

### Entity Force ID

```cpp
public EForceID EntityForceID
```

Category: `GRILL DIS|DIS Receive Component|DIS Info`

The Force ID of the associated entity. Specifies the team or side the DIS entity is on.

[Back to Top](#dis-receive-component)

---

### Entity ID

```cpp
public FEntityID EntityID
```

Category: `GRILL DIS|DIS Receive Component|DIS Info`

The Entity ID of the associated entity. Each Entity ID should be unique to an entity in the sim.

[Back to Top](#dis-receive-component)

---

### Entity Marking

```cpp
public FString EntityMarking
```

Category: `GRILL DIS|DIS Receive Component|DIS Info`

The Entity Marking of the associated entity. Designates a friendly name for the DIS entity.  
Max of 11 characters should be used. If more than 11 are used, it will be truncated.

[Back to Top](#dis-receive-component)

---

### Entity Rotation Difference

```cpp
private FRotator EntityRotationDifference
```

The difference between the entity's current and previous rotations.

[Back to Top](#dis-receive-component)

---

### Entity Type

```cpp
public FEntityType EntityType
```

Category: `GRILL DIS|DIS Receive Component|DIS Info`

The Entity Type of the associated entity. Specifies the kind of entity, the country of design, the domain, the specific identification of the entity, and any extra information necessary for describing the entity.

[Back to Top](#dis-receive-component)

---

### Geo Referencing System

```cpp
private AGeoReferencingSystem* GeoReferencingSystem
```

A reference to the Unreal Engine georeferencing system.

[Back to Top](#dis-receive-component)

---

### Ground Clamping Collision Channel

```cpp
public TEnumAsByte<ETraceTypeQuery> GoundClampingCollisionChannel = UEngineTypes::ConvertToTraceType(ECollisionChannel::ECC_Visibility)
```

Category: `GRILL DIS|DIS Receive Component|DIS Settings`

The collision channel to use for ground clamping.

[Back to Top](#dis-receive-component)

---

### Latest Entity State PDU Timestamp

```cpp
public FDateTime LatestEntityStatePDUTimestamp
```

Category: `GRILL DIS|DIS Receive Component|DIS Info`

The timestamp that the most recent Entity State PDU was received at by the DISComponent.

[Back to Top](#dis-receive-component)

---

### Most Recent Dead Reckoned Entity State PDU

```cpp
public FEntityStatePDU MostRecentDeadReckonedEntityStatePDU
```

Category: `GRILL DIS|DIS Receive Component|DIS Info`

The most recent Dead Reckoned Entity State PDU that has been calculated.

[Back to Top](#dis-receive-component)

---

### Most Recent Entity State PDU

```cpp
public FEntityStatePDU MostRecentEntityStatePDU
```

Category: `GRILL DIS|DIS Receive Component|DIS Info`

The most recent Entity State PDU that has been received.

[Back to Top](#dis-receive-component)

---

### Number Entity State PDUs Received

```cpp
private int NumberEntityStatePDUsReceived = 0
```

The number of entity state pdus that have been received for this entity.

[Back to Top](#dis-receive-component)

---

### Perform Dead Reckoning

```cpp
public bool PerformDeadReckoning = true
```

Category: `GRILL DIS|DIS Receive Component|DIS Settings`

Whether or not dead reckoning should be performed for this entity.

[Back to Top](#dis-receive-component)

---

### Perform DeadReckoning Smoothing

```cpp
public bool PerformDeadReckoningSmoothing = true
```

Category: `GRILL DIS|DIS Receive Component|DIS Settings`

Edit Condition: `PerformDeadReckoning`

Whether or not dead reckoning should be locally smoothed for this entity.

[Back to Top](#dis-receive-component)

---

### Perform Ground Clamping

```cpp
public EGroundClampingMode PerformGroundClamping = EGroundClampingMode::GroundClampWithDISOptions
```

Category: `GRILL DIS|DIS Receive Component|DIS Settings`

Determines how this entity should be ground clamped.

[Back to Top](#dis-receive-component)

---

### Spawned From Network

```cpp
public bool SpawnedFromNetwork = false
```

Category: `GRILL DIS|DIS Receive Component|DIS Info`

Whether or not the associated entity was spawned by the network or not.

[Back to Top](#dis-receive-component)

---

### On Dead Reckoning Update

```cpp
public FDeadReckoningUpdate OnDeadReckoningUpdate
```

Category: `GRILL DIS|DIS Receive Component|Event`

Called after a dead reckoning update is performed by the component.  
Passes out an Entity State PDU with updated dead reckoning variables as a parameter.

[Back to Top](#dis-receive-component)

---

### On Ground Clamping Update

```cpp
public FGroundClampingUpdate OnGroundClampingUpdate
```

Category: `GRILL DIS|DIS Receive Component|Event`

Called after Ground Clamping is performed by the component.  
Passes ground clamp transforms (if clamping multiple points) as a parameter.

NOTE: Gets called after receiving Entity State PDUs or finishing Dead Reckoning Updates if Ground Clamping is enabled on the DISComponent.  
Respective Entity State and Dead Reckoning events are called first. Implementing Ground Clamping location updates on top of these event may cause jitter in actor location.

[Back to Top](#dis-receive-component)

---

### On Received Detonation PDU

```cpp
public FReceivedDetonationPDU OnReceivedDetonationPDU
```

Category: `GRILL DIS|DIS Receive Component|Event`

Called after a Detonation PDU is received by the component.  
Passes the Detonation PDU that was received as a parameter.

[Back to Top](#dis-receive-component)

---

### On Received Entity State PDU

```cpp
public FReceivedEntityStatePDU OnReceivedEntityStatePDU
```

Category: `GRILL DIS|DIS Receive Component|Event`

Called after an Entity State PDU is received by the component. The component updates associated variables prior to broadcasting this event.  
Passes the Entity State PDU that was received as a parameter.

[Back to Top](#dis-receive-component)

---

### On Received Entity State Update PDU

```cpp
public FReceivedEntityStateUpdatePDU OnReceivedEntityStateUpdatePDU
```

Category: `GRILL DIS|DIS Receive Component|Event`

Called after an Entity State Update PDU is received by the component. The component updates associated variables prior to broadcasting this event.  
Passes the Entity State Update PDU that was received as a parameter.

[Back to Top](#dis-receive-component)

---

### On Received Fire PDU

```cpp
public FReceivedFirePDU OnReceivedFirePDU
```

Category: `GRILL DIS|DIS Receive Component|Event`

Called after a Fire PDU is received by the component.  
Passes the Fire PDU that was received as a parameter.

[Back to Top](#dis-receive-component)

---

### On Received Remove Entity PDU

```cpp
public FReceivedRemoveEntityPDU OnReceivedRemoveEntityPDU
```

Category: `GRILL DIS|DIS Receive Component|Event`

Called after a Remove Entity PDU is received by the component.  
Passes the Remove Entity PDU that was received as a parameter.

[Back to Top](#dis-receive-component)

---

### On Received Start Resume PDU

```cpp
public FReceivedStartResumePDU OnReceivedStartResumePDU
```

Category: `GRILL DIS|DIS Receive Component|Event`

Called after a Start/Resume PDU is received by the component.  
Passes the Start/Resume PDU that was received as a parameter.

[Back to Top](#dis-receive-component)

---

### On Received Stop Freeze PDU

```cpp
public FReceivedStopFreezePDU OnReceivedStopFreezePDU
```

Category: `GRILL DIS|DIS Receive Component|Event`

Called after a Stop/Freeze PDU is received by the component.  
Passes the Stop/Freeze PDU that was received as a parameter.

[Back to Top](#dis-receive-component)

---

### UDISReceiveCompontent Default Constructor

```cpp
public UDISReceiveComponent()
```

Default constructor.

[Back to Top](#dis-receive-component)

---

### Begin Play

```cpp
virtual void BeginPlay() override
```

Called  when the game starts.

[Back to Top](#dis-receive-component)

---

### Do Dead Reckoning

```cpp
public DoDeadReckoning
(
  float DeltaTime
)
```

Calculates the dead reckoned PDU with given time DeltaTime.

|Parameter|Description|
|---|---|
|DeltaTime|The time since the last tick|

[Back to Top](#dis-receive-component)

---

### Ground Clamping

```cpp
public void GroundClamping()
```

Category: `GRILL DIS|DIS Receive Component`

Clamps an entity to the ground. Should call OnGroundClampingUpdate event when finished.

[Back to Top](#dis-receive-component)

---

### Ground Clamping_Implementation

```cpp
private virtual void GroundClamping_Implementation()
```

Clamps an entity to the ground. Verifies that the entity is of ground domain, is not a munition, and is owned by a different sim prior to clamping.  
Calls OnGroundClampingUpdate event when finished.

[Back to Top](#dis-receive-component)

---

### Handle Detonation PDU

```cpp
public void HandleDetonationPDU
(
  FDetonationPDU DetonationPDUIn
)
```

Handles receipt of a new detonation PDU.

|Parameter|Description|
|---|---|
|DetonationPDUIn|The detonation PDU being handled|

[Back to Top](#dis-receive-component)

---

### Handle Entity State PDU

```cpp
public void HandleEntityStatePDU
(
  FEntityStatePDU NewEntityStatePDU
)
```

Handles receipt of a new entity state PDU.

|Parameter|Description|
|---|---|
|NewEntityStatePDU|The entity state PDU being handled|

[Back to Top](#dis-receive-component)

---

### Handle Entity State Update PDU

```cpp
public void HandleEntityStateUpdatePDU
(
  FEntityStateUpdatePDU NewEntityStateUpdatePDU
)
```

Handles receipt of a new entity state update PDU.

|Parameter|Description|
|---|---|
|NewEntityStateUpdatePDU|The entity state update PDU being handled|

[Back to Top](#dis-receive-component)

---

### Handle Fire PDU

```cpp
public void HandleFirePDU
(
  FFirePDU FirePDUIn
)
```

Handles receipt of a new fire PDU.

|Parameter|Description|
|---|---|
|FirePDUIn|The fire PDU being handled|

[Back to Top](#dis-receive-component)

---

### Handle Remove Entity PDU

```cpp
public void HandleRemoveEntityPDU
(
  FRemoveEntityPDU RemoveEntityPDUIn
)
```

Handles receipt of a new remove entity PDU.

|Parameter|Description|
|---|---|
|RemoveEntityPDUIn|The remove entity PDU being handled|

[Back to Top](#dis-receive-component)

---

### Handle Start Resume PDU

```cpp
public void HandleStartResumePDU
(
  FStartResumePDU StartResumePDUIn
)
```

Handles receipt of a new start resume PDU.

|Parameter|Description|
|---|---|
|StartResumePDUIn|The start/resume PDU being handled|

[Back to Top](#dis-receive-component)

---

### Handle Stop Freeze PDU

```cpp
public void HandleStopFreezePDU
(
  FStopFreezePDU StopFreezePDUIn
)
```

Handles receipt of a new stop freeze PDU.

|Parameter|Description|
|---|---|
|StopFreezePDUIn|The stop/freeze PDU being handled|

[Back to Top](#dis-receive-component)

---

### Initialize Component

```cpp
public virtual void InitializeComponent() override
```

Initializes the component.

See [Unreal Enigine Docs|Initialize Component](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Components/UActorComponent/InitializeComponent/) for more information.

[Back to Top](#dis-receive-component)

---

### Smooth Dead Reckoning

```cpp
private FEntityStatePDU SmoothDeadReckoning
(
  FEntityStatePDU DeadReckonPDUToSmooth
)
```

Smooths the dead reckoned PDUs over a set time frame.

|Parameter|Description|
|---|---|
|DeadReckonPDUToSmooth|The dead reckoning pdu to use for this smoothing|

|Returns|
|A new entity state PDU to use with smoothed values|

[Back to Top](#dis-receive-component)

---

### Tick Component

```cpp
public virtual void TickComponent
(
  float DeltaTime,
  ELevelTick TickType,
  FActorComponentTickFunction* ThisTickFunction
) override
```

Function called every frame on this ActorComponent.

See [Unreal Engine|TickComponent](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Components/UActorComponent/TickComponent/) for more information.

|Parameter|Description|
|---|---|
|DeltaTime|The time since the last tick|
|TickType|The kind of tick this is, for example, are we paused, or 'simulating' in the editor|
|ThisTickFunction|Internal tick function struct that caused this to run|

[Back to Top](#dis-receive-component)

---

### Update Common Entity State Info

```cpp
private void UpdateCommonEntityStateInfo
(
  FEntityStatePDU NewEntityStatePDU
)
```

Updates information from an entity state PDU to this actor.

[Back to Top](#dis-receive-component)

---
