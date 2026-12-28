# `transformTransformationFpeImportedKey` Submodule <a name="`transformTransformationFpeImportedKey` Submodule" id="@cdktn/provider-vault.transformTransformationFpeImportedKey"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### TransformTransformationFpeImportedKey <a name="TransformTransformationFpeImportedKey" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable, cdktn.ITerraformResource, cdktn.ITerraformDependable, cdktn.ITerraformAddressable, cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key | vault_transform_transformation_fpe_imported_key}.

#### Initializers <a name="Initializers" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer"></a>

```typescript
import { transformTransformationFpeImportedKey } from '@cdktn/provider-vault'

new transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey(scope: Construct, id: string, config: TransformTransformationFpeImportedKeyConfig)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.scope">scope</a></code> | <code>constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.id">id</a></code> | <code>string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.config">config</a></code> | <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig">TransformTransformationFpeImportedKeyConfig</a></code> | *No description.* |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.id"></a>

- *Type:* string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `config`<sup>Required</sup> <a name="config" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig">TransformTransformationFpeImportedKeyConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toString">toString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addOverride">addOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.overrideLogicalId">overrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetOverrideLogicalId">resetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toHclTerraform">toHclTerraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toMetadata">toMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toTerraform">toTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addDependsOn">addDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addMoveTarget">addMoveTarget</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.hasResourceMove">hasResourceMove</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.importFrom">importFrom</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.instanceFqn">instanceFqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveFromId">moveFromId</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveTo">moveTo</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveToId">moveToId</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetAllowedRoles">resetAllowedRoles</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetCiphertextWo">resetCiphertextWo</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetCiphertextWoVersion">resetCiphertextWoVersion</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetDeletionAllowed">resetDeletionAllowed</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetHashFunction">resetHashFunction</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetMaxTweakLen">resetMaxTweakLen</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetNamespace">resetNamespace</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetTweakSource">resetTweakSource</a></code> | *No description.* |

---

##### `toString` <a name="toString" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toString"></a>

```typescript
public toString(): string
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.with"></a>

```typescript
public with(mixins: ...IMixin[]): IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.with.parameter.mixins"></a>

- *Type:* ...constructs.IMixin[]

The mixins to apply.

---

##### `addOverride` <a name="addOverride" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addOverride"></a>

```typescript
public addOverride(path: string, value: any): void
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addOverride.parameter.path"></a>

- *Type:* string

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addOverride.parameter.value"></a>

- *Type:* any

---

##### `overrideLogicalId` <a name="overrideLogicalId" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.overrideLogicalId"></a>

```typescript
public overrideLogicalId(newLogicalId: string): void
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* string

The new logical ID to use for this stack element.

---

##### `resetOverrideLogicalId` <a name="resetOverrideLogicalId" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetOverrideLogicalId"></a>

```typescript
public resetOverrideLogicalId(): void
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `toHclTerraform` <a name="toHclTerraform" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toHclTerraform"></a>

```typescript
public toHclTerraform(): any
```

##### `toMetadata` <a name="toMetadata" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toMetadata"></a>

```typescript
public toMetadata(): any
```

##### `toTerraform` <a name="toTerraform" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toTerraform"></a>

```typescript
public toTerraform(): any
```

Adds this resource to the terraform JSON output.

##### `addDependsOn` <a name="addDependsOn" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addDependsOn"></a>

```typescript
public addDependsOn(dependency: ITerraformDependable): void
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addDependsOn.parameter.dependency"></a>

- *Type:* cdktn.ITerraformDependable

---

##### `addMoveTarget` <a name="addMoveTarget" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addMoveTarget"></a>

```typescript
public addMoveTarget(moveTarget: string): void
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addMoveTarget.parameter.moveTarget"></a>

- *Type:* string

The string move target that will correspond to this resource.

---

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `hasResourceMove` <a name="hasResourceMove" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.hasResourceMove"></a>

```typescript
public hasResourceMove(): TerraformResourceMoveByTarget | TerraformResourceMoveById
```

