# DIS Runtime

Initialization class for plugin runtime module.

See [Unreal Engine|IModuleInterface](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Modules/IModuleInterface/) and [Unreal Engine|Creating a Gameplay Module](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/ModuleQuickStart/) for more information.

```cpp
class FDISRuntimeModule
    : public IModuleInterface
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* [Modules/ModuleManager.h](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Modules/FModuleManager/)

[Back to Top](#dis-runtime)

---

## Members

||||Name|Description|
|---|---|---:|---|---|
|Protected||void*|[DLLHandle](#dll-handle)|Handle to DLL|

## Functions

||||Name|Description|
|---|---|---:|---|---|
|Public|virtual|void|[StartupModule](#startup-module)()|Called right after the module DLL has been loaded and the module object has been created|
|Public|virtual|void|[ShutdownModule](#shutdown-module)()|Called before the module is unloaded, right before the module object is destroyed|

## Details

### DLL Handle

```cpp
protected void* DLLHandle
```

Handle to DLL

[Back to Top](#dis-runtime)

---

### Startup Module

```cpp
public virtual void StartupModule() override
```

Called right after the module DLL has been loaded and the module object has been created. Load dependent modules here, and they will be guaranteed to be available during ShutdownModule.

[Back to Top](#dis-runtime)

---

### Shutdown Module

```cpp
public virtual void ShutdownModule() override
```

Called before the module is unloaded, right before the module object is destroyed.

[Back to Top](#dis-runtime)

---
