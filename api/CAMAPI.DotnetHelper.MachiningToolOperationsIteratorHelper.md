# <a id="CAMAPI_DotnetHelper_MachiningToolOperationsIteratorHelper"></a> Class MachiningToolOperationsIteratorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMachiningToolOperationsIterator](CAMAPI.ToolsList.ICamApiMachiningToolOperationsIterator.md)

```csharp
public static class MachiningToolOperationsIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachiningToolOperationsIteratorHelper](CAMAPI.DotnetHelper.MachiningToolOperationsIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MachiningToolOperationsIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolOperationsIterator__"></a> AsEnumerable\(ComWrapper<ICamApiMachiningToolOperationsIterator\>\)

Iterator of operations that uses exact tool

```csharp
public static IEnumerable<ICamApiMachiningToolInfo> AsEnumerable(this ComWrapper<ICamApiMachiningToolOperationsIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolOperationsIterator](CAMAPI.ToolsList.ICamApiMachiningToolOperationsIterator.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)\>

### <a id="CAMAPI_DotnetHelper_MachiningToolOperationsIteratorHelper_CurrentOperationIsEmpty_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolOperationsIterator__"></a> CurrentOperationIsEmpty\(ComWrapper<ICamApiMachiningToolOperationsIterator\>\)

Returns true if the current operation is empty. Otherwise false

```csharp
public static bool CurrentOperationIsEmpty(this ComWrapper<ICamApiMachiningToolOperationsIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolOperationsIterator](CAMAPI.ToolsList.ICamApiMachiningToolOperationsIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachiningToolOperationsIteratorHelper_GetCurrentOperationCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolOperationsIterator__"></a> GetCurrentOperationCaption\(ComWrapper<ICamApiMachiningToolOperationsIterator\>\)

Caption of the operation in the project

```csharp
public static string GetCurrentOperationCaption(this ComWrapper<ICamApiMachiningToolOperationsIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolOperationsIterator](CAMAPI.ToolsList.ICamApiMachiningToolOperationsIterator.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachiningToolOperationsIteratorHelper_GetCurrentOperationID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolOperationsIterator__"></a> GetCurrentOperationID\(ComWrapper<ICamApiMachiningToolOperationsIterator\>\)

Unique identifier of the operation in the project

```csharp
public static string GetCurrentOperationID(this ComWrapper<ICamApiMachiningToolOperationsIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolOperationsIterator](CAMAPI.ToolsList.ICamApiMachiningToolOperationsIterator.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachiningToolOperationsIteratorHelper_GetCurrentOperationToolInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolOperationsIterator__"></a> GetCurrentOperationToolInfo\(ComWrapper<ICamApiMachiningToolOperationsIterator\>\)

Tool info for the current operation

```csharp
public static ComWrapper<ICamApiMachiningToolInfo> GetCurrentOperationToolInfo(this ComWrapper<ICamApiMachiningToolOperationsIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolOperationsIterator](CAMAPI.ToolsList.ICamApiMachiningToolOperationsIterator.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)\>

### <a id="CAMAPI_DotnetHelper_MachiningToolOperationsIteratorHelper_MoveNext_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolOperationsIterator__"></a> MoveNext\(ComWrapper<ICamApiMachiningToolOperationsIterator\>\)

Move current operation to the next one. Returns false if there are no operations more

```csharp
public static bool MoveNext(this ComWrapper<ICamApiMachiningToolOperationsIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolOperationsIterator](CAMAPI.ToolsList.ICamApiMachiningToolOperationsIterator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MachiningToolOperationsIteratorHelper_Reset_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolOperationsIterator__"></a> Reset\(ComWrapper<ICamApiMachiningToolOperationsIterator\>\)

Reset iterator to the first operation

```csharp
public static void Reset(this ComWrapper<ICamApiMachiningToolOperationsIterator> iteratorCom)
```

#### Parameters

`iteratorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolOperationsIterator](CAMAPI.ToolsList.ICamApiMachiningToolOperationsIterator.md)\>

