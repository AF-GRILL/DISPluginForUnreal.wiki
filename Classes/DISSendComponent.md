# DIS Send Component

The DISSendComponent handles basic sending DIS functionality.  
It should be attached to actors where sending DIS is desired.

By default the DISSendComponent offers automatic Entity State PDU sending  
for the associated DIS Entity. Maintains a list of appropriate  
DIS variables (such as Entity ID).  

```cpp
class UDISSendComponent
  : public UActorComponent
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* [TimerManager.h](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/FTimermanager/)
* [DISEnumsAndStructs.h](./DISEnumsAndStructs)
* [PDUMasterInclude.h](./PDUMasterInclude)
* [UDPSubsystem.h](./UDPSubsystem)
* [Components/ActorComponent.h](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Components/UActorComponent/)

[Back to Top](#dis-send-component)

---

## Members

||||Name|Description|
|---|---|---:|---|---|
|Public||[EDeadReckoningAlgorithm](../Enums/DeadReckoningAlgorithm)|[DeadReckoningAlgorithm](#dead-reckoning-algorithm)|The dead reckoning algorithm to use|
|Public||float|[DeadReckoningOrientationThresholdDegrees](#dead-reckoning-orientation-threshold-degrees)|If the dead reckoning orientation deviates more than this value away from the actual orientation, a new Entity State PDU will be sent|
|Public||float|[DeadReckoningPositionThresholdMeters](#dead-reckoning-position-threshold-meters)|If the dead reckoning position deviates more than this value away from the actual position in any axis, a new Entity State PDU will be sent|
|Private||float|[DeltaTimeSinceLastPDU](#delta-time-since-last-pdu)|The time in seconds since the last PDU was recieved for this entity|
|Private||[ADISGameManager](./DISGameManager)*|[DISGameManager](#dis-game-manager)|A reference to the DIS game manager|
|Public||float|[DISHeartbeatSeconds](#dis-heartbeat-seconds)|How often an Entity State PDU should be sent out for this entity|
|Public||int32|[EntityAppearance](#entity-appearance)|Specifies the dynamic changes to the entities appearance attributes|
|Public||int32|[EntityCapabilities](#entity-capabilities)|The DIS Capabilities that the entity should have|
|Public||[EForceID](../Enums/ForceID)|[EntityForceID](#entity-force-id)|Specifies the team or side the DIS entity is on|
|Public||[FEntityID](../Structs/EntityID)|[EntityID](#entity-id)|The Entity ID of the associated entity|
|Public||[FString](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/FString/)|[EntityMarking](#entity-marking)|Designates a friendly name for the DIS entity|
|Public||float|[EntityStateCalculationRate](#entity-state-calculation-rate)|The rate at which the timer that calculates the current linear velocity, linear acceleration, and angular acceleration of the entity gets executed|
|Public||[EEntityStateSendingMode](../Enums/EntityStateSendingMode)|[EntityStatePDUSendingMode](#entity-state-pdu-sending-mode)|Dictates if none are sent, Entity State PDUs are sent, or Entity State Update PDUs are sent|
|Public||[FEntityType](../Structs/EntityType)|[EntityType](#entity-type)|pecifies the kind of entity, the country of design, the domain, the specific identification of the entity, and any extra information necessary for describing the entity|
|Private||[AGeoReferencingSystem](https://docs.unrealengine.com/4.27/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)*|[GeoReferencingSystem](#geo-referencing-system)|A reference to Unreal Engine's GeoReferencing system|
|Private||[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[LastCalculatedAngularVelocity](#last-calculated-angular-velocity)|The angluar velocity at the last calculation step|
|Private||[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[LastCalculatedBodyLinearAcceleration](#last-calculated-body-linear-acceleration)|The body linear acceleration at the last calculation step|
|Private||[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[LastCalculatedBodyLinearVelocity](#last-calculated-body-linear-velocity)|The body linear velocity at the last calculation step|
|Private||[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[LastCalculatedECEFLinearAcceleration](#last-calculated-ecef-linear-acceleration)|The ECEF linear acceleration at the last calculation step|
|Private||[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[LastCalculatedECEFLinearVelocity](#last-calculated-ecef-linear-velocity)|The ECEF linear velocity at the last calculation step|
|Private||[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[LastCalculatedUnrealLinearVelocity](#last-calculated-unreal-linear-velocity)|The Unreal linear velocity at the last calculation step|
|Private||[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[LastCalculatedUnrealLocation](#last-calculated-unreal-location)|The Unreal location at the last calculation step|
|Private||[FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/)|[LastCalculatedUnrealRotation](#last-calculated-unreal-rotation)|The Unreal rotation at the last calculation step|
|Public||[FEntityStatePDU](../Structs/EntityStatePDU)|[MostRecentDeadReckonedEntityStatePDU](#most-recent-dead-reckoned-entity-state-pdu)|The most recent Dead Reckoned Entity State PDU that has been calculated|
|Public||[FEntityStatePDU](../Structs/EntityStatePDU)|[MostRecentEntityStatePDU](#most-recent-entity-state-pdu)|The most recent Entity State PDU that has been received|
|Private||float|[TimeOfLastParametersCalculation](#time-of-last-parameters-calculation)|The time at which the last parameter was calculated in seconds since game start|
|Private||[UUDPSubSystem](./UDPSubsystem)*|UDPSubsystem|A reference to the UDP subsystem|
|Private||[FTimerHandle](https://docs.unrealengine.com/4.26/en-US/API/Runtime/Engine/Engine/FTimerHandle/)|[UpdateEntityStateCalculationsHandle](#update-entity-state-calculations-handle)|A handle to the time that triggers entity state update calculations|

[Back to Top](#dis-send-component)

---

## Constructors

||Name|Description|
|---|---|---|
|Public|[UDISSendComponent](#udissendcompontent-default-constructor)()|Default constructor|

[Back to Top](#dis-send-component)

---

## Functions

||||Name|Description|
|---|---|---:|---|---|
|Protected|virtual|void|[BeginPlay](#begin-play)()|Called when the game starts|
|Public||[FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)|[CalculateAngularVelocity](#calculate-angular-velocity)()|Calculates the Angular Velocity of the entity that this component is attached to|
|Public||void|[CalculateBodyLinearVelocityAndAcceleration](#calculate-body-linear-velocity-and-acceleration)([FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) AngularVelocity, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& BodyLinearVelocity, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& BodyLinearAcceleration)|Calculates the Linear Velocity and Linear Acceleration of the entity that this component is attached to|
|Public||void|[CalculateECEFLinearVelocityAndAcceleration](#calculate-ecef-linear-velocity-and-acceleration)([FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& ECEFLinearVelocity, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& ECEFLinearAcceleration)|Calculates the Linear Velocity and Linear Acceleration of the entity that this component is attached to|
|Public||bool|[CheckDeadReckoningThreshold](#check-dead-reckoning-threshold)()|Compares the current Dead Reckoning location/orientation to the actual location/orientation of the entity|
|Public||bool|[CheckOrientationMatrixThreshold](#check-orientation-matrix-threshold)()|Checks whether or not the orientation threshold between the actual orientation and Dead Reckoning orientation has been exceeded|
|Public||bool|[CheckOrientationQuaternionThreshold](#check-orientation-quaternion-threshold)()|Checks whether or not the orientation threshold between the actual orientation and Dead Reckoning orientation has been exceeded|
|Protected||bool|[EmitAppropriatePDU](#emit-appropriate-pdu)([FEntityStatePDU](../Structs/EntityStatePDU) pduToSend)|Takes in an Entity State PDU and emits it as an Entity State or Entity State Update PDU|
|Protected|virtual|void|[EndPlay](#end-play)(const [EEndPlayReason::Type](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Engine/EEndPlayReason__Type/) EndPlayReason)|Overridable function called whenever this actor is being removed from a level|
|Public||[FEntityStatePDU](../Structs/EntityStatePDU)|[FormEntityStatePDU](#form-entity-state-pdu)()|Forms an Entity State PDU based on current known information about the Entity|
|Public||bool|[SendEntityStatePDU](#send-entity-state-pdu)()|Attempts to send an updated Entity State or Entity State Update PDU|
|Public||void|[SetDeadReckoningAlgorithm](#set-dead-reckoning-algorithm)([EDeadReckoningAlgorithm](../Enums/DeadReckoningAlgorithm) NewDeadReckoningAlgorithm)|Updates the Dead Reckoning algorithm being used by the Send Component|
|Public||void|[SetEntityAppearance](#set-entity-appearance)(int32 NewEntityAppearance)|Updates the appearance of the entity|
|Public||void|[SetEntityCapabilities](#set-entity-capabilities)(int32 NewEntityCapabilities)|Updates the Capabilities that the entity has|
|Public|virtual|void|[TickComponent](#tick-component)(float DeltaTime, [ELevelTick](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Engine/ELevelTick/) TickType, [FActorComponentTickFunction](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Engine/FActorComponenttickFunction/)* ThisTickFunction)|Function called every frame on this ActorComponent|
|Protected||void|[UpdateEntityStateCalculations](#update-entity-state-calculations)()|Updates last calculated linear velocity, linear acceleration, and angular velocity|

[Back to Top](#dis-send-component)

---

## Details

### Dead Reckoning Algorithm

```cpp
public EDeadReckoningAlgorithm DeadReckoningAlgorithm = EDeadReckoningAlgorithm::Static
```

Category: `GRILL DIS|DIS Send Component|DIS Settings`

The dead reckoning algorithm to use.

[Back to Top](#dis-send-component)

---

### Dead Reckoning Orientation Threshold Degrees

```cpp
public float DeadReckoningOrientationThresholdDegrees = 3
```

Category: `GRILL DIS|DIS Send Component|DIS Settings`  
Minimum Value: `0`

The orientation threshold to use for dead reckoning. If the dead reckoning orientation deviates more than this value away from the actual orientation, a new Entity State PDU will be sent.  
This value should be in degrees.

[Back to Top](#dis-send-component)

---

### Dead Reckoning Position Threshold Meters

```cpp
public float DeadReckoningPositionThresholdMeters = 1
```

Category: `GRILL DIS|DIS Send Component|DIS Settings`  
Minimum Value: `0`

The position threshold to use for dead reckoning. If the dead reckoning position deviates more than this value away from the actual position in any axis, a new Entity State PDU will be sent.  
This value should be in meters.

[Back to Top](#dis-send-component)

---

### Delta Time Since Last PDU

```cpp
private float DeltaTimeSinceLastPDU = 0
```

The time in seconds since the last PDU was recieved for this entity.

[Back to Top](#dis-send-component)

---

### DIS Game Manager

```cpp
private ADISGameManager* DISGameManager
```

A reference to the DIS game manager.

[Back to Top](#dis-send-component)

---

### DIS Heartbeat Seconds

```cpp
public float DISHeartbeatSeconds = 5.0f
```

Category: `GRILL DIS|DIS Send Component|DIS Settings`  
Minimum Value: `0`

How often an Entity State PDU should be sent out for this entity.  
Timer gets reset if an Entity State PDU gets sent out by this component by another means (ex: threshold clipping).

[Back to Top](#dis-send-component)

---

### Entity Appearance

```cpp
public int32 EntityAppearance = 0
```

Category: `GRILL DIS|DIS Send Component|DIS Settings`  
Minimum Value: `0`

Specifies the dynamic changes to the entities appearance attributes.

[Back to Top](#dis-send-component)

---

### Entity Capabilities

```cpp
public int32 EntityCapabilities = 0
```

Category: `GRILL DIS|DIS Send Component|DIS Settings`  
Minimum Value: `0`

The DIS Capabilities that the entity should have. Int representation of a collection of boolean fields which describe the capabilities of the entity.

[Back to Top](#dis-send-component)

---

### Entity Force ID

```cpp
public EForceID EntityForceID
```

Category: `GRILL DIS|DIS Send Component|DIS Info`

The Force ID of the associated entity. Specifies the team or side the DIS entity is on.

[Back to Top](#dis-send-component)

---

### Entity ID

```cpp
public FEntityID EntityID
```

Category: `GRILL DIS|DIS Send Component|DIS Info`

The Entity ID of the associated entity. Each Entity ID should be unique to an entity in the sim.

[Back to Top](#dis-send-component)

---

### Entity Marking

```cpp
public FString EntityMarking
```

Category: `GRILL DIS|DIS Send Component|DIS Info`

The Entity Marking of the associated entity. Designates a friendly name for the DIS entity.  
Max of 11 characters should be used. If more than 11 are used, it will be truncated.

[Back to Top](#dis-send-component)

---

### Entity State Calculation Rate

```cpp
public float EntityStateCalculationRate = 0.1f
```

Category: `GRILL DIS|DIS Send Component|DIS Settings`  
Minimum Value: `0.01`

The rate at which the timer that calculates the current linear velocity, linear acceleration, and angular acceleration of the entity gets executed.  
The values calculated by this timer get utilized when forming an Entity State PDU.

[Back to Top](#dis-send-component)

---

### Entity State PDU Sending Mode

```cpp
public EEntityStateSendingMode EntityStatePDUSendingMode
```

Category: `GRILL DIS|DIS Send Component|DIS Settings`

The sending mode that this entity should use for Entity State PDUs.  
Dictates if none are sent, Entity State PDUs are sent, or Entity State Update PDUs are sent.  
Distribution of Entity State PDUs are handled internally by the DIS Component via the overridable "SendEntityStatePDU" function.

[Back to Top](#dis-send-component)

---

### Entity Type

```cpp
public FEntityType EntityType
```

Category: `GRILL DIS|DIS Send Component|DIS Info`

The Entity Type of the associated entity. Specifies the kind of entity, the country of design,  
the domain, the specific identification of the entity, and any extra information necessary for describing the entity.

[Back to Top](#dis-send-component)

---

### Geo Referencing System

```cpp
private AGeoReferencingSystem* GeoReferencingSystem
```

A reference to Unreal Engine's GeoReferencing system.

[Back to Top](#dis-send-component)

---

### Last Calculated Angular Velocity

```cpp
private FVector LastCalculatedAngularVelocity
```

The angluar velocity at the last calculation step.

[Back to Top](#dis-send-component)

---

### Last Calculated Body Linear Acceleration

```cpp
private FVector LastCalculatedBodyLinearAcceleration
```

The body linear acceleration at the last calculation step.

[Back to Top](#dis-send-component)

---

### Last Calculated Body Linear Velocity

```cpp
private FVector LastCalculatedBodyLinearVelocity
```

The body linear velocity at the last calculation step.

[Back to Top](#dis-send-component)

---

### Last Calculated ECEF Linear Acceleration

```cpp
private FVector LastCalculatedECEFLinearAcceleration
```

The ECEF linear acceleration at the last calculation step.

[Back to Top](#dis-send-component)

---

### Last Calculated ECEF Linear Velocity

```cpp
private FVector LastCalculatedECEFLinearVelocity
```

The ECEF linear velocity at the last calculation step.

[Back to Top](#dis-send-component)

---

### Last Calculated Unreal Linear Velocity

```cpp
private FVector LastCalculatedUnrealLinearVelocity
```

The Unreal linear velocity at the last calculation step.

[Back to Top](#dis-send-component)

---

### Last Calculated Unreal Location

```cpp
private FVector LastCalculatedUnrealLocation
```

The Unreal location at the last calculation step.

[Back to Top](#dis-send-component)

---

### Last Calculated Unreal Rotation

```cpp
private FRotator LastCalculatedUnrealRotation
```

The Unreal rotation at the last calculation step.

[Back to Top](#dis-send-component)

---

### Most Recent Dead Reckoned Entity State PDU

```cpp
public FEntityStatePDU MostRecentDeadReckonedEntityStatePDU
```

Category: `GRILL DIS|DIS Receive Component|DIS Info`

The most recent Dead Reckoned Entity State PDU that has been calculated.

[Back to Top](#dis-send-component)

---

### Most Recent Entity State PDU

```cpp
public FEntityStatePDU MostRecentEntityStatePDU
```

Category: `GRILL DIS|DIS Receive Component|DIS Info`

The most recent Entity State PDU that has been received.

[Back to Top](#dis-send-component)

---

### Time Of Last Parameters Calculation

```cpp
private float TimeOfLastParametersCalculation
```

The time at which the last parameter was calculated in seconds since game start.

[Back to Top](#dis-send-component)

---

### UDP Subsystem

```cpp
private UUDPSubsystem* UDPSubsystem
```

A reference to the UDP subsystem.

[Back to Top](#dis-send-component)

---

### Update Entity State Calculations Handle

```cpp
private FTimerHandle UpdateEntityStateCalculationsHandle
```

A handle to the time that triggers entity state update calculations.

[Back to Top](#dis-send-component)

---

### UDISSendCompontent Default Constructor

```cpp
public UDISSendComponent()
```

Default constructor.

[Back to Top](#dis-send-component)

---

### Begin Play

```cpp
virtual void BeginPlay() override
```

Called  when the game starts.

[Back to Top](#dis-send-component)

---

### Calculate Angular Velocity

```cpp
public FVector CalculateAngularVelocity()
```

Category: `GRILL DIS|DIS Send Component`

Calculates the Angular Velocity of the entity that this component is attached to.  
Returns an FVector containing the angular velocity in radians per second.

[Back to Top](#dis-send-component)

---

### Calculate Body Linear Velocity And Acceleration

```cpp
public void CalculateBodyLinearVelocityAndAcceleration
(
  FVector AngularVelocity,
  FVector& BodyLinearVelocity,
  FVector& BodyLinearAcceleration
)
```

Category: `GRILL DIS|DIS Send Component`

Calculates the Linear Velocity and Linear Acceleration of the entity that this component is attached to. Calculates them in terms of entity body coordinates.  

|Parameter|Description|
|---|---|
|AngularVelocity|The current angular velocity of the entity|
|BodyLinearVelocity|The linear velocity of the entity in Body coordinates| 
|BodyLinearAcceleration|The linear acceleration of the entity in Body coordinates| 

[Back to Top](#dis-send-component)

---

### Calculate ECEF Linear Velocity And Acceleration

```cpp
public void CalculateECEFLinearVelocityAndAcceleration
(
  FVector& ECEFLinearVelocity,
  FVector& ECEFLinearAcceleration
)
```

Category: `GRILL DIS|DIS Send Component`

Calculates the Linear Velocity and Linear Acceleration of the entity that this component is attached to. Calculates them in terms of ECEF coordinates.

|Parameter|Description|
|---|---|
|ECEFLinearVelocity|The linear velocity of the entity in ECEF coordinates|
|ECEFLinearAcceleration|The linear acceleration of the entity in ECEF coordinates|

[Back to Top](#dis-send-component)

---

### Check Dead Reckoning Threshold

```cpp
public bool CheckDeadReckoningThreshold()
```

Category: `GRILL DIS|DIS Send Component`

Compares the current Dead Reckoning location/orientation to the actual location/orientation of the entity.

|Returns|
|---|
|True if the comparison is outside of the Dead Reckoning threshold|

[Back to Top](#dis-send-component)

---

### Check Orientation Matrix Threshold

```cpp
public bool CheckOrientationMatrixThreshold()
```

Category: `GRILL DIS|DIS Send Component`

Checks whether or not the orientation threshold between the actual orientation and Dead Reckoning orientation has been exceeded. Utilizes matrices to calculate it.

|Returns|
|---|
|True if the comparison is outside of the orientation threshold|

[Back to Top](#dis-send-component)

---

### Check Orientation Quaternion Threshold

```cpp
public bool CheckOrientationQuaternionThreshold()
```

Category: `GRILL DIS|DIS Send Component`

Checks whether or not the orientation threshold between the actual orientation and Dead Reckoning orientation has been exceeded. Utilizes quaternions to calculate it.

|Returns|
|---|
|True if the comparison is outside of the orientation threshold|

[Back to Top](#dis-send-component)

---

### Emit Appropriate PDU

```cpp
protected bool EmitAppropriatePDU
(
  FEntityStatePDU pduToSend
)
```

Takes in an Entity State PDU and emits it as an Entity State or Entity State Update PDU. Decides based on what EntityStatePDUSendingMode is set to.

|Parameter|Description|
|---|---|
|pduToSend|The Entity State PDU to emit|

|Returns|
|---|
|True if packets were sent correctly|

[Back to Top](#dis-send-component)

---

### End Play

```cpp
protected virtual void EndPlay
(
  const EEndPlayReason::Type EndPlayReason
) override
```

Overridable function called whenever this actor is being removed from a level.

|Parameter|Description|
|---|---|
|EndPlayReason||

[Back to Top](#dis-send-component)

---

### Form Entity State PDU

```cpp
public FEntityStatePDU FormEntityStatePDU()
```

Category: `GRILL DIS|DIS Send Component`

Forms an Entity State PDU based on current known information about the Entity.

|Returns|
|---|
|The Entity State PDU that was formed|

[Back to Top](#dis-send-component)

---

### Send Entity State PDU

```cpp
public bool SendEntityStatePDU()
```

Category: `GRILL DIS|DIS Send Component`

Attempts to send an updated Entity State or Entity State Update PDU. Checks Dead Reckoning threshold prior to sending.

|Returns|
|---|
|True if an entity state PDU or entity state update PDU was sent|

[Back to Top](#dis-send-component)

---

### Set Dead Reckoning Algorithm

```cpp
public void SetDeadReckoningAlgorithm
(
  EDeadReckoningAlgorithm NewDeadReckoningAlgorithm
)
```

Category: `GRILL DIS|DIS Send Component`

Updates the Dead Reckoning algorithm being used by the Send Component.

|Parameter|Description|
|---|---|
|NewDeadReckoningAlgorithm|The new dead reckoning algorithm to use|

[Back to Top](#dis-send-component)

---

### Set Entity Appearance

```cpp
public void SetEntityAppearance
(
  int32 NewEntityAppearance
)
```

Category: `GRILL DIS|DIS Send Component`

Updates the appearance of the entity.

|Parameter|Description|
|---|---|
|NewEntityAppearance|The new appearance that the entity has|

[Back to Top](#dis-send-component)

---

### Set Entity Capabilities

```cpp
public void SetEntityCapabilities
(
  int32 NewEntityCapabilities
)
```

Updates the Capabilities that the entity has.

|Parameter|Description|
|---|---|
|NewEntityCapabilities|The new DIS capabilities that the entity has|

[Back to Top](#dis-send-component)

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

[Back to Top](#dis-send-component)

---

### Update Entity State Calculations

```cpp
protected void UpdateEntityStateCalculations()
```

Updates last calculated linear velocity, linear acceleration, and angular velocity.

[Back to Top](#dis-send-component)

---