##### `importFrom` <a name="importFrom" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.importFrom"></a>

```typescript
public importFrom(id: string, provider?: TerraformProvider): void
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.importFrom.parameter.id"></a>

- *Type:* string

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.importFrom.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `instanceFqn` <a name="instanceFqn" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.instanceFqn"></a>

```typescript
public instanceFqn(key: string | number): string
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.instanceFqn.parameter.key"></a>

- *Type:* string | number

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `moveFromId` <a name="moveFromId" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveFromId"></a>

```typescript
public moveFromId(id: string): void
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveFromId.parameter.id"></a>

- *Type:* string

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `moveTo` <a name="moveTo" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveTo"></a>

```typescript
public moveTo(moveTarget: string, index?: string | number): void
```

Moves this resource to the target resource given by moveTarget.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveTo.parameter.moveTarget"></a>

- *Type:* string

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveTo.parameter.index"></a>

- *Type:* string | number

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `moveToId` <a name="moveToId" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveToId"></a>

```typescript
public moveToId(id: string): void
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveToId.parameter.id"></a>

- *Type:* string

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `resetAllowedRoles` <a name="resetAllowedRoles" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetAllowedRoles"></a>

```typescript
public resetAllowedRoles(): void
```

##### `resetCiphertextWo` <a name="resetCiphertextWo" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetCiphertextWo"></a>

```typescript
public resetCiphertextWo(): void
```

##### `resetCiphertextWoVersion` <a name="resetCiphertextWoVersion" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetCiphertextWoVersion"></a>

```typescript
public resetCiphertextWoVersion(): void
```

##### `resetDeletionAllowed` <a name="resetDeletionAllowed" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetDeletionAllowed"></a>

```typescript
public resetDeletionAllowed(): void
```

##### `resetHashFunction` <a name="resetHashFunction" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetHashFunction"></a>

```typescript
public resetHashFunction(): void
```

##### `resetMaxTweakLen` <a name="resetMaxTweakLen" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetMaxTweakLen"></a>

```typescript
public resetMaxTweakLen(): void
```

##### `resetNamespace` <a name="resetNamespace" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetNamespace"></a>

```typescript
public resetNamespace(): void
```

##### `resetTweakSource` <a name="resetTweakSource" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetTweakSource"></a>

```typescript
public resetTweakSource(): void
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isConstruct">isConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isTerraformElement">isTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isTerraformResource">isTerraformResource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.generateConfigForImport">generateConfigForImport</a></code> | Generates CDKTN code for importing a TransformTransformationFpeImportedKey resource upon running "cdktn plan <stack-name>". |

---

##### `isConstruct` <a name="isConstruct" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isConstruct"></a>

```typescript
import { transformTransformationFpeImportedKey } from '@cdktn/provider-vault'

transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isConstruct(x: any)
```

Checks if `x` is a construct.

Use this method instead of `instanceof` to properly detect `Construct`
instances, even when the construct library is symlinked.

Explanation: in JavaScript, multiple copies of the `constructs` library on
disk are seen as independent, completely different libraries. As a
consequence, the class `Construct` in each copy of the `constructs` library
is seen as a different class, and an instance of one class will not test as
`instanceof` the other class. `npm install` will not create installations
like this, but users may manually symlink construct libraries together or
use a monorepo tool: in those cases, multiple copies of the `constructs`
library can be accidentally installed, and `instanceof` will behave
unpredictably. It is safest to avoid using `instanceof`, and using
this type-testing method instead.

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isConstruct.parameter.x"></a>

- *Type:* any

Any object.

---

##### `isTerraformElement` <a name="isTerraformElement" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isTerraformElement"></a>

```typescript
import { transformTransformationFpeImportedKey } from '@cdktn/provider-vault'

transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isTerraformElement(x: any)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isTerraformElement.parameter.x"></a>

- *Type:* any

---

##### `isTerraformResource` <a name="isTerraformResource" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isTerraformResource"></a>

