# <a id="CAMIPC_DotnetHelper_ApproachReturnRuleHelper"></a> Class ApproachReturnRuleHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcApproachReturnRule](CAMIPC.TechOperation.ICamIpcApproachReturnRule.md)

```csharp
public static class ApproachReturnRuleHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ApproachReturnRuleHelper](CAMIPC.DotnetHelper.ApproachReturnRuleHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ApproachReturnRuleHelper_AddCommand_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcApproachReturnRule__System_Int32_"></a> AddCommand\(ComWrapper<ICamIpcApproachReturnRule\>, int\)

Append a new command of the given position type at the end. Returns the new command.

```csharp
public static ComWrapper<ICamIpcApproachReturnCommand> AddCommand(this ComWrapper<ICamIpcApproachReturnRule> ruleCom, int positionType)
```

#### Parameters

`ruleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnRule](CAMIPC.TechOperation.ICamIpcApproachReturnRule.md)\>

`positionType` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md)\>

### <a id="CAMIPC_DotnetHelper_ApproachReturnRuleHelper_Clear_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcApproachReturnRule__"></a> Clear\(ComWrapper<ICamIpcApproachReturnRule\>\)

Remove all commands from the rule.

```csharp
public static void Clear(this ComWrapper<ICamIpcApproachReturnRule> ruleCom)
```

#### Parameters

`ruleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnRule](CAMIPC.TechOperation.ICamIpcApproachReturnRule.md)\>

### <a id="CAMIPC_DotnetHelper_ApproachReturnRuleHelper_CommandCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcApproachReturnRule__"></a> CommandCount\(ComWrapper<ICamIpcApproachReturnRule\>\)

Number of commands currently in the rule.

```csharp
public static int CommandCount(this ComWrapper<ICamIpcApproachReturnRule> ruleCom)
```

#### Parameters

`ruleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnRule](CAMIPC.TechOperation.ICamIpcApproachReturnRule.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ApproachReturnRuleHelper_DeleteCommand_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcApproachReturnRule__System_Int32_"></a> DeleteCommand\(ComWrapper<ICamIpcApproachReturnRule\>, int\)

Delete the command at the given index.

```csharp
public static void DeleteCommand(this ComWrapper<ICamIpcApproachReturnRule> ruleCom, int index)
```

#### Parameters

`ruleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnRule](CAMIPC.TechOperation.ICamIpcApproachReturnRule.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_ApproachReturnRuleHelper_GetCommand_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_TechOperation_ICamIpcApproachReturnRule__System_Int32_"></a> GetCommand\(ComWrapper<ICamIpcApproachReturnRule\>, int\)

Command at the given index. Throws if the index is out of range.

```csharp
public static ComWrapper<ICamIpcApproachReturnCommand> GetCommand(this ComWrapper<ICamIpcApproachReturnRule> ruleCom, int index)
```

#### Parameters

`ruleCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnRule](CAMIPC.TechOperation.ICamIpcApproachReturnRule.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcApproachReturnCommand](CAMIPC.TechOperation.ICamIpcApproachReturnCommand.md)\>

