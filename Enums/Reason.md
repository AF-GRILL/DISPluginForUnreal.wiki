# Reason

Specifies the reason that an entity or exercise was stopped/frozen.

```cpp
enum class EReason : uint8
{
	Other,
	Recess,
	Termination,
	SystemFailure,
	SecurityViolation,
	EntityReconstruction,
	StopForReset,
	StopForRestart,
	AbortTrainingReturnToTacticalOperations
};
```

---

## Values

|Name|Description|
|---:|---|
|Other||
|Recess||
|Termination||
|SystemFailure||
|SecurityViolation||
|EntityReconstruction||
|StopForReset||
|StopForRestart||
|AbortTrainingReturnToTacticalOperations||

---