```typescript
import { transformTransformationFpeImportedKey } from '@cdktn/provider-vault'

transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isTerraformResource(x: any)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isTerraformResource.parameter.x"></a>

- *Type:* any

---

##### `generateConfigForImport` <a name="generateConfigForImport" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.generateConfigForImport"></a>

```typescript
import { transformTransformationFpeImportedKey } from '@cdktn/provider-vault'

transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.generateConfigForImport(scope: Construct, importToId: string, importFromId: string, provider?: TerraformProvider)
```

Generates CDKTN code for importing a TransformTransformationFpeImportedKey resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.generateConfigForImport.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.generateConfigForImport.parameter.importToId"></a>

- *Type:* string

The construct id used in the generated config for the TransformTransformationFpeImportedKey to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.generateConfigForImport.parameter.importFromId"></a>

- *Type:* string

The id of the existing TransformTransformationFpeImportedKey that should be imported.

Refer to the {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.generateConfigForImport.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

? Optional instance of the provider where the TransformTransformationFpeImportedKey to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.node">node</a></code> | <code>constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.cdktfStack">cdktfStack</a></code> | <code>cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.friendlyUniqueId">friendlyUniqueId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.terraformMetaArguments">terraformMetaArguments</a></code> | <code>{[ key: string ]: any}</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.terraformResourceType">terraformResourceType</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.terraformGeneratorMetadata">terraformGeneratorMetadata</a></code> | <code>cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.count">count</a></code> | <code>number \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.dependsOn">dependsOn</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.forEach">forEach</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.provisioners">provisioners</a></code> | <code>cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.fpeAlgorithm">fpeAlgorithm</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.allowedRolesInput">allowedRolesInput</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWoInput">ciphertextWoInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWoVersionInput">ciphertextWoVersionInput</a></code> | <code>number</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.deletionAllowedInput">deletionAllowedInput</a></code> | <code>boolean \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.hashFunctionInput">hashFunctionInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.maxTweakLenInput">maxTweakLenInput</a></code> | <code>number</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.mountInput">mountInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.nameInput">nameInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.namespaceInput">namespaceInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.templateInput">templateInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.tweakSourceInput">tweakSourceInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.allowedRoles">allowedRoles</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWo">ciphertextWo</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWoVersion">ciphertextWoVersion</a></code> | <code>number</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.deletionAllowed">deletionAllowed</a></code> | <code>boolean \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.hashFunction">hashFunction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.maxTweakLen">maxTweakLen</a></code> | <code>number</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.mount">mount</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.name">name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.namespace">namespace</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.template">template</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.tweakSource">tweakSource</a></code> | <code>string</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.node"></a>

```typescript
public readonly node: Node;
```

- *Type:* constructs.Node

The tree node.

---

##### `cdktfStack`<sup>Required</sup> <a name="cdktfStack" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.cdktfStack"></a>

```typescript
public readonly cdktfStack: TerraformStack;
```

- *Type:* cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `friendlyUniqueId`<sup>Required</sup> <a name="friendlyUniqueId" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.friendlyUniqueId"></a>

```typescript
public readonly friendlyUniqueId: string;
```

- *Type:* string

---

##### `terraformMetaArguments`<sup>Required</sup> <a name="terraformMetaArguments" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.terraformMetaArguments"></a>

```typescript
public readonly terraformMetaArguments: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

---

##### `terraformResourceType`<sup>Required</sup> <a name="terraformResourceType" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.terraformResourceType"></a>

```typescript
public readonly terraformResourceType: string;
```

- *Type:* string

---

##### `terraformGeneratorMetadata`<sup>Optional</sup> <a name="terraformGeneratorMetadata" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.terraformGeneratorMetadata"></a>

```typescript
public readonly terraformGeneratorMetadata: TerraformProviderGeneratorMetadata;
```

- *Type:* cdktn.TerraformProviderGeneratorMetadata

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.connection"></a>

```typescript
public readonly connection: SSHProvisionerConnection | WinrmProvisionerConnection;
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.count"></a>

```typescript
public readonly count: number | TerraformCount;
```

- *Type:* number | cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.dependsOn"></a>

```typescript
public readonly dependsOn: string[];
```

- *Type:* string[]

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.forEach"></a>

```typescript
public readonly forEach: ITerraformIterator;
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.lifecycle"></a>

