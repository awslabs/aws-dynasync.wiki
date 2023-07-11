# Interface: SchemaTableInstance

[types](../wiki/types).SchemaTableInstance

## Hierarchy

- `Required`<`SchemaTableBase`\>

  ↳ **`SchemaTableInstance`**

## Table of contents

### Properties

- [attributes](../wiki/types.SchemaTableInstance#attributes)
- [auto](../wiki/types.SchemaTableInstance#auto)
- [globalSecondaryIndexes](../wiki/types.SchemaTableInstance#globalsecondaryindexes)
- [localSecondaryIndexes](../wiki/types.SchemaTableInstance#localsecondaryindexes)
- [mutation](../wiki/types.SchemaTableInstance#mutation)
- [primaryKey](../wiki/types.SchemaTableInstance#primarykey)
- [props](../wiki/types.SchemaTableInstance#props)
- [query](../wiki/types.SchemaTableInstance#query)
- [scan](../wiki/types.SchemaTableInstance#scan)
- [subscription](../wiki/types.SchemaTableInstance#subscription)
- [tableName](../wiki/types.SchemaTableInstance#tablename)

## Properties

### attributes

• **attributes**: `Record`<`string`, `string`\>

#### Defined in

[src/types.ts:40](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L40)

___

### auto

• **auto**: `boolean`

#### Inherited from

Required.auto

#### Defined in

[src/types.ts:47](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L47)

___

### globalSecondaryIndexes

• **globalSecondaryIndexes**: `SchemaGlobalIndex`[]

#### Defined in

[src/types.ts:38](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L38)

___

### localSecondaryIndexes

• **localSecondaryIndexes**: `SchemaLocalIndex`[]

#### Defined in

[src/types.ts:37](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L37)

___

### mutation

• **mutation**: `boolean`

#### Inherited from

Required.mutation

#### Defined in

[src/types.ts:50](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L50)

___

### primaryKey

• **primaryKey**: `SchemaPrimaryKey`

#### Defined in

[src/types.ts:39](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L39)

___

### props

• **props**: [`DynamoTableProps`](../wiki/types.DynamoTableProps)

#### Inherited from

Required.props

#### Defined in

[src/types.ts:45](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L45)

___

### query

• **query**: `boolean`

#### Inherited from

Required.query

#### Defined in

[src/types.ts:49](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L49)

___

### scan

• **scan**: `boolean`

#### Inherited from

Required.scan

#### Defined in

[src/types.ts:46](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L46)

___

### subscription

• **subscription**: `boolean`

#### Inherited from

Required.subscription

#### Defined in

[src/types.ts:48](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L48)

___

### tableName

• `Readonly` **tableName**: `string`

#### Inherited from

Required.tableName

#### Defined in

[src/types.ts:44](https://github.com/awslabs/aws-dynasync/blob/cf02de4/src/types.ts#L44)
