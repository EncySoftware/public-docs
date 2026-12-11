# <a id="CAMAPI_SimulationScene_ICamApiSimulationScene"></a> Interface ICamApiSimulationScene

Namespace: [CAMAPI.SimulationScene](CAMAPI.SimulationScene.md)  
Assembly: CAMAPI.SimulationScene.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C23F9611-1C6D-4614-BFCC-672C43CCBAA4")]
public interface ICamApiSimulationScene
```

## Properties

### <a id="CAMAPI_SimulationScene_ICamApiSimulationScene_Generation"></a> Generation

```csharp
int Generation { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SimulationScene_ICamApiSimulationScene_SceneObjectCount"></a> SceneObjectCount

```csharp
int SceneObjectCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_SimulationScene_ICamApiSimulationScene_GetSceneObject_System_Int32_System_Int32_"></a> GetSceneObject\(int, int\)

```csharp
ICamApiSimulationSceneObject GetSceneObject(int Index, int Generation)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Generation` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiSimulationSceneObject](CAMAPI.SimulationScene.ICamApiSimulationSceneObject.md)

### <a id="CAMAPI_SimulationScene_ICamApiSimulationScene_RegisterHandler_System_String_CAMAPI_EventHandler_ICamApiEventHandler_CAMAPI_Generic_List_IListString_CAMAPI_ResultStatus_TResultStatus__"></a> RegisterHandler\(string, ICamApiEventHandler, IListString, out TResultStatus\)

```csharp
void RegisterHandler(string HandlerIdent, ICamApiEventHandler Handler, IListString Events, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamApiEventHandler](CAMAPI.EventHandler.ICamApiEventHandler.md)

`Events` [IListString](CAMAPI.Generic.List.IListString.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="CAMAPI_SimulationScene_ICamApiSimulationScene_UnregisterHandler_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> UnregisterHandler\(string, out TResultStatus\)

```csharp
void UnregisterHandler(string HandlerIdent, out TResultStatus ResultStatus)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