```typescript
public readonly lifecycle: TerraformResourceLifecycle;
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.provider"></a>

```typescript
public readonly provider: TerraformProvider;
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.provisioners"></a>

```typescript
public readonly provisioners: (FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner)[];
```

- *Type:* cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner[]

---

##### `fpeAlgorithm`<sup>Required</sup> <a name="fpeAlgorithm" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.fpeAlgorithm"></a>

```typescript
public readonly fpeAlgorithm: string;
```

- *Type:* string

---

##### `allowedRolesInput`<sup>Optional</sup> <a name="allowedRolesInput" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.allowedRolesInput"></a>

```typescript
public readonly allowedRolesInput: string[];
```

- *Type:* string[]

---

##### `ciphertextWoInput`<sup>Optional</sup> <a name="ciphertextWoInput" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWoInput"></a>

```typescript
public readonly ciphertextWoInput: string;
```

- *Type:* string

---

##### `ciphertextWoVersionInput`<sup>Optional</sup> <a name="ciphertextWoVersionInput" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWoVersionInput"></a>

```typescript
public readonly ciphertextWoVersionInput: number;
```

- *Type:* number

---

##### `deletionAllowedInput`<sup>Optional</sup> <a name="deletionAllowedInput" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.deletionAllowedInput"></a>

```typescript
public readonly deletionAllowedInput: boolean | IResolvable;
```

- *Type:* boolean | cdktn.IResolvable

---

##### `hashFunctionInput`<sup>Optional</sup> <a name="hashFunctionInput" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.hashFunctionInput"></a>

```typescript
public readonly hashFunctionInput: string;
```

- *Type:* string

---

##### `maxTweakLenInput`<sup>Optional</sup> <a name="maxTweakLenInput" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.maxTweakLenInput"></a>

```typescript
public readonly maxTweakLenInput: number;
```

- *Type:* number

---

##### `mountInput`<sup>Optional</sup> <a name="mountInput" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.mountInput"></a>

```typescript
public readonly mountInput: string;
```

- *Type:* string

---

##### `nameInput`<sup>Optional</sup> <a name="nameInput" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.nameInput"></a>

```typescript
public readonly nameInput: string;
```

- *Type:* string

---

##### `namespaceInput`<sup>Optional</sup> <a name="namespaceInput" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.namespaceInput"></a>

```typescript
public readonly namespaceInput: string;
```

- *Type:* string

---

##### `templateInput`<sup>Optional</sup> <a name="templateInput" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.templateInput"></a>

```typescript
public readonly templateInput: string;
```

- *Type:* string

---

##### `tweakSourceInput`<sup>Optional</sup> <a name="tweakSourceInput" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.tweakSourceInput"></a>

```typescript
public readonly tweakSourceInput: string;
```

- *Type:* string

---

##### `allowedRoles`<sup>Required</sup> <a name="allowedRoles" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.allowedRoles"></a>

```typescript
public readonly allowedRoles: string[];
```

- *Type:* string[]

---

##### ~~`ciphertextWo`~~<sup>Required</sup> <a name="ciphertextWo" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWo"></a>

- *Deprecated:* Write-only: the provider never returns this value; reading it always yields null by protocol contract. The getter remains for compatibility and will be removed in a future prebuilt-provider major.

```typescript
public readonly ciphertextWo: string;
```

- *Type:* string

---

##### `ciphertextWoVersion`<sup>Required</sup> <a name="ciphertextWoVersion" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWoVersion"></a>

```typescript
public readonly ciphertextWoVersion: number;
```

- *Type:* number

---

##### `deletionAllowed`<sup>Required</sup> <a name="deletionAllowed" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.deletionAllowed"></a>

```typescript
public readonly deletionAllowed: boolean | IResolvable;
```

- *Type:* boolean | cdktn.IResolvable

---

