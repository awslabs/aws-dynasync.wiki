# Interface: SchemaTable

[types](../wiki/types).SchemaTable

## Hierarchy

- `SchemaTableBase`

  ↳ **`SchemaTable`**

## Table of contents

### Properties

- [attributes](../wiki/types.SchemaTable#attributes)
- [auto](../wiki/types.SchemaTable#auto)
- [globalSecondaryIndexes](../wiki/types.SchemaTable#globalsecondaryindexes)
- [localSecondaryIndexes](../wiki/types.SchemaTable#localsecondaryindexes)
- [mutation](../wiki/types.SchemaTable#mutation)
- [partitionKey](../wiki/types.SchemaTable#partitionkey)
- [prefix](../wiki/types.SchemaTable#prefix)
- [props](../wiki/types.SchemaTable#props)
- [query](../wiki/types.SchemaTable#query)
- [scan](../wiki/types.SchemaTable#scan)
- [sortKey](../wiki/types.SchemaTable#sortkey)
- [subscription](../wiki/types.SchemaTable#subscription)
- [tableName](../wiki/types.SchemaTable#tablename)
- [tableProps](../wiki/types.SchemaTable#tableprops)

## Properties

### attributes

• `Optional` **attributes**: `Record`<`string`, `string`\>

#### Defined in

[src/types.ts:29](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L29)

___

### auto

• `Optional` **auto**: `boolean`

#### Inherited from

SchemaTableBase.auto

#### Defined in

[src/types.ts:47](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L47)

___

### globalSecondaryIndexes

• `Optional` **globalSecondaryIndexes**: (`string` \| `SchemaGlobalIndex` \| [`SchemaGlobal`](../wiki/types.SchemaGlobal))[]

#### Defined in

[src/types.ts:30](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L30)

___

### localSecondaryIndexes

• `Optional` **localSecondaryIndexes**: (`string` \| `SchemaLocalIndex` \| [`SchemaLocal`](../wiki/types.SchemaLocal))[]

#### Defined in

[src/types.ts:31](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L31)

___

### mutation

• `Optional` **mutation**: `boolean`

#### Inherited from

SchemaTableBase.mutation

#### Defined in

[src/types.ts:50](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L50)

___

### partitionKey

• **partitionKey**: `string` \| `KeyInstance`

#### Defined in

[src/types.ts:27](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L27)

___

### prefix

• `Optional` **prefix**: `string`

#### Defined in

[src/types.ts:32](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L32)

___

### props

• `Optional` **props**: [`DynamoTableProps`](../wiki/types.DynamoTableProps)

#### Inherited from

SchemaTableBase.props

#### Defined in

[src/types.ts:45](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L45)

___

### query

• `Optional` **query**: `boolean`

#### Inherited from

SchemaTableBase.query

#### Defined in

[src/types.ts:49](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L49)

___

### scan

• `Optional` **scan**: `boolean`

#### Inherited from

SchemaTableBase.scan

#### Defined in

[src/types.ts:46](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L46)

___

### sortKey

• `Optional` **sortKey**: `string` \| `KeyInstance`

#### Defined in

[src/types.ts:28](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L28)

___

### subscription

• `Optional` **subscription**: `boolean`

#### Inherited from

SchemaTableBase.subscription

#### Defined in

[src/types.ts:48](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L48)

___

### tableName

• `Readonly` **tableName**: `string`

#### Inherited from

SchemaTableBase.tableName

#### Defined in

[src/types.ts:44](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L44)

___

### tableProps

• `Optional` **tableProps**: [`DynamoTableProps`](../wiki/types.DynamoTableProps)

#### Defined in

[src/types.ts:33](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L33)
