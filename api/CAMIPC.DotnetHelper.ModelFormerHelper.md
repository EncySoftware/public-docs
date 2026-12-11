# <a id="CAMIPC_DotnetHelper_ModelFormerHelper"></a> Class ModelFormerHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)

```csharp
public static class ModelFormerHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ModelFormerHelper](CAMIPC.DotnetHelper.ModelFormerHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ModelFormerHelper_BeginEdit_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormer__"></a> BeginEdit\(ComWrapper<ICamIpcModelFormer\>\)

Open an edit session: remember the items and their properties, so that EndEdit(false) brings them back.
Throws when a session is already open.

```csharp
public static void BeginEdit(this ComWrapper<ICamIpcModelFormer> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormer__"></a> Clear\(ComWrapper<ICamIpcModelFormer\>\)

Delete every item of the former

```csharp
public static void Clear(this ComWrapper<ICamIpcModelFormer> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormer__"></a> Count\(ComWrapper<ICamIpcModelFormer\>\)

```csharp
public static int Count(this ComWrapper<ICamIpcModelFormer> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ModelFormerHelper_EndEdit_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormer__System_Boolean_"></a> EndEdit\(ComWrapper<ICamIpcModelFormer\>, bool\)

Close the edit session: keep the changes made since BeginEdit, or roll them back when
<code class="paramref">applyChanges</code> is false. Throws when no session is open.

```csharp
public static void EndEdit(this ComWrapper<ICamIpcModelFormer> modelFormerCom, bool applyChanges)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

`applyChanges` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ModelFormerHelper_EnumerateSelected__1_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormer__"></a> EnumerateSelected<T\>\(ComWrapper<ICamIpcModelFormer\>\)

Перечисление ВЫДЕЛЕННЫХ item'ов нужного типа — то же выделение, к которому применяет
правку форма свойств. Каждый wrapper диспозится автоматически при переходе к следующей
итерации или выходе из foreach — caller'у using не нужен.

```csharp
public static IEnumerable<ComWrapper<T>> EnumerateSelected<T>(this ComWrapper<ICamIpcModelFormer> modelFormerCom) where T : class
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<T\>\>

#### Type Parameters

`T` 

### <a id="CAMIPC_DotnetHelper_ModelFormerHelper_FindByFullName_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormer__System_String_"></a> FindByFullName\(ComWrapper<ICamIpcModelFormer\>, string\)

Find an item by its full hierarchical name (matches ICamIpcModelItem.Caption).
For JA items created from geometry the FullName is the same path accepted by
ICamIpcGeomModel.FindByFullName (e.g. "Part\Part1.igs\Face6").

```csharp
public static ComWrapper<ICamIpcModelItem> FindByFullName(this ComWrapper<ICamIpcModelFormer> modelFormerCom, string fullName)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

`fullName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerHelper_FindItem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormer__System_String_"></a> FindItem\(ComWrapper<ICamIpcModelFormer\>, string\)

```csharp
public static ComWrapper<ICamIpcModelItem> FindItem(this ComWrapper<ICamIpcModelFormer> modelFormerCom, string itemID)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

`itemID` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerHelper_IsEdited_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormer__"></a> IsEdited\(ComWrapper<ICamIpcModelFormer\>\)

An edit session (BeginEdit) is open.

```csharp
public static bool IsEdited(this ComWrapper<ICamIpcModelFormer> modelFormerCom)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ModelFormerHelper_Item_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormer__System_Int32_"></a> Item\(ComWrapper<ICamIpcModelFormer\>, int\)

```csharp
public static ComWrapper<ICamIpcModelItem> Item(this ComWrapper<ICamIpcModelFormer> modelFormerCom, int index)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelItem](CAMIPC.ModelFormerTypes.ICamIpcModelItem.md)\>

### <a id="CAMIPC_DotnetHelper_ModelFormerHelper_TryBeginEdit_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormer__CAMAPI_ResultStatus_TResultStatus__"></a> TryBeginEdit\(ComWrapper<ICamIpcModelFormer\>, out TResultStatus\)

Open an edit session; false with the reason in <code class="paramref">status</code> when a session is already open

```csharp
public static bool TryBeginEdit(this ComWrapper<ICamIpcModelFormer> modelFormerCom, out TResultStatus status)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ModelFormerHelper_TryEndEdit_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcModelFormer__System_Boolean_CAMAPI_ResultStatus_TResultStatus__"></a> TryEndEdit\(ComWrapper<ICamIpcModelFormer\>, bool, out TResultStatus\)

Close the edit session; false with the reason in <code class="paramref">status</code> when no session is open

```csharp
public static bool TryEndEdit(this ComWrapper<ICamIpcModelFormer> modelFormerCom, bool applyChanges, out TResultStatus status)
```

#### Parameters

`modelFormerCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcModelFormer](CAMIPC.ModelFormerTypes.ICamIpcModelFormer.md)\>

`applyChanges` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