##### `hashFunction`<sup>Required</sup> <a name="hashFunction" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.hashFunction"></a>

```typescript
public readonly hashFunction: string;
```

- *Type:* string

---

##### `maxTweakLen`<sup>Required</sup> <a name="maxTweakLen" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.maxTweakLen"></a>

```typescript
public readonly maxTweakLen: number;
```

- *Type:* number

---

##### `mount`<sup>Required</sup> <a name="mount" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.mount"></a>

```typescript
public readonly mount: string;
```

- *Type:* string

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

---

##### `namespace`<sup>Required</sup> <a name="namespace" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.namespace"></a>

```typescript
public readonly namespace: string;
```

- *Type:* string

---

##### `template`<sup>Required</sup> <a name="template" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.template"></a>

```typescript
public readonly template: string;
```

- *Type:* string

---

##### `tweakSource`<sup>Required</sup> <a name="tweakSource" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.tweakSource"></a>

```typescript
public readonly tweakSource: string;
```

- *Type:* string

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.tfResourceType">tfResourceType</a></code> | <code>string</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.tfResourceType"></a>

```typescript
public readonly tfResourceType: string;
```

- *Type:* string

---

## Structs <a name="Structs" id="Structs"></a>

### TransformTransformationFpeImportedKeyConfig <a name="TransformTransformationFpeImportedKeyConfig" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.Initializer"></a>

```typescript
import { transformTransformationFpeImportedKey } from '@cdktn/provider-vault'

const transformTransformationFpeImportedKeyConfig: transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.count">count</a></code> | <code>number \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.dependsOn">dependsOn</a></code> | <code>cdktn.ITerraformDependable[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.forEach">forEach</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.provisioners">provisioners</a></code> | <code>cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.mount">mount</a></code> | <code>string</code> | Path where the Transform secret backend is mounted. Changing this field replaces this resource. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.name">name</a></code> | <code>string</code> | Name of the transformation to create. Changing this field replaces this resource. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.template">template</a></code> | <code>string</code> | The name of the template to use. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.allowedRoles">allowedRoles</a></code> | <code>string[]</code> | The list of roles allowed to perform this transformation. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.ciphertextWo">ciphertextWo</a></code> | <code>string</code> | A base64-encoded string containing the wrapped ephemeral AES key and the encrypted 256-bit AES key material (write-only). |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.ciphertextWoVersion">ciphertextWoVersion</a></code> | <code>number</code> | Version identifier for `ciphertext_wo`. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.deletionAllowed">deletionAllowed</a></code> | <code>boolean \| cdktn.IResolvable</code> | If true, this transformation can be deleted. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.hashFunction">hashFunction</a></code> | <code>string</code> | The hash function used for the RSA-OAEP step of creating the ciphertext (`SHA1`, `SHA224`, `SHA256`, `SHA384`, `SHA512`). |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.maxTweakLen">maxTweakLen</a></code> | <code>number</code> | The maximum tweak length in bytes (0-32). |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.namespace">namespace</a></code> | <code>string</code> | Target namespace. (requires Enterprise). |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.tweakSource">tweakSource</a></code> | <code>string</code> | The source of the tweak value (`supplied`, `generated` or `internal`). |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.connection"></a>

```typescript
public readonly connection: SSHProvisionerConnection | WinrmProvisionerConnection;
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.count"></a>

```typescript
public readonly count: number | TerraformCount;
```

- *Type:* number | cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.dependsOn"></a>

```typescript
public readonly dependsOn: ITerraformDependable[];
```

- *Type:* cdktn.ITerraformDependable[]

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.forEach"></a>

```typescript
public readonly forEach: ITerraformIterator;
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.lifecycle"></a>

```typescript
public readonly lifecycle: TerraformResourceLifecycle;
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.provider"></a>

