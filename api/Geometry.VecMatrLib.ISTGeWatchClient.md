# <a id="Geometry_VecMatrLib_ISTGeWatchClient"></a> Interface ISTGeWatchClient

Namespace: [Geometry.VecMatrLib](Geometry.VecMatrLib.md)  
Assembly: Geometry.VecMatrLib.dll  

```csharp
public interface ISTGeWatchClient : ISTGeWatch
```

#### Implements

[ISTGeWatch](Geometry.VecMatrLib.ISTGeWatch.md)

## Methods

### <a id="Geometry_VecMatrLib_ISTGeWatchClient_IsRunning"></a> IsRunning\(\)

```csharp
bool IsRunning()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_ISTGeWatchClient_Run"></a> Run\(\)

```csharp
bool Run()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_ISTGeWatchClient_Run_System_String_"></a> Run\(string\)

```csharp
bool Run(string GeWatchPath)
```

#### Parameters

`GeWatchPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Geometry_VecMatrLib_ISTGeWatchClient_Watch_Geometry_VecMatrLib_ISTGeWatchable_"></a> Watch\(ISTGeWatchable\)

```csharp
void Watch(ISTGeWatchable obj)
```

#### Parameters

`obj` [ISTGeWatchable](Geometry.VecMatrLib.ISTGeWatchable.md)

### <a id="Geometry_VecMatrLib_ISTGeWatchClient_Watch_Geometry_VecMatrLib_ISTGeWatchable_System_String_"></a> Watch\(ISTGeWatchable, string\)

```csharp
void Watch(ISTGeWatchable obj, string name)
```

#### Parameters

`obj` [ISTGeWatchable](Geometry.VecMatrLib.ISTGeWatchable.md)

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

