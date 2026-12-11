# <a id="CAMAPI_TechSolvers_ICamApiPoint3DList"></a> Interface ICamApiPoint3DList

Namespace: [CAMAPI.TechSolvers](CAMAPI.TechSolvers.md)  
Assembly: CAMAPI.TechSolvers.dll  

```csharp
[Guid("101B1EB0-61FA-4788-86C0-25D72E817AC7")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiPoint3DList
```

## Properties

### <a id="CAMAPI_TechSolvers_ICamApiPoint3DList_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_TechSolvers_ICamApiPoint3DList_Add_STTypes_TST3DPoint_"></a> Add\(TST3DPoint\)

```csharp
int Add(TST3DPoint Point)
```

#### Parameters

`Point` [TST3DPoint](STTypes.TST3DPoint.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_TechSolvers_ICamApiPoint3DList_Item_System_Int32_"></a> Item\(int\)

```csharp
TST3DPoint Item(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

