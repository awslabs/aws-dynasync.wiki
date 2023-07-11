# Namespace: types

## Table of contents

### Interfaces

- [AppsyncApiProps](../wiki/types.AppsyncApiProps)
- [Capacity](../wiki/types.Capacity)
- [DynamoAttributes](../wiki/types.DynamoAttributes)
- [DynamoTableProps](../wiki/types.DynamoTableProps)
- [DynasyncProps](../wiki/types.DynasyncProps)
- [GraphQlTypeList](../wiki/types.GraphQlTypeList)
- [IntermediateTypeBase](../wiki/types.IntermediateTypeBase)
- [IntermediateTypeList](../wiki/types.IntermediateTypeList)
- [IntermediateTypeOptions](../wiki/types.IntermediateTypeOptions)
- [IntermediateTypeProps](../wiki/types.IntermediateTypeProps)
- [IntermediateTypes](../wiki/types.IntermediateTypes)
- [KeyAttributes](../wiki/types.KeyAttributes)
- [SchemaFields](../wiki/types.SchemaFields)
- [SchemaGlobal](../wiki/types.SchemaGlobal)
- [SchemaLocal](../wiki/types.SchemaLocal)
- [SchemaTable](../wiki/types.SchemaTable)
- [SchemaTableInstance](../wiki/types.SchemaTableInstance)

### Type Aliases

- [DynamoAttribute](../wiki/types#dynamoattribute)
- [GraphType](../wiki/types#graphtype)
- [IntermediateType](../wiki/types#intermediatetype)
- [SchemaObject](../wiki/types#schemaobject)

## Type Aliases

### DynamoAttribute

Ƭ **DynamoAttribute**: ``"B"`` \| ``"S"`` \| ``"N"``

#### Defined in

[src/types.ts:104](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L104)

___

### GraphType

Ƭ **GraphType**: ``"id"`` \| ``"string"`` \| ``"int"`` \| ``"float"`` \| ``"boolean"`` \| ``"awsDate"`` \| ``"awsTime"`` \| ``"awsDateTime"`` \| ``"awsTimestamp"`` \| ``"awsEmail"`` \| ``"awsJson"`` \| ``"awsUrl"`` \| ``"awsPhone"`` \| ``"awsIpAddress"`` \| ``"intermediate"``

#### Defined in

[src/types.ts:113](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L113)

___

### IntermediateType

Ƭ **IntermediateType**: ``"type"`` \| ``"input"`` \| ``"interface"`` \| ``"union"`` \| ``"enum"``

#### Defined in

[src/types.ts:121](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L121)

___

### SchemaObject

Ƭ **SchemaObject**: `Record`<`string`, `string`\>

#### Defined in

[src/types.ts:110](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L110)
