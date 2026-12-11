# <a id="InteropTypes_ICWrapperAllocator"></a> Interface ICWrapperAllocator

Namespace: [InteropTypes](InteropTypes.md)  
Assembly: InteropTypes.dll  

```csharp
[Guid("5E38B6AC-EC77-419E-B054-00C1CD006105")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICWrapperAllocator
```

## Methods

### <a id="InteropTypes_ICWrapperAllocator_AllocateBStr_System_Int32_"></a> AllocateBStr\(int\)

```csharp
nint AllocateBStr(int NChars)
```

#### Parameters

`NChars` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

### <a id="InteropTypes_ICWrapperAllocator_AllocateMemory_System_Int32_"></a> AllocateMemory\(int\)

```csharp
nint AllocateMemory(int NBytes)
```

#### Parameters

`NBytes` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

### <a id="InteropTypes_ICWrapperAllocator_ReleaseBStr_System_IntPtr_"></a> ReleaseBStr\(nint\)

```csharp
void ReleaseBStr(nint Ptr)
```

#### Parameters

`Ptr` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

### <a id="InteropTypes_ICWrapperAllocator_ReleaseMemory_System_IntPtr_"></a> ReleaseMemory\(nint\)

```csharp
void ReleaseMemory(nint Ptr)
```

#### Parameters

`Ptr` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

