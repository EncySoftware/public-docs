# <a id="CAMIPC_SimulationScene_ICamIpcSimulationScene"></a> Interface ICamIpcSimulationScene

Namespace: [CAMIPC.SimulationScene](CAMIPC.SimulationScene.md)  
Assembly: CAMIPC.SimulationScene.dll  

```csharp
[Guid("E1F0F938-EAB0-4306-ADB5-DE180A176CBF")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcSimulationScene
```

## Properties

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationScene_Generation"></a> Generation

```csharp
int Generation { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationScene_SceneObjectCount"></a> SceneObjectCount

```csharp
int SceneObjectCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationScene_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationScene_GetSceneObject_System_Int32_System_Int32_System_Int32_CAMIPC_ExecuteContext_TExecuteContext__"></a> GetSceneObject\(int, int, int, ref TExecuteContext\)

```csharp
ICamIpcSimulationSceneObject GetSceneObject(int Index, int Generation, int FirstPoint, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Generation` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`FirstPoint` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

#### Returns

 [ICamIpcSimulationSceneObject](CAMIPC.SimulationScene.ICamIpcSimulationSceneObject.md)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationScene_RegisterHandler_System_String_CAMIPC_EventHandler_ICamIpcEventHandler_CAMIPC_EventHandler_ICamIpcEventListener_CAMIPC_ExecuteContext_TExecuteContext__"></a> RegisterHandler\(string, ICamIpcEventHandler, ICamIpcEventListener, ref TExecuteContext\)

```csharp
void RegisterHandler(string HandlerIdent, ICamIpcEventHandler Handler, ICamIpcEventListener Listener, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Handler` [ICamIpcEventHandler](CAMIPC.EventHandler.ICamIpcEventHandler.md)

`Listener` [ICamIpcEventListener](CAMIPC.EventHandler.ICamIpcEventListener.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

### <a id="CAMIPC_SimulationScene_ICamIpcSimulationScene_UnregisterHandler_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> UnregisterHandler\(string, ref TExecuteContext\)

```csharp
void UnregisterHandler(string HandlerIdent, ref TExecuteContext ExecuteContext)
```

#### Parameters

`HandlerIdent` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

