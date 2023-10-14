# Interface: DynasyncProps

[types](../wiki/types).DynasyncProps

## Hierarchy

- `ResourceProps`

  ↳ **`DynasyncProps`**

## Table of contents

### Properties

- [account](../wiki/types.DynasyncProps#account)
- [apiProps](../wiki/types.DynasyncProps#apiprops)
- [auth](../wiki/types.DynasyncProps#auth)
- [configFile](../wiki/types.DynasyncProps#configfile)
- [deleteTablesWithStack](../wiki/types.DynasyncProps#deletetableswithstack)
- [environmentFromArn](../wiki/types.DynasyncProps#environmentfromarn)
- [physicalName](../wiki/types.DynasyncProps#physicalname)
- [region](../wiki/types.DynasyncProps#region)
- [tableProps](../wiki/types.DynasyncProps#tableprops)
- [tables](../wiki/types.DynasyncProps#tables)
- [types](../wiki/types.DynasyncProps#types)
- [userPool](../wiki/types.DynasyncProps#userpool)
- [userPoolDeny](../wiki/types.DynasyncProps#userpooldeny)
- [userPoolRegex](../wiki/types.DynasyncProps#userpoolregex)

## Properties

### account

• `Optional` `Readonly` **account**: `string`

The AWS account ID this resource belongs to.

**`Default`**

```ts
- the resource is in the same account as the stack it belongs to
```

#### Inherited from

ResourceProps.account

#### Defined in

node_modules/aws-cdk-lib/core/lib/resource.d.ts:79

___

### apiProps

• `Optional` **apiProps**: [`AppsyncApiProps`](../wiki/types.AppsyncApiProps)

#### Defined in

[src/types.ts:21](https://github.com/awslabs/aws-dynasync/blob/8361421/src/types.ts#L21)

___

### auth

• `Optional` **auth**: `AuthorizationMode`[]

#### Defined in

[src/types.ts:23](https://github.com/awslabs/aws-dynasync/blob/8361421/src/types.ts#L23)

___

### configFile

• `Optional` **configFile**: `string`

#### Defined in

[src/types.ts:17](https://github.com/awslabs/aws-dynasync/blob/8361421/src/types.ts#L17)

___

### deleteTablesWithStack

• `Optional` **deleteTablesWithStack**: `boolean`

#### Defined in

[src/types.ts:24](https://github.com/awslabs/aws-dynasync/blob/8361421/src/types.ts#L24)

___

### environmentFromArn

• `Optional` `Readonly` **environmentFromArn**: `string`

ARN to deduce region and account from

The ARN is parsed and the account and region are taken from the ARN.
This should be used for imported resources.

Cannot be supplied together with either `account` or `region`.

**`Default`**

- take environment from `account`, `region` parameters, or use Stack environment.

#### Inherited from

ResourceProps.environmentFromArn

#### Defined in

node_modules/aws-cdk-lib/core/lib/resource.d.ts:96

___

### physicalName

• `Optional` `Readonly` **physicalName**: `string`

The value passed in by users to the physical name prop of the resource.

- `undefined` implies that a physical name will be allocated by
  CloudFormation during deployment.
- a concrete value implies a specific physical name
- `PhysicalName.GENERATE_IF_NEEDED` is a marker that indicates that a physical will only be generated
  by the CDK if it is needed for cross-environment references. Otherwise, it will be allocated by CloudFormation.

**`Default`**

```ts
- The physical name will be allocated by CloudFormation at deployment time
```

#### Inherited from

ResourceProps.physicalName

#### Defined in

node_modules/aws-cdk-lib/core/lib/resource.d.ts:73

___

### region

• `Optional` `Readonly` **region**: `string`

The AWS region this resource belongs to.

**`Default`**

```ts
- the resource is in the same region as the stack it belongs to
```

#### Inherited from

ResourceProps.region

#### Defined in

node_modules/aws-cdk-lib/core/lib/resource.d.ts:85

___

### tableProps

• `Optional` **tableProps**: [`DynamoTableProps`](../wiki/types.DynamoTableProps)

#### Defined in

[src/types.ts:22](https://github.com/awslabs/aws-dynasync/blob/8361421/src/types.ts#L22)

___

### tables

• `Optional` **tables**: (`DbTable` \| [`SchemaTable`](../wiki/types.SchemaTable))[]

#### Defined in

[src/types.ts:16](https://github.com/awslabs/aws-dynasync/blob/8361421/src/types.ts#L16)

___

### types

• `Optional` **types**: [`GraphQlTypeList`](../wiki/types.GraphQlTypeList)

#### Defined in

[src/types.ts:18](https://github.com/awslabs/aws-dynasync/blob/8361421/src/types.ts#L18)

___

### userPool

• `Optional` **userPool**: `IUserPool`

#### Defined in

[src/types.ts:15](https://github.com/awslabs/aws-dynasync/blob/8361421/src/types.ts#L15)

___

### userPoolDeny

• `Optional` **userPoolDeny**: `boolean`

#### Defined in

[src/types.ts:20](https://github.com/awslabs/aws-dynasync/blob/8361421/src/types.ts#L20)

___

### userPoolRegex

• `Optional` **userPoolRegex**: `string`

#### Defined in

[src/types.ts:19](https://github.com/awslabs/aws-dynasync/blob/8361421/src/types.ts#L19)