```typescript
public readonly provider: TerraformProvider;
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.provisioners"></a>

```typescript
public readonly provisioners: (FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner)[];
```

- *Type:* cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner[]

---

##### `mount`<sup>Required</sup> <a name="mount" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.mount"></a>

```typescript
public readonly mount: string;
```

- *Type:* string

Path where the Transform secret backend is mounted. Changing this field replaces this resource.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#mount | TransformTransformationFpeImportedKey#mount}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

Name of the transformation to create. Changing this field replaces this resource.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#name | TransformTransformationFpeImportedKey#name}

---

##### `template`<sup>Required</sup> <a name="template" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.template"></a>

```typescript
public readonly template: string;
```

- *Type:* string

The name of the template to use.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#template | TransformTransformationFpeImportedKey#template}

---

##### `allowedRoles`<sup>Optional</sup> <a name="allowedRoles" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.allowedRoles"></a>

```typescript
public readonly allowedRoles: string[];
```

- *Type:* string[]

The list of roles allowed to perform this transformation.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#allowed_roles | TransformTransformationFpeImportedKey#allowed_roles}

---

##### `ciphertextWo`<sup>Optional</sup> <a name="ciphertextWo" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.ciphertextWo"></a>

```typescript
public readonly ciphertextWo: string;
```

- *Type:* string

A base64-encoded string containing the wrapped ephemeral AES key and the encrypted 256-bit AES key material (write-only).

Required with `ciphertext_wo_version`. Required to create the transformation, but may be omitted for a transformation adopted with `terraform import`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#ciphertext_wo | TransformTransformationFpeImportedKey#ciphertext_wo}

---

##### `ciphertextWoVersion`<sup>Optional</sup> <a name="ciphertextWoVersion" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.ciphertextWoVersion"></a>

```typescript
public readonly ciphertextWoVersion: number;
```

- *Type:* number

Version identifier for `ciphertext_wo`.

Vault imports ciphertext on create; changing this value replaces the transformation. Removing it does not replace the resource. Required with `ciphertext_wo`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#ciphertext_wo_version | TransformTransformationFpeImportedKey#ciphertext_wo_version}

---

##### `deletionAllowed`<sup>Optional</sup> <a name="deletionAllowed" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.deletionAllowed"></a>

```typescript
public readonly deletionAllowed: boolean | IResolvable;
```

- *Type:* boolean | cdktn.IResolvable

If true, this transformation can be deleted.

Deletion is blocked while this is false, so it must be applied as `true` before the resource can be destroyed. Vault's import endpoint does not accept this parameter, so it is applied in an update immediately after the key is imported.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#deletion_allowed | TransformTransformationFpeImportedKey#deletion_allowed}

---

##### `hashFunction`<sup>Optional</sup> <a name="hashFunction" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.hashFunction"></a>

```typescript
public readonly hashFunction: string;
```

- *Type:* string

The hash function used for the RSA-OAEP step of creating the ciphertext (`SHA1`, `SHA224`, `SHA256`, `SHA384`, `SHA512`).

Vault uses `SHA256` if not set. Vault does not return this value, so it is not verified against the transformation.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#hash_function | TransformTransformationFpeImportedKey#hash_function}

---

##### `maxTweakLen`<sup>Optional</sup> <a name="maxTweakLen" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.maxTweakLen"></a>

```typescript
public readonly maxTweakLen: number;
```

- *Type:* number

The maximum tweak length in bytes (0-32).

If the value is 0, the tweak length can be any value from 0 to 32 bytes. Vault does not allow this field to be changed after creation, so changing it returns an error from Vault. Requires Vault 2.2.0 or later.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#max_tweak_len | TransformTransformationFpeImportedKey#max_tweak_len}

---

##### `namespace`<sup>Optional</sup> <a name="namespace" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.namespace"></a>

```typescript
public readonly namespace: string;
```

- *Type:* string

Target namespace. (requires Enterprise).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#namespace | TransformTransformationFpeImportedKey#namespace}

---

##### `tweakSource`<sup>Optional</sup> <a name="tweakSource" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.tweakSource"></a>

```typescript
public readonly tweakSource: string;
```

- *Type:* string

The source of the tweak value (`supplied`, `generated` or `internal`).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#tweak_source | TransformTransformationFpeImportedKey#tweak_source}

---



