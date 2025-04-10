# DIS Interface

The DIS Interface is used for getting the DIS Send and Receive components from needed DIS Entities.

```cpp
class UDISInterface
  : public UInterface
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* [DISRecieveComponent.h](./DISReceiveComponent)
* [DISSendComponent.h](./DISSendComponent)

[Back to Top](#dis-interface)

---

## Members

None

[Back to Top](#dis-interface)

---

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public||[UDISReceiveComponent](./DISReceiveComponent)*|[GetActorDISReceiveComponent](#getactordisreceivecomponent)()|Gets this actor's DIS Receive Component if one exists|
|Public||[UDISSendComponent](./DISSendComponent)*|[GetActorDISSendComponent](#getactordissendcomponent)|Gets this actor's DIS Send component if one exists|

[Back to Top](#dis-interface)

---

## Details

### GetActorDISReceiveComponent

```cpp
UDISReceiveComponent* GetActorDISReceiveComponent()
```

Gets this actor's DIS Receive Component if one exists.

Category: `GRILL DIS|DIS Interface`

No parameters

|Returns|
|---|
|A reference to this actor's DIS Receive Component if one exists|

[Back to Top](#dis-interface)

---

### GetActorDISSendComponent

```cpp
UDISSendComponent* GetActorDISSendComponent()
```

Gets this actor's DIS Send component if one exists.

Category: `GRILL DIS|DIS Interface`

No parameters

|Returns|
|---|
|A reference to this actor's DIS Send Component if one exists|

[Back to Top](#dis-interface)

---
