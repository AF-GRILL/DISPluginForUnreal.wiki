# class `ADISGameManager` 

```
class ADISGameManager
  : public AInfo
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  ADISGameManager()` | 
`public void HandleEntityStatePDU(`[`FEntityStatePDU`](#struct-fentitystatepdu)` entitystatepduin)` | Delegates the given Entity State PDU to the appropriate DIS Entity actor.
`public void HandleEntityStateUpdatePDU(`[`FEntityStateUpdatePDU`](#struct-fentitystateupdatepdu)` entitystateupdatepduin)` | Delegates the given Entity State Update PDU to the appropriate DIS Entity actor.
`public void HandleFirePDU(`[`FFirePDU`](#struct-ffirepdu)` firepduin)` | Delegates the given Fire PDU to the appropriate DIS Entity actor.
`public void HandleDetonationPDU(`[`FDetonationPDU`](#struct-fdetonationpdu)` detonationpduin)` | Delegates the given Detonation PDU to the appropriate DIS Entity actor.
`public void HandleRemoveEntityPDU(`[`FRemoveEntityPDU`](#struct-fremoveentitypdu)` removeentitypduin)` | Delegates the given Remove Entity PDU to the appropriate DIS Entity actor.
`public void HandleStopFreezePDU(`[`FStopFreezePDU`](#struct-fstopfreezepdu)` stopfreezepduin)` | Delegates the given Stop/Freeze PDU to the appropriate DIS Entity actor.
`public void HandleStartResumePDU(`[`FStartResumePDU`](#struct-fstartresumepdu)` startresumepduin)` | Delegates the given Start/Resume PDU to the appropriate DIS Entity actor.
`public void AddDISEntityToMap(`[`FEntityID`](#struct-fentityid)` entityidtoadd,aactor * entitytoadd)` | Adds a new entry to the DIS Entity map.
`public bool RemoveDISEntityFromMap(`[`FEntityID`](#struct-fentityid)` entityidtoremove)` | Removes the entry correlating to the given Entity ID from the DIS Entity map.
`public  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` | 
`protected TMap< `[`FEntityType`](#struct-fentitytype)`, TSoftClassPtr< AActor > > DISClassMappings` | The mapping between DIS Enumerations and corresponding entity classes.
`protected std::map< `[`FEntityType`](#struct-fentitytype)`, TSoftClassPtr< AActor > > RawDISClassMappings` | 
`protected TMap< `[`FEntityID`](#struct-fentityid)`, AActor * > DISActorMappings` | The mapping between DIS Entity IDs and corresponding entity actors.
`protected std::map< `[`FEntityID`](#struct-fentityid)`, AActor * > RawDISActorMappings` | 
`protected bool AutoConnectReceiveAddresses` | 
`protected bool AutoConnectSendAddresses` | 
`protected virtual void BeginPlay()` | 
`protected virtual void Tick(float DeltaTime)` | 
`protected void HandleOnDISEntityDestroyed(AActor * DestroyedActor)` | 
`protected  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` | 
`protected  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` | 
`protected  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` | 
`protected  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,meta)` | 
`protected  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,meta)` | 

## Members

### `public  ADISGameManager()` 





### `public void HandleEntityStatePDU(`[`FEntityStatePDU`](#struct-fentitystatepdu)` entitystatepduin)` 

Delegates the given Entity State PDU to the appropriate DIS Entity actor.

#### Parameters
* `EntityStatePDUIn` - The Entity State PDU to pass to the appropriate entity.

### `public void HandleEntityStateUpdatePDU(`[`FEntityStateUpdatePDU`](#struct-fentitystateupdatepdu)` entitystateupdatepduin)` 

Delegates the given Entity State Update PDU to the appropriate DIS Entity actor.

#### Parameters
* `EntityStateUpdatePDUIn` - The Entity State Update PDU to pass to the appropriate entity.

### `public void HandleFirePDU(`[`FFirePDU`](#struct-ffirepdu)` firepduin)` 

Delegates the given Fire PDU to the appropriate DIS Entity actor.

#### Parameters
* `FirePDUIn` - The Fire PDU to pass to the appropriate entity.

### `public void HandleDetonationPDU(`[`FDetonationPDU`](#struct-fdetonationpdu)` detonationpduin)` 

Delegates the given Detonation PDU to the appropriate DIS Entity actor.

#### Parameters
* `DetonationPDUIn` - The Detonation PDU to pass to the appropriate entity.

### `public void HandleRemoveEntityPDU(`[`FRemoveEntityPDU`](#struct-fremoveentitypdu)` removeentitypduin)` 

Delegates the given Remove Entity PDU to the appropriate DIS Entity actor.

#### Parameters
* `RemoveEntityPDUIn` - The Remove Entity PDU to pass to the appropriate entity.

### `public void HandleStopFreezePDU(`[`FStopFreezePDU`](#struct-fstopfreezepdu)` stopfreezepduin)` 

Delegates the given Stop/Freeze PDU to the appropriate DIS Entity actor.

#### Parameters
* `StopFreezePDUIn` - The Stop/Freeze PDU to pass to the appropriate entity.

### `public void HandleStartResumePDU(`[`FStartResumePDU`](#struct-fstartresumepdu)` startresumepduin)` 

Delegates the given Start/Resume PDU to the appropriate DIS Entity actor.

#### Parameters
* `StartResumePDUIn` - The Start/Resume PDU to pass to the appropriate entity.

### `public void AddDISEntityToMap(`[`FEntityID`](#struct-fentityid)` entityidtoadd,aactor * entitytoadd)` 

Adds a new entry to the DIS Entity map.

#### Parameters
* `EntityIDToAdd` - The Entity ID to key the given entity under in the map. 


* `EntityToAdd` - The entity to add to the entity map.

### `public bool RemoveDISEntityFromMap(`[`FEntityID`](#struct-fentityid)` entityidtoremove)` 

Removes the entry correlating to the given Entity ID from the DIS Entity map.

Returns whether or not an entry was removed. 
#### Parameters
* `EntityIDToRemove` - The Entity ID of the DIS entity that needs removed from the entity map.

### `public  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` 





### `protected TMap< `[`FEntityType`](#struct-fentitytype)`, TSoftClassPtr< AActor > > DISClassMappings` 

The mapping between DIS Enumerations and corresponding entity classes.



### `protected std::map< `[`FEntityType`](#struct-fentitytype)`, TSoftClassPtr< AActor > > RawDISClassMappings` 





### `protected TMap< `[`FEntityID`](#struct-fentityid)`, AActor * > DISActorMappings` 

The mapping between DIS Entity IDs and corresponding entity actors.



### `protected std::map< `[`FEntityID`](#struct-fentityid)`, AActor * > RawDISActorMappings` 





### `protected bool AutoConnectReceiveAddresses` 





### `protected bool AutoConnectSendAddresses` 





### `protected virtual void BeginPlay()` 





### `protected virtual void Tick(float DeltaTime)` 





### `protected void HandleOnDISEntityDestroyed(AActor * DestroyedActor)` 





### `protected  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` 





### `protected  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` 





### `protected  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` 





### `protected  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,meta)` 





### `protected  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,meta)` 





# class `FDISEditorCommands` 

```
class FDISEditorCommands
  : public TCommands< FDISEditorCommands >
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public TSharedPtr< FUICommandInfo > DISProjectSettings` | 
`public inline  FDISEditorCommands()` | 
`public virtual void RegisterCommands()` | 

## Members

### `public TSharedPtr< FUICommandInfo > DISProjectSettings` 





### `public inline  FDISEditorCommands()` 





### `public virtual void RegisterCommands()` 





# class `FDISEditorModule` 

```
class FDISEditorModule
  : public IModuleInterface
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual void StartupModule()` | IModuleInterface implementation.
`public virtual void ShutdownModule()` | 

## Members

### `public virtual void StartupModule()` 

IModuleInterface implementation.



### `public virtual void ShutdownModule()` 





# class `FDISEditorStyle` 


A collection of named properties that guide the appearance of Slate.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `FDISRuntimeModule` 

```
class FDISRuntimeModule
  : public IModuleInterface
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual void StartupModule()` | IModuleInterface implementation.
`public virtual void ShutdownModule()` | 
`protected void * DLLHandle` | 

## Members

### `public virtual void StartupModule()` 

IModuleInterface implementation.



### `public virtual void ShutdownModule()` 





### `protected void * DLLHandle` 





# class `IDISInterface` 


Interface used to enforce implementation of DISActors to retreive their DISComponent.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`UDISComponent`](#class-udiscomponent)` * getactordiscomponent()` | 

## Members

### `public `[`UDISComponent`](#class-udiscomponent)` * getactordiscomponent()` 





# class `UDIS_BPFL` 

```
class UDIS_BPFL
  : public UBlueprintFunctionLibrary
```  

Library of various conversion functions.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `UDISClassEnumMappings` 

```
class UDISClassEnumMappings
  : public UObject
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public TArray< `[`FDISClassEnumStruct`](#struct-fdisclassenumstruct)` > DISClassEnumArray` | 

## Members

### `public TArray< `[`FDISClassEnumStruct`](#struct-fdisclassenumstruct)` > DISClassEnumArray` 





# class `UDISComponent` 

```
class UDISComponent
  : public UActorComponent
```  

The DISComponent handles basic DIS functionality.

It should be attached to actors where DIS interoperability is desired.

By default the DISComponent offers packet handling for the associated DIS entity, basic dead reckoning, basic ground clamping, and maintains a living list of appropriate DIS variables (such as Entity ID).

Currently should be used in conjunction with the DISEntity_Base actor to get full functionality.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public FDeadReckoningUpdate OnDeadReckoningUpdate` | Called after a dead reckoning update is performed by the component.
`public FReceivedEntityStatePDU OnReceivedEntityStatePDU` | Called after an Entity State PDU is received by the component.
`public FReceivedEntityStateUpdatePDU OnReceivedEntityStateUpdatePDU` | Called after an Entity State Update PDU is received by the component.
`public FReceivedDetonationPDU OnReceivedDetonationPDU` | Called after a Detonation PDU is received by the component.
`public FReceivedFirePDU OnReceivedFirePDU` | Called after a Fire PDU is received by the component.
`public FReceivedRemoveEntityPDU OnReceivedRemoveEntityPDU` | Called after a Remove Entity PDU is received by the component.
`public FReceivedStopFreezePDU OnReceivedStopFreezePDU` | Called after a Stop/Freeze PDU is received by the component.
`public FReceivedStartResumePDU OnReceivedStartResumePDU` | Called after a Start/Resume PDU is received by the component.
`public FGroundClampingUpdate OnGroundClampingUpdate` | Called after Ground Clamping is performed by the component.
`public `[`FEntityStatePDU`](#struct-fentitystatepdu)` MostRecentEntityStatePDU` | The most recent Entity State PDU that has been received.
`public `[`FEntityStatePDU`](#struct-fentitystatepdu)` MostRecentDeadReckonedEntityStatePDU` | The most recent Dead Reckoned Entity State PDU that has been calculated.
`public FDateTime LatestEntityStatePDUTimestamp` | The timestamp that the most recent Entity State PDU was received at by the DISComponent.
`public bool SpawnedFromNetwork` | Whether or not the associated entity was spawned by the network or not.
`public float DISTimeoutSeconds` | The time to live for the entity.
`public `[`FEntityType`](#struct-fentitytype)` EntityType` | The Entity Type of the associated entity.
`public `[`FEntityID`](#struct-fentityid)` EntityID` | The Entity ID of the associated entity.
`public EForceID EntityForceID` | The Force ID of the associated entity.
`public FString EntityMarking` | The Entity Marking of the associated entity.
`public EDISCullingMode DISCullingMode` | Determines what all DIS info should be culled.
`public float DISCullingDistance` | The distance in Unreal units from the camera that culling should begin happening.
`public bool PerformDeadReckoning` | Whether or not dead reckoning should be performed for this entity.
`public bool PerformDeadReckoningSmoothing` | Whether or not dead reckoning should be locally smoothed for this entity.
`public float DeadReckoningSmoothingPeriodSeconds` | Number of seconds to smooth between dead reckoned information and packet information if dead reckoning is enabled.
`public EGroundClampingMode PerformGroundClamping` | Determines how this entity should be ground clamped.
`public TEnumAsByte< ETraceTypeQuery > GoundClampingCollisionChannel` | The collision channel to use for ground clamping.
`public  UDISComponent()` | 
`public virtual void TickComponent(float DeltaTime,ELevelTick TickType,FActorComponentTickFunction * ThisTickFunction)` | 
`public void HandleEntityStatePDU(`[`FEntityStatePDU`](#struct-fentitystatepdu)` newentitystatepdu)` | 
`public void HandleEntityStateUpdatePDU(`[`FEntityStateUpdatePDU`](#struct-fentitystateupdatepdu)` newentitystateupdatepdu)` | 
`public void HandleFirePDU(`[`FFirePDU`](#struct-ffirepdu)` firepduin)` | 
`public void HandleDetonationPDU(`[`FDetonationPDU`](#struct-fdetonationpdu)` detonationpduin)` | 
`public void HandleRemoveEntityPDU(`[`FRemoveEntityPDU`](#struct-fremoveentitypdu)` removeentitypduin)` | 
`public void HandleStopFreezePDU(`[`FStopFreezePDU`](#struct-fstopfreezepdu)` stopfreezepduin)` | 
`public void HandleStartResumePDU(`[`FStartResumePDU`](#struct-fstartresumepdu)` startresumepduin)` | 
`public void DoDeadReckoning(float DeltaTime)` | 
`public void GroundClamping()` | Clamps an entity to the ground.
`protected virtual void BeginPlay()` | 

## Members

### `public FDeadReckoningUpdate OnDeadReckoningUpdate` 

Called after a dead reckoning update is performed by the component.

Passes out an Entity State PDU with updated dead reckoning variables as a parameter.

### `public FReceivedEntityStatePDU OnReceivedEntityStatePDU` 

Called after an Entity State PDU is received by the component.

The component updates associated variables prior to broadcasting this event. Passes the Entity State PDU that was received as a parameter.

### `public FReceivedEntityStateUpdatePDU OnReceivedEntityStateUpdatePDU` 

Called after an Entity State Update PDU is received by the component.

The component updates associated variables prior to broadcasting this event. Passes the Entity State Update PDU that was received as a parameter.

### `public FReceivedDetonationPDU OnReceivedDetonationPDU` 

Called after a Detonation PDU is received by the component.

Passes the Detonation PDU that was received as a parameter.

### `public FReceivedFirePDU OnReceivedFirePDU` 

Called after a Fire PDU is received by the component.

Passes the Fire PDU that was received as a parameter.

### `public FReceivedRemoveEntityPDU OnReceivedRemoveEntityPDU` 

Called after a Remove Entity PDU is received by the component.

Passes the Remove Entity PDU that was received as a parameter.

### `public FReceivedStopFreezePDU OnReceivedStopFreezePDU` 

Called after a Stop/Freeze PDU is received by the component.

Passes the Stop/Freeze PDU that was received as a parameter.

### `public FReceivedStartResumePDU OnReceivedStartResumePDU` 

Called after a Start/Resume PDU is received by the component.

Passes the Start/Resume PDU that was received as a parameter.

### `public FGroundClampingUpdate OnGroundClampingUpdate` 

Called after Ground Clamping is performed by the component.

Passes ground clamp transforms (if clamping multiple points) as a parameter.

NOTE: Gets called after receiving Entity State PDUs or finishing Dead Reckoning Updates if Ground Clamping is enabled on the DISComponent. Respective Entity State and Dead Reckoning events are called first. Implementing Ground Clamping location updates on top of these event may cause jitter in actor location.

### `public `[`FEntityStatePDU`](#struct-fentitystatepdu)` MostRecentEntityStatePDU` 

The most recent Entity State PDU that has been received.



### `public `[`FEntityStatePDU`](#struct-fentitystatepdu)` MostRecentDeadReckonedEntityStatePDU` 

The most recent Dead Reckoned Entity State PDU that has been calculated.



### `public FDateTime LatestEntityStatePDUTimestamp` 

The timestamp that the most recent Entity State PDU was received at by the DISComponent.



### `public bool SpawnedFromNetwork` 

Whether or not the associated entity was spawned by the network or not.



### `public float DISTimeoutSeconds` 

The time to live for the entity.

Gets reset every time a new Entity State PDU is received by the sim.

### `public `[`FEntityType`](#struct-fentitytype)` EntityType` 

The Entity Type of the associated entity.

Specifies the kind of entity, the country of design, the domain, the specific identification of the entity, and any extra information necessary for describing the entity.

### `public `[`FEntityID`](#struct-fentityid)` EntityID` 

The Entity ID of the associated entity.

Each Entity ID should be unique to an entity in the sim.

### `public EForceID EntityForceID` 

The Force ID of the associated entity.

Specifies the team or side the DIS entity is on.

### `public FString EntityMarking` 

The Entity Marking of the associated entity.

Designates a friendly name for the DIS entity. Max of 11 characters should be used. If more than 11 are used, it will be truncated.

### `public EDISCullingMode DISCullingMode` 

Determines what all DIS info should be culled.

Allows for updates to happen less frequently for entities that aren't currently important. The distance that culling should happen is handled by the DISCullingDistance variable.

### `public float DISCullingDistance` 

The distance in Unreal units from the camera that culling should begin happening.



### `public bool PerformDeadReckoning` 

Whether or not dead reckoning should be performed for this entity.



### `public bool PerformDeadReckoningSmoothing` 

Whether or not dead reckoning should be locally smoothed for this entity.



### `public float DeadReckoningSmoothingPeriodSeconds` 

Number of seconds to smooth between dead reckoned information and packet information if dead reckoning is enabled.



### `public EGroundClampingMode PerformGroundClamping` 

Determines how this entity should be ground clamped.



### `public TEnumAsByte< ETraceTypeQuery > GoundClampingCollisionChannel` 

The collision channel to use for ground clamping.



### `public  UDISComponent()` 





### `public virtual void TickComponent(float DeltaTime,ELevelTick TickType,FActorComponentTickFunction * ThisTickFunction)` 





### `public void HandleEntityStatePDU(`[`FEntityStatePDU`](#struct-fentitystatepdu)` newentitystatepdu)` 





### `public void HandleEntityStateUpdatePDU(`[`FEntityStateUpdatePDU`](#struct-fentitystateupdatepdu)` newentitystateupdatepdu)` 





### `public void HandleFirePDU(`[`FFirePDU`](#struct-ffirepdu)` firepduin)` 





### `public void HandleDetonationPDU(`[`FDetonationPDU`](#struct-fdetonationpdu)` detonationpduin)` 





### `public void HandleRemoveEntityPDU(`[`FRemoveEntityPDU`](#struct-fremoveentitypdu)` removeentitypduin)` 





### `public void HandleStopFreezePDU(`[`FStopFreezePDU`](#struct-fstopfreezepdu)` stopfreezepduin)` 





### `public void HandleStartResumePDU(`[`FStartResumePDU`](#struct-fstartresumepdu)` startresumepduin)` 





### `public void DoDeadReckoning(float DeltaTime)` 





### `public void GroundClamping()` 

Clamps an entity to the ground.

Should call OnGroundClampingUpdate event when finished. Returns whether or not ground clamping was successful.

### `protected virtual void BeginPlay()` 





# class `UDISEnumerationMappingsDatabase` 

```
class UDISEnumerationMappingsDatabase
  : public FAssetTypeActions_Base
```  

Used to add Actor->DIS enumeration mapping file creation to the context menu options.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline virtual FText GetName() const` | 
`public inline virtual uint32 GetCategories()` | 
`public inline virtual FColor GetTypeColor() const` | 
`public inline virtual FText GetAssetDescription(const FAssetData & AssetData) const` | 
`public inline virtual UClass * GetSupportedClass() const` | 

## Members

### `public inline virtual FText GetName() const` 





### `public inline virtual uint32 GetCategories()` 





### `public inline virtual FColor GetTypeColor() const` 





### `public inline virtual FText GetAssetDescription(const FAssetData & AssetData) const` 





### `public inline virtual UClass * GetSupportedClass() const` 





# class `UDISEnumerationMappingsFactory` 

```
class UDISEnumerationMappingsFactory
  : public UFactory
```  

Used to add Actor->DIS enumeration mapping file creation to the context menu options.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  UDISEnumerationMappingsFactory()` | 
`public virtual UObject * FactoryCreateNew(UClass * InClass,UObject * InParent,FName InName,EObjectFlags Flags,UObject * Context,FFeedbackContext * Warn)` | 

## Members

### `public  UDISEnumerationMappingsFactory()` 





### `public virtual UObject * FactoryCreateNew(UClass * InClass,UObject * InParent,FName InName,EObjectFlags Flags,UObject * Context,FFeedbackContext * Warn)` 





# class `UDISInterface` 

```
class UDISInterface
  : public UInterface
```  

Empty interface for Unreal Engine editor visibility.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `UPDUConversions_BPFL` 

```
class UPDUConversions_BPFL
  : public UBlueprintFunctionLibrary
```  

Library of usefule functions to convert various PDU formats.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `UPDUMasterInclude` 

```
class UPDUMasterInclude
  : public UObject
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `UPDUProcessor` 

```
class UPDUProcessor
  : public UGameInstanceSubsystem
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public FEntityStatePDUProcessed OnEntityStatePDUProcessed` | Called after an Entity State PDU is processed.
`public FEntityStateUpdatePDUProcessed OnEntityStateUpdatePDUProcessed` | Called after an Entity State Update PDU is processed.
`public FDetonationPDUProcessed OnDetonationPDUProcessed` | Called after a Detonation PDU is processed.
`public FFirePDUProcessed OnFirePDUProcessed` | Called after a Fire PDU is processed.
`public FRemoveEntityPDUProcessed OnRemoveEntityPDUProcessed` | Called after a Remove Entity PDU is processed.
`public FStartResumePDUProcessed OnStartResumePDUProcessed` | Called after a Start/Resume PDU is processed.
`public FStopFreezePDUProcessed OnStopFreezePDUProcessed` | Called after a Stop/Freeze PDU is processed.
`public virtual void Initialize(FSubsystemCollectionBase & Collection)` | 
`public virtual void Deinitialize()` | 
`public void ProcessDISPacket(TArray< uint8 > InData)` | Processes a given DIS packet to determine the type of packet.
`protected void HandleOnReceivedUDPBytes(const TArray< uint8 > & Bytes,const FString & IPAddress)` | 

## Members

### `public FEntityStatePDUProcessed OnEntityStatePDUProcessed` 

Called after an Entity State PDU is processed.

Passes the Entity State PDU as a parameter.

### `public FEntityStateUpdatePDUProcessed OnEntityStateUpdatePDUProcessed` 

Called after an Entity State Update PDU is processed.

Passes the Entity State Update PDU as a parameter.

### `public FDetonationPDUProcessed OnDetonationPDUProcessed` 

Called after a Detonation PDU is processed.

Passes the Detonation PDU as a parameter.

### `public FFirePDUProcessed OnFirePDUProcessed` 

Called after a Fire PDU is processed.

Passes the Fire PDU as a parameter.

### `public FRemoveEntityPDUProcessed OnRemoveEntityPDUProcessed` 

Called after a Remove Entity PDU is processed.

Passes the Remove Entity PDU as a parameter.

### `public FStartResumePDUProcessed OnStartResumePDUProcessed` 

Called after a Start/Resume PDU is processed.

Passes the Start Resume PDU as a parameter.

### `public FStopFreezePDUProcessed OnStopFreezePDUProcessed` 

Called after a Stop/Freeze PDU is processed.

Passes the Stop Freeze PDU as a parameter.

### `public virtual void Initialize(FSubsystemCollectionBase & Collection)` 





### `public virtual void Deinitialize()` 





### `public void ProcessDISPacket(TArray< uint8 > InData)` 

Processes a given DIS packet to determine the type of packet.

Delegates handling of the packet to whatever is bound to the associated PDU type's OnPDUProcessed event. 
#### Parameters
* `InData` - The DIS packet in bytes to process.

### `protected void HandleOnReceivedUDPBytes(const TArray< uint8 > & Bytes,const FString & IPAddress)` 





# class `UUDPSubsystem` 

```
class UUDPSubsystem
  : public UGameInstanceSubsystem
```  

Handles UDP network communications.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public FUDPMessageSignature OnReceivedBytes` | Called after bytes are received by a bound UDP socket.
`public FUDPReceiveSocketStateSignature OnReceiveSocketOpened` | Called after a new receive UDP socket is opened.
`public FUDPReceiveSocketStateSignature OnReceiveSocketClosed` | Called after a receive UDP socket has been closed.
`public FUDPSendSocketStateSignature OnSendSocketOpened` | Called after a sned UDP socket has been opened.
`public FUDPSendSocketStateSignature OnSendSocketClosed` | Called after a send UDP socket has been closed.
`public virtual void Initialize(FSubsystemCollectionBase & Collection)` | 
`public virtual void Deinitialize()` | 
`public bool OpenReceiveSocket(`[`FReceiveSocketSettings`](#struct-freceivesocketsettings)` socketsettings,int32 & receivesocketid,const fstring & iptolistenon,const int32 porttolistenon)` | Opens a new UDP receive socket at the given IP address and port.
`public bool CloseReceiveSocket(int32 ReceiveSocketIdToClose)` | Closes the opened receive socket.
`public bool OpenSendSocket(`[`FSendSocketSettings`](#struct-fsendsocketsettings)` socketsettings,int32 & sendsocketid,const fstring & iptosendon,const int32 porttosendon)` | Opens a new UDP send socket at the given IP address and port.
`public bool CloseSendSocket(int32 SendSocketIdToClose)` | Closes the opened send socket.
`public bool EmitBytes(const TArray< uint8 > & Bytes)` | Sends bytes over the opened send socket.
`public bool CloseAllReceiveSockets()` | Closes all opened receive sockets.
`public bool CloseAllSendSockets()` | Closes all opened send sockets.
`public TArray< int32 > GetConnectedReceiveSocketIDs()` | Gets the IDs of the connected receive sockets, if any.
`public TArray< int32 > GetConnectedSendSocketIDs()` | Gets the IDs of the connected send sockets, if any.
`public bool AnyConnectedSockets()` | Checks whether there are any connected receive or send sockets.
`protected ISocketSubsystem * SocketSubsystem` | 
`protected TMap< int32, FSocket * > AllSendSockets` | 
`protected TMap< int32, `[`FReceiveSocketMapValue`](#struct-freceivesocketmapvalue)` > AllReceiveSockets` | 

## Members

### `public FUDPMessageSignature OnReceivedBytes` 

Called after bytes are received by a bound UDP socket.

Passes the received message in bytes and the IP address that received the message as parameters.

### `public FUDPReceiveSocketStateSignature OnReceiveSocketOpened` 

Called after a new receive UDP socket is opened.

Passes the bound IP and port as a parameter.

### `public FUDPReceiveSocketStateSignature OnReceiveSocketClosed` 

Called after a receive UDP socket has been closed.

Passes the bound IP and port as a parameter.

### `public FUDPSendSocketStateSignature OnSendSocketOpened` 

Called after a sned UDP socket has been opened.

Passes the bound IP and port as a parameter.

### `public FUDPSendSocketStateSignature OnSendSocketClosed` 

Called after a send UDP socket has been closed.

Passes the bound IP and port as a parameter.

### `public virtual void Initialize(FSubsystemCollectionBase & Collection)` 





### `public virtual void Deinitialize()` 





### `public bool OpenReceiveSocket(`[`FReceiveSocketSettings`](#struct-freceivesocketsettings)` socketsettings,int32 & receivesocketid,const fstring & iptolistenon,const int32 porttolistenon)` 

Opens a new UDP receive socket at the given IP address and port.

Closes an opened connection if there was one prior to creating a new one. Returns whether or not the opening of the socket was successful and the ID of the receive socket. 
#### Parameters
* `SocketSettings` - The settings this seocket should utilize. 


* `ReceiveSocketID` - The ID of the opened receive socket. 


* `IpToListenOn` - The IP address to receive UDP packets from. Pass in '0.0.0.0' if all connections desired. 


* `PortToListenOn` - The port to receive UDP packets on.

### `public bool CloseReceiveSocket(int32 ReceiveSocketIdToClose)` 

Closes the opened receive socket.

Returns whether or not the receive socket was closed successfully. If none are opened, returns true. 
#### Parameters
* `ReceiveSocketIdToClose` - The ID of the receive socket to close.

### `public bool OpenSendSocket(`[`FSendSocketSettings`](#struct-fsendsocketsettings)` socketsettings,int32 & sendsocketid,const fstring & iptosendon,const int32 porttosendon)` 

Opens a new UDP send socket at the given IP address and port.

Closes an opened connection if there was one prior to creating a new one. Returns whether or not the opening of the socket was successful and the ID of the send socket. 
#### Parameters
* `SocketSettings` - The settings this seocket should utilize. 


* `SendSocketID` - The ID of the opened send socket. 


* `IpToSendOn` - The IP address to send UDP packets to. 


* `PortToSendOn` - The port to send UDP packets on.

### `public bool CloseSendSocket(int32 SendSocketIdToClose)` 

Closes the opened send socket.

Returns whether or not the send socket was closed successfully. If none are opened, returns true. 
#### Parameters
* `SendSocketIdToClose` - The ID of the send socket to close.

### `public bool EmitBytes(const TArray< uint8 > & Bytes)` 

Sends bytes over the opened send socket.

Returns whether or not the sending was successful for every opened socket. 
#### Parameters
* `Bytes` - The bytes to send over UDP.

### `public bool CloseAllReceiveSockets()` 

Closes all opened receive sockets.

Returns whether or not all of the receive sockets were closed successfully. If none are opened, returns true.

### `public bool CloseAllSendSockets()` 

Closes all opened send sockets.

Returns whether or not all of the send sockets were closed successfully. If none are opened, returns true.

### `public TArray< int32 > GetConnectedReceiveSocketIDs()` 

Gets the IDs of the connected receive sockets, if any.

Returns an array containing all of the connected receive socket IDs.

### `public TArray< int32 > GetConnectedSendSocketIDs()` 

Gets the IDs of the connected send sockets, if any.

Returns an array containing all of the connected send socket IDs.

### `public bool AnyConnectedSockets()` 

Checks whether there are any connected receive or send sockets.

Returns a boolean containing whether or not any sockets are connected.

### `protected ISocketSubsystem * SocketSubsystem` 





### `protected TMap< int32, FSocket * > AllSendSockets` 





### `protected TMap< int32, `[`FReceiveSocketMapValue`](#struct-freceivesocketmapvalue)` > AllReceiveSockets` 





# struct `FArticulationParameters` 


Collection of information regarding parts attached to an entity.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int32 ParameterTypeDesignator` | Identification of whether the Parameter Type Record is for an articulated (0) or attached part (1) shall be designated by this field.
`public int32 ChangeIndicator` | Indicates the change of any paramater for any articulated part.
`public int32 PartAttachedTo` | The ID of the part to which this part is attached.
`public int32 ParameterType` | The type class (multiples of 32 in the range 1,024-4,294,967,264) and type metric (0-31) of the articulated part.
`public float ParameterValue` | The parameter value as defined by the ParameterType variable.
`public inline  FArticulationParameters()` | 
`public inline DIS::ArticulationParameter ToOpenDIS() const` | 

## Members

### `public int32 ParameterTypeDesignator` 

Identification of whether the Parameter Type Record is for an articulated (0) or attached part (1) shall be designated by this field.



### `public int32 ChangeIndicator` 

Indicates the change of any paramater for any articulated part.

Increments by 1 for each change.

### `public int32 PartAttachedTo` 

The ID of the part to which this part is attached.



### `public int32 ParameterType` 

The type class (multiples of 32 in the range 1,024-4,294,967,264) and type metric (0-31) of the articulated part.



### `public float ParameterValue` 

The parameter value as defined by the ParameterType variable.



### `public inline  FArticulationParameters()` 





### `public inline DIS::ArticulationParameter ToOpenDIS() const` 





# struct `FBurstDescriptor` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`FEntityType`](#struct-fentitytype)` EntityType` | The type of the entity.
`public int32 Warhead` | The type of warhead (0-65,535)
`public int32 Fuse` | The type of fuse (0-65,535)
`public int32 Quantity` | The number of bursts represented (0-65,535)
`public int32 Rate` | The number of rounds per minute for the munition (0-65,535)
`public inline  FBurstDescriptor()` | 
`public inline DIS::BurstDescriptor ToOpenDIS() const` | 

## Members

### `public `[`FEntityType`](#struct-fentitytype)` EntityType` 

The type of the entity.



### `public int32 Warhead` 

The type of warhead (0-65,535)



### `public int32 Fuse` 

The type of fuse (0-65,535)



### `public int32 Quantity` 

The number of bursts represented (0-65,535)



### `public int32 Rate` 

The number of rounds per minute for the munition (0-65,535)



### `public inline  FBurstDescriptor()` 





### `public inline DIS::BurstDescriptor ToOpenDIS() const` 





# struct `FClockTime` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int32 Hour` | 
`public int64 TimePastHour` | 
`public inline  FClockTime()` | 
`public inline DIS::ClockTime ToOpenDIS() const` | 

## Members

### `public int32 Hour` 





### `public int64 TimePastHour` 





### `public inline  FClockTime()` 





### `public inline DIS::ClockTime ToOpenDIS() const` 





# struct `FDeadReckoningParameters` 


Information used by dead reckoning for an entity.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uint8 DeadReckoningAlgorithm` | The type of dead reackoning algorithm used by the entity (0-9)
`public TArray< uint8 > OtherParameters` | Field used to specify other dead reckoning parameters which are currently undefined.
`public FVector EntityLinearAcceleration` | The entity's linear acceleration in m/s^2 in either the World Coordinate System or the Entity's Coordinate System depending on the `DeadReckoningAlgorithm` field.
`public FVector EntityAngularVelocity` | The entity's angular acceleration in radians per second about each of the entity's own coordinate axes.
`public inline  FDeadReckoningParameters()` | 
`public inline DIS::DeadReckoningParameter ToOpenDIS() const` | 

## Members

### `public uint8 DeadReckoningAlgorithm` 

The type of dead reackoning algorithm used by the entity (0-9)



### `public TArray< uint8 > OtherParameters` 

Field used to specify other dead reckoning parameters which are currently undefined.



### `public FVector EntityLinearAcceleration` 

The entity's linear acceleration in m/s^2 in either the World Coordinate System or the Entity's Coordinate System depending on the `DeadReckoningAlgorithm` field.



### `public FVector EntityAngularVelocity` 

The entity's angular acceleration in radians per second about each of the entity's own coordinate axes.

Positive acceleration is defined by the right hand rule.

### `public inline  FDeadReckoningParameters()` 





### `public inline DIS::DeadReckoningParameter ToOpenDIS() const` 





# struct `FDetonationPDU` 

```
struct FDetonationPDU
  : public FWarfareFamilyPDU
```  





## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`FEntityID`](#struct-fentityid)` MunitionEntityID` | The ID of the munition or expendable entity.
`public `[`FEventID`](#struct-feventid)` EventID` | The event ID from the originating Fire PDU if one exist, otherwise the event number shall be 0.
`public FVector Velocity` | The velocity of the munition immediately before detonation/impact, the velocity of a non-munition entity immediately before exploding, or the velocity of an expendable immediately before a chaff burst or ignition of a flare.
`public TArray< double > LocationDouble` | The location of the detonation in world coordinates.
`public FVector Location` | The location of the detonation in world coordinates.
`public `[`FBurstDescriptor`](#struct-fburstdescriptor)` BurstDescriptor` | Description of the detonation in the form of a munition descriptor, an explosion descriptor, or an expendable descriptor.
`public FVector LocationInEntityCoords` | The location of the munition detonation, the expendaable detonation, or the non-munition explosion in the entity coordinate system (right-hand system)
`public EDetonationResult DetonationResult` | The result of the detonation as denoted in SISO-REF-010-2015 UID 62.
`public int32 Pad` | Unused padding.
`public TArray< `[`FArticulationParameters`](#struct-farticulationparameters)` > ArticulationParameters` | A set of parameter values for each variable parameter record that is included.
`public inline  FDetonationPDU()` | 
`public inline virtual  ~FDetonationPDU()` | 
`public inline void SetupFromOpenDIS(DIS::DetonationPdu * DetonationPDUIn)` | 
`public inline void ToOpenDIS(DIS::DetonationPdu & DetonationPDUOut)` | 
`public inline virtual TArray< uint8 > ToBytes()` | 

## Members

### `public `[`FEntityID`](#struct-fentityid)` MunitionEntityID` 

The ID of the munition or expendable entity.



### `public `[`FEventID`](#struct-feventid)` EventID` 

The event ID from the originating Fire PDU if one exist, otherwise the event number shall be 0.



### `public FVector Velocity` 

The velocity of the munition immediately before detonation/impact, the velocity of a non-munition entity immediately before exploding, or the velocity of an expendable immediately before a chaff burst or ignition of a flare.

Velocity is represented in world coordinates in meters per second.

### `public TArray< double > LocationDouble` 

The location of the detonation in world coordinates.



### `public FVector Location` 

The location of the detonation in world coordinates.



### `public `[`FBurstDescriptor`](#struct-fburstdescriptor)` BurstDescriptor` 

Description of the detonation in the form of a munition descriptor, an explosion descriptor, or an expendable descriptor.



### `public FVector LocationInEntityCoords` 

The location of the munition detonation, the expendaable detonation, or the non-munition explosion in the entity coordinate system (right-hand system)



### `public EDetonationResult DetonationResult` 

The result of the detonation as denoted in SISO-REF-010-2015 UID 62.



### `public int32 Pad` 

Unused padding.



### `public TArray< `[`FArticulationParameters`](#struct-farticulationparameters)` > ArticulationParameters` 

A set of parameter values for each variable parameter record that is included.



### `public inline  FDetonationPDU()` 





### `public inline virtual  ~FDetonationPDU()` 





### `public inline void SetupFromOpenDIS(DIS::DetonationPdu * DetonationPDUIn)` 





### `public inline void ToOpenDIS(DIS::DetonationPdu & DetonationPDUOut)` 





### `public inline virtual TArray< uint8 > ToBytes()` 





# struct `FDISClassEnumStruct` 


Struct used to map an Unreal actor to one or more DIS enumerations.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public FString FriendlyName` | 
`public TSoftClassPtr< AActor > DISEntity` | 
`public TArray< `[`FEntityType`](#struct-fentitytype)` > AssociatedDISEnumerations` | 

## Members

### `public FString FriendlyName` 





### `public TSoftClassPtr< AActor > DISEntity` 





### `public TArray< `[`FEntityType`](#struct-fentitytype)` > AssociatedDISEnumerations` 





# struct `FEarthCenteredEarthFixedDouble` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public double X` | 
`public double Y` | 
`public double Z` | 
`public inline  FEarthCenteredEarthFixedDouble()` | 
`public inline  FEarthCenteredEarthFixedDouble(const double X,const double Y,const double Z)` | 

## Members

### `public double X` 





### `public double Y` 





### `public double Z` 





### `public inline  FEarthCenteredEarthFixedDouble()` 





### `public inline  FEarthCenteredEarthFixedDouble(const double X,const double Y,const double Z)` 





# struct `FEarthCenteredEarthFixedFloat` 


The X, Y, and Z coordinates of an entity in the Earth-Centered Earth-Fixed frame represented with 32 bit precision.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float X` | 
`public float Y` | 
`public float Z` | 
`public inline  FEarthCenteredEarthFixedFloat()` | 
`public inline  FEarthCenteredEarthFixedFloat(const float X,const float Y,const float Z)` | 

## Members

### `public float X` 





### `public float Y` 





### `public float Z` 





### `public inline  FEarthCenteredEarthFixedFloat()` 





### `public inline  FEarthCenteredEarthFixedFloat(const float X,const float Y,const float Z)` 





# struct `FEastNorthUp` 


Stores the vectors pointing to the East, North, and Up directions respectively.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public FVector EastVector` | 
`public FVector NorthVector` | 
`public FVector UpVector` | 
`public inline  FEastNorthUp()` | 
`public inline  FEastNorthUp(FVector EastVector,FVector NorthVector,FVector UpVector)` | 

## Members

### `public FVector EastVector` 





### `public FVector NorthVector` 





### `public FVector UpVector` 





### `public inline  FEastNorthUp()` 





### `public inline  FEastNorthUp(FVector EastVector,FVector NorthVector,FVector UpVector)` 





# struct `FEntityID` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int32 Site` | 
`public int32 Application` | 
`public int32 Entity` | 
`public inline  FEntityID()` | 
`public inline  FEntityID(DIS::EntityID EntityID)` | 
`public inline bool operator==(const `[`FEntityID`](#struct-fentityid)` other) const` | 
`public inline bool operator!=(const `[`FEntityID`](#struct-fentityid)` other) const` | 
`public inline bool operator<(const `[`FEntityID`](#struct-fentityid)` other) const` | 
`public inline bool operator>(const `[`FEntityID`](#struct-fentityid)` other) const` | 
`public inline bool operator<=(const `[`FEntityID`](#struct-fentityid)` other) const` | 
`public inline bool operator>=(const `[`FEntityID`](#struct-fentityid)` other) const` | 
`public inline FString ToString()` | 
`public inline DIS::EntityID ToOpenDIS() const` | 
`public inline uint64 ToUInt64() const` | 

## Members

### `public int32 Site` 





### `public int32 Application` 





### `public int32 Entity` 





### `public inline  FEntityID()` 





### `public inline  FEntityID(DIS::EntityID EntityID)` 





### `public inline bool operator==(const `[`FEntityID`](#struct-fentityid)` other) const` 





### `public inline bool operator!=(const `[`FEntityID`](#struct-fentityid)` other) const` 





### `public inline bool operator<(const `[`FEntityID`](#struct-fentityid)` other) const` 





### `public inline bool operator>(const `[`FEntityID`](#struct-fentityid)` other) const` 





### `public inline bool operator<=(const `[`FEntityID`](#struct-fentityid)` other) const` 





### `public inline bool operator>=(const `[`FEntityID`](#struct-fentityid)` other) const` 





### `public inline FString ToString()` 





### `public inline DIS::EntityID ToOpenDIS() const` 





### `public inline uint64 ToUInt64() const` 





# struct `FEntityInformationFamilyPDU` 

```
struct FEntityInformationFamilyPDU
  : public FPDU
```  

Common struct for EntityState, Collision, CollisionElastic, and EntityStateUpdate PDUs.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  FEntityInformationFamilyPDU()` | Constructor.
`public inline virtual  ~FEntityInformationFamilyPDU()` | Destructor.
`public inline void SetupFromOpenDIS(DIS::EntityInformationFamilyPdu * EntityInfoFamilyPDUIn)` | Creates an instance of this struct using an OpenDIS EntityInformationFamilyPdu class.
`public inline void ToOpenDIS(DIS::EntityInformationFamilyPdu & EntityInfoFamilyPDUOut)` | Creates an instance of an OpenDIS EntityInformationFamilyPdu class from this struct.
`public inline virtual TArray< uint8 > ToBytes()` | Converts the data in this struct to bytes digestible by OpenDIS.

## Members

### `public inline  FEntityInformationFamilyPDU()` 

Constructor.



### `public inline virtual  ~FEntityInformationFamilyPDU()` 

Destructor.



### `public inline void SetupFromOpenDIS(DIS::EntityInformationFamilyPdu * EntityInfoFamilyPDUIn)` 

Creates an instance of this struct using an OpenDIS EntityInformationFamilyPdu class.

#### Parameters
* `EntityInfoFamilyPDUIn` The OpenDIS EntityInformationFamilyPdu class to convert

### `public inline void ToOpenDIS(DIS::EntityInformationFamilyPdu & EntityInfoFamilyPDUOut)` 

Creates an instance of an OpenDIS EntityInformationFamilyPdu class from this struct.

#### Parameters
* `EntityInfoFamilyPDUOut` The OpenDIS EntityInformationFamilyPdu class representing this struct

### `public inline virtual TArray< uint8 > ToBytes()` 

Converts the data in this struct to bytes digestible by OpenDIS.



# struct `FEntityStatePDU` 

```
struct FEntityStatePDU
  : public FEntityInformationFamilyPDU
```  

Represents the position and state of one entity in the world.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`FEntityID`](#struct-fentityid)` EntityID` | The site, application, and unique identifier for this entity.
`public EForceID ForceID` | Enumeration to distinguish different teams or sides in a scenario.
`public TArray< double > EntityLocationDouble` | The location of the entity in ECEF - double (64-bit) precision.
`public FVector EntityLocation` | The location of the entity in ECEF - floating point (32-bit) precision.
`public FRotator EntityOrientation` | The orientation of the entity in Psi (Yaw), Theta (Pitch), Phi (Roll) - in radians.
`public FString Marking` | String representing the name of the entity (Maximum 11 characters).
`public FVector EntityLinearVelocity` | The entity's linear velocity in meters per second.
`public `[`FDeadReckoningParameters`](#struct-fdeadreckoningparameters)` DeadReckoningParameters` | The dead reckoning algorithm to use for the entity accompanied by the required additional parameters.
`public `[`FEntityType`](#struct-fentitytype)` EntityType` | The type of the entity.
`public int32 EntityAppearance` | A series of enumerations used to describe the appearance of the entity according to SISO-REF-010-2015 UIDs 31-43.
`public int32 Capabilities` | A series of enumerations used to describe the capabilities of the entity according to SISO-REF-010-2015 UID 55.
`public `[`FEntityType`](#struct-fentitytype)` AlternativeEntityType` | The type of the entity as it should appear to entities of other forces.
`public TArray< `[`FArticulationParameters`](#struct-farticulationparameters)` > ArticulationParameters` | A set of parameter values for each variable parameter record that is included.
`public inline  FEntityStatePDU()` | Constructor.
`public inline virtual  ~FEntityStatePDU()` | Destructor.
`public inline void SetupFromOpenDIS(DIS::EntityStatePdu * EntityStatePDUIn)` | Creates an instance of this struct using an OpenDIS EntityStatePdu class.
`public inline void ToOpenDIS(DIS::EntityStatePdu & EntityStatePDUOut)` | Creates an instance of an OpenDIS EntityStatePdu class from this struct.
`public inline virtual TArray< uint8 > ToBytes()` | Converts the data in this struct to bytes digestible by OpenDIS.
`public inline `[`FEntityStatePDU`](#struct-fentitystatepdu)` & operator=(`[`fentitystateupdatepdu`](#structfentitystateupdatepdu)` entitystateupdatepduin)` | compares two [fentitystatepdu](#structfentitystatepdu) objects.

## Members

### `public `[`FEntityID`](#struct-fentityid)` EntityID` 

The site, application, and unique identifier for this entity.



### `public EForceID ForceID` 

Enumeration to distinguish different teams or sides in a scenario.



### `public TArray< double > EntityLocationDouble` 

The location of the entity in ECEF - double (64-bit) precision.



### `public FVector EntityLocation` 

The location of the entity in ECEF - floating point (32-bit) precision.



### `public FRotator EntityOrientation` 

The orientation of the entity in Psi (Yaw), Theta (Pitch), Phi (Roll) - in radians.



### `public FString Marking` 

String representing the name of the entity (Maximum 11 characters).



### `public FVector EntityLinearVelocity` 

The entity's linear velocity in meters per second.



### `public `[`FDeadReckoningParameters`](#struct-fdeadreckoningparameters)` DeadReckoningParameters` 

The dead reckoning algorithm to use for the entity accompanied by the required additional parameters.



### `public `[`FEntityType`](#struct-fentitytype)` EntityType` 

The type of the entity.



### `public int32 EntityAppearance` 

A series of enumerations used to describe the appearance of the entity according to SISO-REF-010-2015 UIDs 31-43.



### `public int32 Capabilities` 

A series of enumerations used to describe the capabilities of the entity according to SISO-REF-010-2015 UID 55.



### `public `[`FEntityType`](#struct-fentitytype)` AlternativeEntityType` 

The type of the entity as it should appear to entities of other forces.



### `public TArray< `[`FArticulationParameters`](#struct-farticulationparameters)` > ArticulationParameters` 

A set of parameter values for each variable parameter record that is included.



### `public inline  FEntityStatePDU()` 

Constructor.



### `public inline virtual  ~FEntityStatePDU()` 

Destructor.



### `public inline void SetupFromOpenDIS(DIS::EntityStatePdu * EntityStatePDUIn)` 

Creates an instance of this struct using an OpenDIS EntityStatePdu class.

#### Parameters
* `EntityStatePDUIn` The OpenDIS EntityStatePdu class to convert

### `public inline void ToOpenDIS(DIS::EntityStatePdu & EntityStatePDUOut)` 

Creates an instance of an OpenDIS EntityStatePdu class from this struct.

#### Parameters
* `EntityStatePDUOut` The OpenDIS EntityStatePdu class representing this struct

### `public inline virtual TArray< uint8 > ToBytes()` 

Converts the data in this struct to bytes digestible by OpenDIS.



### `public inline `[`FEntityStatePDU`](#struct-fentitystatepdu)` & operator=(`[`fentitystateupdatepdu`](#structfentitystateupdatepdu)` entitystateupdatepduin)` 

Compares two [FEntityStatePDU](#struct-fentitystatepdu) objects.

#### Parameters
* `EntityStateUpdatePDUIn` Other [FEntityStatePDU](#struct-fentitystatepdu) object that is being compared to

# struct `FEntityStateUpdatePDU` 

```
struct FEntityStateUpdatePDU
  : public FEntityInformationFamilyPDU
```  

A minimal set of nonstatic information about one entity in the world.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`FEntityID`](#struct-fentityid)` EntityID` | The site, application, and unique identifier for this entity.
`public TArray< double > EntityLocationDouble` | The location of the entity in ECEF - double (64-bit) precision.
`public FVector EntityLocation` | The location of the entity in ECEF - floating point (32-bit) precision.
`public FRotator EntityOrientation` | The orientation of the entity in Psi (Yaw), Theta (Pitch), Phi (Roll) - in radians.
`public FVector EntityLinearVelocity` | The entity's linear velocity in meters per second.
`public int32 EntityAppearance` | A series of enumerations used to describe the appearance of the entity according to SISO-REF-010-2015 UIDs 31-43.
`public int32 Padding1` | An 8 bit field of unused padding.
`public TArray< `[`FArticulationParameters`](#struct-farticulationparameters)` > ArticulationParameters` | A set of parameter values for each variable parameter record that is included.
`public inline  FEntityStateUpdatePDU()` | Constructor.
`public inline virtual  ~FEntityStateUpdatePDU()` | Destructor.
`public inline void SetupFromOpenDIS(DIS::EntityStateUpdatePdu * EntityStateUpdatePDUIn)` | Creates an instance of this struct using an OpenDIS EntityStateUpdatePdu class.
`public inline void ToOpenDIS(DIS::EntityStateUpdatePdu & EntityStateUpdatePDUOut)` | Creates an instance of an OpenDIS EntityStateUpdatePdu class from this struct.
`public inline virtual TArray< uint8 > ToBytes()` | Converts the data in this struct to bytes digestible by OpenDIS.

## Members

### `public `[`FEntityID`](#struct-fentityid)` EntityID` 

The site, application, and unique identifier for this entity.



### `public TArray< double > EntityLocationDouble` 

The location of the entity in ECEF - double (64-bit) precision.



### `public FVector EntityLocation` 

The location of the entity in ECEF - floating point (32-bit) precision.



### `public FRotator EntityOrientation` 

The orientation of the entity in Psi (Yaw), Theta (Pitch), Phi (Roll) - in radians.



### `public FVector EntityLinearVelocity` 

The entity's linear velocity in meters per second.



### `public int32 EntityAppearance` 

A series of enumerations used to describe the appearance of the entity according to SISO-REF-010-2015 UIDs 31-43.



### `public int32 Padding1` 

An 8 bit field of unused padding.



### `public TArray< `[`FArticulationParameters`](#struct-farticulationparameters)` > ArticulationParameters` 

A set of parameter values for each variable parameter record that is included.



### `public inline  FEntityStateUpdatePDU()` 

Constructor.



### `public inline virtual  ~FEntityStateUpdatePDU()` 

Destructor.



### `public inline void SetupFromOpenDIS(DIS::EntityStateUpdatePdu * EntityStateUpdatePDUIn)` 

Creates an instance of this struct using an OpenDIS EntityStateUpdatePdu class.

#### Parameters
* `EntityStateUpdatePDUIn` The OpenDIS EntityStateUpdatePdu class to convert

### `public inline void ToOpenDIS(DIS::EntityStateUpdatePdu & EntityStateUpdatePDUOut)` 

Creates an instance of an OpenDIS EntityStateUpdatePdu class from this struct.

#### Parameters
* `EntityStateUpdatePDUOut` The OpenDIS EntityStateUpdatePdu class representing this struct

### `public inline virtual TArray< uint8 > ToBytes()` 

Converts the data in this struct to bytes digestible by OpenDIS.



# struct `FEntityType` 


Description of a specific DIS entity.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int32 EntityKind` | Kind of entity.
`public int32 Domain` | Domain of entity (air, surface, subsurface, space, etc)
`public int32 Country` | Country to which the design of the entity is attributed.
`public int32 Category` | The main category that describes the entity.
`public int32 Subcategory` | The particular subcategory to which the entity belongs based on the `Category` field.
`public int32 Specific` | Specific information about the entity based on `Subcategory` field.
`public int32 Extra` | Extra information required to describe a particular entity.
`public inline  FEntityType()` | 
`public inline  FEntityType(DIS::EntityType EntityType)` | 
`public inline `[`FEntityType`](#struct-fentitytype)` fillwildcards(const `[`fentitytype`](#structfentitytype)` other)` | 
`public inline bool operator==(const `[`FEntityType`](#struct-fentitytype)` & other) const` | 
`public inline bool operator!=(const `[`FEntityType`](#struct-fentitytype)` & other) const` | 
`public inline bool operator<(const `[`FEntityType`](#struct-fentitytype)` & other) const` | 
`public inline bool operator>(const `[`FEntityType`](#struct-fentitytype)` & other) const` | 
`public inline bool operator<=(const `[`FEntityType`](#struct-fentitytype)` & other) const` | 
`public inline bool operator>=(const `[`FEntityType`](#struct-fentitytype)` & other) const` | 
`public inline FString ToString() const` | 
`public inline uint64 ToUInt64() const` | 
`public inline FString ToBitString() const` | 
`public inline DIS::EntityType ToOpenDIS() const` | 

## Members

### `public int32 EntityKind` 

Kind of entity.



### `public int32 Domain` 

Domain of entity (air, surface, subsurface, space, etc)



### `public int32 Country` 

Country to which the design of the entity is attributed.



### `public int32 Category` 

The main category that describes the entity.



### `public int32 Subcategory` 

The particular subcategory to which the entity belongs based on the `Category` field.



### `public int32 Specific` 

Specific information about the entity based on `Subcategory` field.



### `public int32 Extra` 

Extra information required to describe a particular entity.



### `public inline  FEntityType()` 





### `public inline  FEntityType(DIS::EntityType EntityType)` 





### `public inline `[`FEntityType`](#struct-fentitytype)` fillwildcards(const `[`fentitytype`](#structfentitytype)` other)` 





### `public inline bool operator==(const `[`FEntityType`](#struct-fentitytype)` & other) const` 





### `public inline bool operator!=(const `[`FEntityType`](#struct-fentitytype)` & other) const` 





### `public inline bool operator<(const `[`FEntityType`](#struct-fentitytype)` & other) const` 





### `public inline bool operator>(const `[`FEntityType`](#struct-fentitytype)` & other) const` 





### `public inline bool operator<=(const `[`FEntityType`](#struct-fentitytype)` & other) const` 





### `public inline bool operator>=(const `[`FEntityType`](#struct-fentitytype)` & other) const` 





### `public inline FString ToString() const` 





### `public inline uint64 ToUInt64() const` 





### `public inline FString ToBitString() const` 





### `public inline DIS::EntityType ToOpenDIS() const` 





# struct `FEventID` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int32 Site` | 
`public int32 Application` | 
`public int32 EventNumber` | 
`public inline  FEventID()` | 
`public inline  FEventID(DIS::EventID EventID)` | 
`public inline DIS::EventID ToOpenDIS() const` | 

## Members

### `public int32 Site` 





### `public int32 Application` 





### `public int32 EventNumber` 





### `public inline  FEventID()` 





### `public inline  FEventID(DIS::EventID EventID)` 





### `public inline DIS::EventID ToOpenDIS() const` 





# struct `FFirePDU` 

```
struct FFirePDU
  : public FWarfareFamilyPDU
```  

Information about a munition being fired.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int32 FireMissionIndex` | The index number of the fire mission.
`public `[`FEntityID`](#struct-fentityid)` MunitionEntityID` | The entity id of the fired munition or expendable.
`public float Range` | The range that an entity's fire control system has assumed in computing the fire control solution in meters.
`public FVector Velocity` | The velocity of the fired munition at the point whenn the issuing simulation application intends the externally visable effects of the launch to first become apparent represented in world coordinates in meters per second.
`public TArray< double > LocationDouble` | The location from which the munition was launched in world coordinates.
`public FVector Location` | The location from which the munition was launched in world coordinates.
`public `[`FEventID`](#struct-feventid)` EventID` | The event ID generated by the firing entity to associate related firing and detonation events.
`public `[`FBurstDescriptor`](#struct-fburstdescriptor)` BurstDescriptor` | Description of the detonation in the form of a munition descriptor, an explosion descriptor, or an expendable descriptor.
`public inline  FFirePDU()` | 
`public inline virtual  ~FFirePDU()` | 
`public inline void SetupFromOpenDIS(DIS::FirePdu * FirePDUIn)` | 
`public inline void ToOpenDIS(DIS::FirePdu & FirePDUOut)` | 
`public inline virtual TArray< uint8 > ToBytes()` | 

## Members

### `public int32 FireMissionIndex` 

The index number of the fire mission.



### `public `[`FEntityID`](#struct-fentityid)` MunitionEntityID` 

The entity id of the fired munition or expendable.



### `public float Range` 

The range that an entity's fire control system has assumed in computing the fire control solution in meters.

For systems where the range is unknown, range shall be 0

### `public FVector Velocity` 

The velocity of the fired munition at the point whenn the issuing simulation application intends the externally visable effects of the launch to first become apparent represented in world coordinates in meters per second.



### `public TArray< double > LocationDouble` 

The location from which the munition was launched in world coordinates.



### `public FVector Location` 

The location from which the munition was launched in world coordinates.



### `public `[`FEventID`](#struct-feventid)` EventID` 

The event ID generated by the firing entity to associate related firing and detonation events.



### `public `[`FBurstDescriptor`](#struct-fburstdescriptor)` BurstDescriptor` 

Description of the detonation in the form of a munition descriptor, an explosion descriptor, or an expendable descriptor.



### `public inline  FFirePDU()` 





### `public inline virtual  ~FFirePDU()` 





### `public inline void SetupFromOpenDIS(DIS::FirePdu * FirePDUIn)` 





### `public inline void ToOpenDIS(DIS::FirePdu & FirePDUOut)` 





### `public inline virtual TArray< uint8 > ToBytes()` 





# struct `FHeadingPitchRoll` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float Heading` | 
`public float Pitch` | 
`public float Roll` | 
`public inline  FHeadingPitchRoll()` | 
`public inline  FHeadingPitchRoll(const float Heading,const float Pitch,const float Roll)` | 

## Members

### `public float Heading` 





### `public float Pitch` 





### `public float Roll` 





### `public inline  FHeadingPitchRoll()` 





### `public inline  FHeadingPitchRoll(const float Heading,const float Pitch,const float Roll)` 





# struct `FLatLonHeightDouble` 


Stores the latitude, longitude, and height of an entity in 64 bit precision.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public double Latitude` | 
`public double Longitude` | 
`public double Height` | 
`public inline  FLatLonHeightDouble()` | 
`public inline  FLatLonHeightDouble(const double Latitude,const double Longitude,const double Height)` | 

## Members

### `public double Latitude` 





### `public double Longitude` 





### `public double Height` 





### `public inline  FLatLonHeightDouble()` 





### `public inline  FLatLonHeightDouble(const double Latitude,const double Longitude,const double Height)` 





# struct `FLatLonHeightFloat` 


Stores the latitude, longitude, and height of an entity in 32 bit precision.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float Latitude` | 
`public float Longitude` | 
`public float Height` | 
`public inline  FLatLonHeightFloat()` | 
`public inline  FLatLonHeightFloat(const float Latitude,const float Longitude,const float Height)` | 

## Members

### `public float Latitude` 





### `public float Longitude` 





### `public float Height` 





### `public inline  FLatLonHeightFloat()` 





### `public inline  FLatLonHeightFloat(const float Latitude,const float Longitude,const float Height)` 





# struct `FNorthEastDown` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public FVector NorthVector` | 
`public FVector EastVector` | 
`public FVector DownVector` | 
`public inline  FNorthEastDown()` | 
`public inline  FNorthEastDown(FVector NorthVector,FVector EastVector,FVector DownVector)` | 

## Members

### `public FVector NorthVector` 





### `public FVector EastVector` 





### `public FVector DownVector` 





### `public inline  FNorthEastDown()` 





### `public inline  FNorthEastDown(FVector NorthVector,FVector EastVector,FVector DownVector)` 





# struct `FPDU` 


Parent struct for all PDUs.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uint8 ProtocolVersion` | The version of the protocol.
`public uint8 ExerciseID` | 
`public EPDUType PduType` | Type of pdu, unique for each PDU struct.
`public uint8 ProtocolFamily` | Value that refers to the protocol family, e.g.
`public uint8 Timestamp` | 
`public uint8 Length` | Length, in bytes, of the PDU.
`public int32 Padding` | Zero-filled array of padding.
`public inline  FPDU()` | 
`public inline virtual  ~FPDU()` | 
`public inline void SetupFromOpenDIS(DIS::Pdu * PDUIn)` | 
`public inline void ToOpenDIS(DIS::Pdu & PDUOut)` | 
`public inline virtual TArray< uint8 > ToBytes()` | 
`public inline TArray< uint8 > DISDataStreamToBytes(DIS::DataStream DataStream)` | 

## Members

### `public uint8 ProtocolVersion` 

The version of the protocol.

5=DIS-1995, 6=DIS-1998.

### `public uint8 ExerciseID` 





### `public EPDUType PduType` 

Type of pdu, unique for each PDU struct.



### `public uint8 ProtocolFamily` 

Value that refers to the protocol family, e.g.

SimulationManagement, etc.

### `public uint8 Timestamp` 





### `public uint8 Length` 

Length, in bytes, of the PDU.



### `public int32 Padding` 

Zero-filled array of padding.



### `public inline  FPDU()` 





### `public inline virtual  ~FPDU()` 





### `public inline void SetupFromOpenDIS(DIS::Pdu * PDUIn)` 





### `public inline void ToOpenDIS(DIS::Pdu & PDUOut)` 





### `public inline virtual TArray< uint8 > ToBytes()` 





### `public inline TArray< uint8 > DISDataStreamToBytes(DIS::DataStream DataStream)` 





# struct `FPsiThetaPhi` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float Psi` | 
`public float Theta` | 
`public float Phi` | 
`public inline  FPsiThetaPhi()` | 
`public inline  FPsiThetaPhi(const float Psi,const float Theta,const float Phi)` | 

## Members

### `public float Psi` 





### `public float Theta` 





### `public float Phi` 





### `public inline  FPsiThetaPhi()` 





### `public inline  FPsiThetaPhi(const float Psi,const float Theta,const float Phi)` 





# struct `FReceiveSocketInfo` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`FReceiveSocketSettings`](#struct-freceivesocketsettings)` SocketSettings` | 
`public  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` | 
`public  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` | 

## Members

### `public `[`FReceiveSocketSettings`](#struct-freceivesocketsettings)` SocketSettings` 





### `public  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` 





### `public  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` 





# struct `FReceiveSocketMapValue` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public FSocket * ReceiveSocket` | 
`public FUdpSocketReceiver * UDPReceiver` | 
`public inline  FReceiveSocketMapValue()` | 
`public inline  FReceiveSocketMapValue(FSocket * NewReceiveSocket,FUdpSocketReceiver * NewUdpReceiver)` | 
`public inline bool CloseReceiveSocket()` | 

## Members

### `public FSocket * ReceiveSocket` 





### `public FUdpSocketReceiver * UDPReceiver` 





### `public inline  FReceiveSocketMapValue()` 





### `public inline  FReceiveSocketMapValue(FSocket * NewReceiveSocket,FUdpSocketReceiver * NewUdpReceiver)` 





### `public inline bool CloseReceiveSocket()` 





# struct `FReceiveSocketSettings` 


Settings for the UDP receive socket.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public FString SocketDescription` | Friendly description of what this socket is to be used for.
`public int32 BufferSize` | Byte size the buffer of the socket should have.
`public bool bUseMulticast` | Whether or not multicast should be used with this receive socket.
`public bool bAllowLoopback` | Set to true to process packets sent by the local machine.
`public bool bReceiveDataOnGameThread` | Whether we should process our data on the gamethread or the udp thread.
`public inline  FReceiveSocketSettings()` | 

## Members

### `public FString SocketDescription` 

Friendly description of what this socket is to be used for.



### `public int32 BufferSize` 

Byte size the buffer of the socket should have.

Defaults to roughly 2MB.

### `public bool bUseMulticast` 

Whether or not multicast should be used with this receive socket.



### `public bool bAllowLoopback` 

Set to true to process packets sent by the local machine.



### `public bool bReceiveDataOnGameThread` 

Whether we should process our data on the gamethread or the udp thread.



### `public inline  FReceiveSocketSettings()` 





# struct `FRemoveEntityPDU` 

```
struct FRemoveEntityPDU
  : public FSimulationManagementFamilyPDU
```  

Represents a request to remove a single entity from the world.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int64 RequestID` | The specific and unique entity removal request ID.
`public inline  FRemoveEntityPDU()` | Constructor.
`public inline virtual  ~FRemoveEntityPDU()` | Destructor.
`public inline void SetupFromOpenDIS(DIS::RemoveEntityPdu * RemoveEntityPDUIn)` | Creates an instance of this struct using an OpenDIS RemoveEntityPdu class.
`public inline void ToOpenDIS(DIS::RemoveEntityPdu & RemoveEntityPDUOut)` | Creates an instance of an OpenDIS RemoveEntityPdu class from this struct.
`public inline virtual TArray< uint8 > ToBytes()` | Converts the data in this struct to bytes digestible by OpenDIS.

## Members

### `public int64 RequestID` 

The specific and unique entity removal request ID.



### `public inline  FRemoveEntityPDU()` 

Constructor.



### `public inline virtual  ~FRemoveEntityPDU()` 

Destructor.



### `public inline void SetupFromOpenDIS(DIS::RemoveEntityPdu * RemoveEntityPDUIn)` 

Creates an instance of this struct using an OpenDIS RemoveEntityPdu class.

#### Parameters
* `RemoveEntityPDUIn` The OpenDIS RemoveEntityPdu class to convert

### `public inline void ToOpenDIS(DIS::RemoveEntityPdu & RemoveEntityPDUOut)` 

Creates an instance of an OpenDIS RemoveEntityPdu class from this struct.

#### Parameters
* `RemoveEntityPDUOut` The OpenDIS RemoveEntityPdu class representing this struct

### `public inline virtual TArray< uint8 > ToBytes()` 

Converts the data in this struct to bytes digestible by OpenDIS.



# struct `FSendSocketInfo` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`FSendSocketSettings`](#struct-fsendsocketsettings)` SocketSettings` | 
`public  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` | 
`public  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` | 

## Members

### `public `[`FSendSocketSettings`](#struct-fsendsocketsettings)` SocketSettings` 





### `public  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` 





### `public  UPROPERTY(BlueprintReadWrite,EditAnywhere,Category,Meta)` 





# struct `FSendSocketSettings` 


Settings for the UDP send socket.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public EConnectionType SendSocketConnectionType` | Connection type to use for this send socket.
`public FString SocketDescription` | Friendly description of what this socket is to be used for.
`public int32 BufferSize` | Byte size the buffer of the socket should have.
`public inline  FSendSocketSettings()` | 

## Members

### `public EConnectionType SendSocketConnectionType` 

Connection type to use for this send socket.



### `public FString SocketDescription` 

Friendly description of what this socket is to be used for.



### `public int32 BufferSize` 

Byte size the buffer of the socket should have.

Defaults to roughly 2MB.

### `public inline  FSendSocketSettings()` 





# struct `FSimulationManagementFamilyPDU` 

```
struct FSimulationManagementFamilyPDU
  : public FPDU
```  

Common struct for RemoveEntity, Start/Resume, and Stop/Freeze PDUs.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`FEntityID`](#struct-fentityid)` OriginatingEntityID` | The site, application, and reference number of the originating simulation or entity.
`public `[`FEntityID`](#struct-fentityid)` ReceivingEntityID` | The site, application, and reference number of the receiving simulation or entity.
`public inline  FSimulationManagementFamilyPDU()` | 
`public inline virtual  ~FSimulationManagementFamilyPDU()` | 
`public inline void SetupFromOpenDIS(DIS::SimulationManagementFamilyPdu * SimFamilyPDUIn)` | 
`public inline void ToOpenDIS(DIS::SimulationManagementFamilyPdu & simFamilyPDUOut)` | 
`public inline virtual TArray< uint8 > ToBytes()` | 

## Members

### `public `[`FEntityID`](#struct-fentityid)` OriginatingEntityID` 

The site, application, and reference number of the originating simulation or entity.



### `public `[`FEntityID`](#struct-fentityid)` ReceivingEntityID` 

The site, application, and reference number of the receiving simulation or entity.

This can be used to filter packets to the correct simulations/entities

### `public inline  FSimulationManagementFamilyPDU()` 





### `public inline virtual  ~FSimulationManagementFamilyPDU()` 





### `public inline void SetupFromOpenDIS(DIS::SimulationManagementFamilyPdu * SimFamilyPDUIn)` 





### `public inline void ToOpenDIS(DIS::SimulationManagementFamilyPdu & simFamilyPDUOut)` 





### `public inline virtual TArray< uint8 > ToBytes()` 





# struct `FStartResumePDU` 

```
struct FStartResumePDU
  : public FSimulationManagementFamilyPDU
```  

Requests the start or resume of an exercise.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`FClockTime`](#struct-fclocktime)` RealWorldTime` | The real-world time at which the entity/exercise is to start/resume in the exercise.
`public `[`FClockTime`](#struct-fclocktime)` SimulationTime` | The shared time being simulated within a simulation exercise.
`public int64 RequestID` | The specific and unique start/resume request being made by the simulation.
`public inline  FStartResumePDU()` | 
`public inline virtual  ~FStartResumePDU()` | 
`public inline void SetupFromOpenDIS(DIS::StartResumePdu * StartResumePDUIn)` | 
`public inline void ToOpenDIS(DIS::StartResumePdu & StartResumePDUOut)` | 
`public inline virtual TArray< uint8 > ToBytes()` | 

## Members

### `public `[`FClockTime`](#struct-fclocktime)` RealWorldTime` 

The real-world time at which the entity/exercise is to start/resume in the exercise.



### `public `[`FClockTime`](#struct-fclocktime)` SimulationTime` 

The shared time being simulated within a simulation exercise.



### `public int64 RequestID` 

The specific and unique start/resume request being made by the simulation.



### `public inline  FStartResumePDU()` 





### `public inline virtual  ~FStartResumePDU()` 





### `public inline void SetupFromOpenDIS(DIS::StartResumePdu * StartResumePDUIn)` 





### `public inline void ToOpenDIS(DIS::StartResumePdu & StartResumePDUOut)` 





### `public inline virtual TArray< uint8 > ToBytes()` 





# struct `FStopFreezePDU` 

```
struct FStopFreezePDU
  : public FSimulationManagementFamilyPDU
```  

Requests to stop or freeze an exercise.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`FClockTime`](#struct-fclocktime)` RealWorldTime` | The real-world time at which the entity/exercise is to start/resume in the exercise.
`public EReason Reason` | The reason that an entity or exercise was stopped/frozen.
`public int32 FrozenBehavior` | Specification of the internal behavior of the simulation and its appearance while frozen to other participants of the exercise.
`public int32 PaddingOne` | Unused padding.
`public int64 RequestID` | The specific and unique stop/freeze request being made by the simulation.
`public inline  FStopFreezePDU()` | 
`public inline virtual  ~FStopFreezePDU()` | 
`public inline void SetupFromOpenDIS(DIS::StopFreezePdu * StopFreezePDUIn)` | 
`public inline void ToOpenDIS(DIS::StopFreezePdu & StopFreezePDUOut)` | 
`public inline virtual TArray< uint8 > ToBytes()` | 

## Members

### `public `[`FClockTime`](#struct-fclocktime)` RealWorldTime` 

The real-world time at which the entity/exercise is to start/resume in the exercise.



### `public EReason Reason` 

The reason that an entity or exercise was stopped/frozen.



### `public int32 FrozenBehavior` 

Specification of the internal behavior of the simulation and its appearance while frozen to other participants of the exercise.



### `public int32 PaddingOne` 

Unused padding.



### `public int64 RequestID` 

The specific and unique stop/freeze request being made by the simulation.



### `public inline  FStopFreezePDU()` 





### `public inline virtual  ~FStopFreezePDU()` 





### `public inline void SetupFromOpenDIS(DIS::StopFreezePdu * StopFreezePDUIn)` 





### `public inline void ToOpenDIS(DIS::StopFreezePdu & StopFreezePDUOut)` 





### `public inline virtual TArray< uint8 > ToBytes()` 





# struct `FWarfareFamilyPDU` 

```
struct FWarfareFamilyPDU
  : public FPDU
```  

Common struct for Fire and Detonation PDUs.



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`FEntityID`](#struct-fentityid)` FiringEntityID` | The ID of the firing entity.
`public `[`FEntityID`](#struct-fentityid)` TargetEntityID` | The ID of the intended target if known.
`public inline  FWarfareFamilyPDU()` | 
`public inline virtual  ~FWarfareFamilyPDU()` | 
`public inline void SetupFromOpenDIS(DIS::WarfareFamilyPdu * WarfareFamilyPDUIn)` | 
`public inline void ToOpenDIS(DIS::WarfareFamilyPdu & WarfareFamilyPDUOut)` | 
`public inline virtual TArray< uint8 > ToBytes()` | 

## Members

### `public `[`FEntityID`](#struct-fentityid)` FiringEntityID` 

The ID of the firing entity.



### `public `[`FEntityID`](#struct-fentityid)` TargetEntityID` 

The ID of the intended target if known.



### `public inline  FWarfareFamilyPDU()` 





### `public inline virtual  ~FWarfareFamilyPDU()` 





### `public inline void SetupFromOpenDIS(DIS::WarfareFamilyPdu * WarfareFamilyPDUIn)` 





### `public inline void ToOpenDIS(DIS::WarfareFamilyPdu & WarfareFamilyPDUOut)` 





### `public inline virtual TArray< uint8 > ToBytes()` 





# struct `FWorldOrigin` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`FLatLonHeightFloat`](#struct-flatlonheightfloat)` WorldOriginLLH` | 
`public `[`FNorthEastDown`](#struct-fnortheastdown)` WorldOriginNED` | 

## Members

### `public `[`FLatLonHeightFloat`](#struct-flatlonheightfloat)` WorldOriginLLH` 





### `public `[`FNorthEastDown`](#struct-fnortheastdown)` WorldOriginNED` 





