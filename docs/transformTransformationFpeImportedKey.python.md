# `transformTransformationFpeImportedKey` Submodule <a name="`transformTransformationFpeImportedKey` Submodule" id="@cdktn/provider-vault.transformTransformationFpeImportedKey"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### TransformTransformationFpeImportedKey <a name="TransformTransformationFpeImportedKey" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable, cdktn.ITerraformResource, cdktn.ITerraformDependable, cdktn.ITerraformAddressable, cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key | vault_transform_transformation_fpe_imported_key}.

#### Initializers <a name="Initializers" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer"></a>

```python
from cdktn_provider_vault import transform_transformation_fpe_imported_key

transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey(
  scope: Construct,
  id: str,
  connection: SSHProvisionerConnection | WinrmProvisionerConnection = None,
  count: typing.Union[int, float] | TerraformCount = None,
  depends_on: typing.List[ITerraformDependable] = None,
  for_each: ITerraformIterator = None,
  lifecycle: TerraformResourceLifecycle = None,
  provider: TerraformProvider = None,
  provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner] = None,
  mount: str,
  name: str,
  template: str,
  allowed_roles: typing.List[str] = None,
  ciphertext_wo: str = None,
  ciphertext_wo_version: typing.Union[int, float] = None,
  deletion_allowed: bool | IResolvable = None,
  hash_function: str = None,
  max_tweak_len: typing.Union[int, float] = None,
  namespace: str = None,
  tweak_source: str = None
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.scope">scope</a></code> | <code>constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.id">id</a></code> | <code>str</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.dependsOn">depends_on</a></code> | <code>typing.List[cdktn.ITerraformDependable]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.mount">mount</a></code> | <code>str</code> | Path where the Transform secret backend is mounted. Changing this field replaces this resource. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.name">name</a></code> | <code>str</code> | Name of the transformation to create. Changing this field replaces this resource. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.template">template</a></code> | <code>str</code> | The name of the template to use. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.allowedRoles">allowed_roles</a></code> | <code>typing.List[str]</code> | The list of roles allowed to perform this transformation. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.ciphertextWo">ciphertext_wo</a></code> | <code>str</code> | A base64-encoded string containing the wrapped ephemeral AES key and the encrypted 256-bit AES key material (write-only). |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.ciphertextWoVersion">ciphertext_wo_version</a></code> | <code>typing.Union[int, float]</code> | Version identifier for `ciphertext_wo`. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.deletionAllowed">deletion_allowed</a></code> | <code>bool \| cdktn.IResolvable</code> | If true, this transformation can be deleted. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.hashFunction">hash_function</a></code> | <code>str</code> | The hash function used for the RSA-OAEP step of creating the ciphertext (`SHA1`, `SHA224`, `SHA256`, `SHA384`, `SHA512`). |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.maxTweakLen">max_tweak_len</a></code> | <code>typing.Union[int, float]</code> | The maximum tweak length in bytes (0-32). |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.namespace">namespace</a></code> | <code>str</code> | Target namespace. (requires Enterprise). |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.tweakSource">tweak_source</a></code> | <code>str</code> | The source of the tweak value (`supplied`, `generated` or `internal`). |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.id"></a>

- *Type:* str

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.connection"></a>

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.count"></a>

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.dependsOn"></a>

- *Type:* typing.List[cdktn.ITerraformDependable]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.forEach"></a>

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.lifecycle"></a>

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.provisioners"></a>

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `mount`<sup>Required</sup> <a name="mount" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.mount"></a>

- *Type:* str

Path where the Transform secret backend is mounted. Changing this field replaces this resource.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#mount | TransformTransformationFpeImportedKey#mount}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.name"></a>

- *Type:* str

Name of the transformation to create. Changing this field replaces this resource.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#name | TransformTransformationFpeImportedKey#name}

---

##### `template`<sup>Required</sup> <a name="template" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.template"></a>

- *Type:* str

The name of the template to use.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#template | TransformTransformationFpeImportedKey#template}

---

##### `allowed_roles`<sup>Optional</sup> <a name="allowed_roles" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.allowedRoles"></a>

- *Type:* typing.List[str]

The list of roles allowed to perform this transformation.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#allowed_roles | TransformTransformationFpeImportedKey#allowed_roles}

---

##### `ciphertext_wo`<sup>Optional</sup> <a name="ciphertext_wo" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.ciphertextWo"></a>

- *Type:* str

A base64-encoded string containing the wrapped ephemeral AES key and the encrypted 256-bit AES key material (write-only).

Required with `ciphertext_wo_version`. Required to create the transformation, but may be omitted for a transformation adopted with `terraform import`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#ciphertext_wo | TransformTransformationFpeImportedKey#ciphertext_wo}

---

##### `ciphertext_wo_version`<sup>Optional</sup> <a name="ciphertext_wo_version" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.ciphertextWoVersion"></a>

- *Type:* typing.Union[int, float]

Version identifier for `ciphertext_wo`.

Vault imports ciphertext on create; changing this value replaces the transformation. Removing it does not replace the resource. Required with `ciphertext_wo`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#ciphertext_wo_version | TransformTransformationFpeImportedKey#ciphertext_wo_version}

---

##### `deletion_allowed`<sup>Optional</sup> <a name="deletion_allowed" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.deletionAllowed"></a>

- *Type:* bool | cdktn.IResolvable

If true, this transformation can be deleted.

Deletion is blocked while this is false, so it must be applied as `true` before the resource can be destroyed. Vault's import endpoint does not accept this parameter, so it is applied in an update immediately after the key is imported.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#deletion_allowed | TransformTransformationFpeImportedKey#deletion_allowed}

---

##### `hash_function`<sup>Optional</sup> <a name="hash_function" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.hashFunction"></a>

- *Type:* str

The hash function used for the RSA-OAEP step of creating the ciphertext (`SHA1`, `SHA224`, `SHA256`, `SHA384`, `SHA512`).

Vault uses `SHA256` if not set. Vault does not return this value, so it is not verified against the transformation.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#hash_function | TransformTransformationFpeImportedKey#hash_function}

---

##### `max_tweak_len`<sup>Optional</sup> <a name="max_tweak_len" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.maxTweakLen"></a>

- *Type:* typing.Union[int, float]

The maximum tweak length in bytes (0-32).

If the value is 0, the tweak length can be any value from 0 to 32 bytes. Vault does not allow this field to be changed after creation, so changing it returns an error from Vault. Requires Vault 2.2.0 or later.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#max_tweak_len | TransformTransformationFpeImportedKey#max_tweak_len}

---

##### `namespace`<sup>Optional</sup> <a name="namespace" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.namespace"></a>

- *Type:* str

Target namespace. (requires Enterprise).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#namespace | TransformTransformationFpeImportedKey#namespace}

---

##### `tweak_source`<sup>Optional</sup> <a name="tweak_source" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.Initializer.parameter.tweakSource"></a>

- *Type:* str

The source of the tweak value (`supplied`, `generated` or `internal`).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#tweak_source | TransformTransformationFpeImportedKey#tweak_source}

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toString">to_string</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addOverride">add_override</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.overrideLogicalId">override_logical_id</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetOverrideLogicalId">reset_override_logical_id</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toHclTerraform">to_hcl_terraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toMetadata">to_metadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toTerraform">to_terraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addDependsOn">add_depends_on</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addMoveTarget">add_move_target</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.hasResourceMove">has_resource_move</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.importFrom">import_from</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.instanceFqn">instance_fqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveFromId">move_from_id</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveTo">move_to</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveToId">move_to_id</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetAllowedRoles">reset_allowed_roles</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetCiphertextWo">reset_ciphertext_wo</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetCiphertextWoVersion">reset_ciphertext_wo_version</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetDeletionAllowed">reset_deletion_allowed</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetHashFunction">reset_hash_function</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetMaxTweakLen">reset_max_tweak_len</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetNamespace">reset_namespace</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetTweakSource">reset_tweak_source</a></code> | *No description.* |

---

##### `to_string` <a name="to_string" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toString"></a>

```python
def to_string() -> str
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.with"></a>

```python
def with(
  mixins: *IMixin
) -> IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.with.parameter.mixins"></a>

- *Type:* *constructs.IMixin

The mixins to apply.

---

##### `add_override` <a name="add_override" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addOverride"></a>

```python
def add_override(
  path: str,
  value: typing.Any
) -> None
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addOverride.parameter.path"></a>

- *Type:* str

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addOverride.parameter.value"></a>

- *Type:* typing.Any

---

##### `override_logical_id` <a name="override_logical_id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.overrideLogicalId"></a>

```python
def override_logical_id(
  new_logical_id: str
) -> None
```

Overrides the auto-generated logical ID with a specific ID.

###### `new_logical_id`<sup>Required</sup> <a name="new_logical_id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* str

The new logical ID to use for this stack element.

---

##### `reset_override_logical_id` <a name="reset_override_logical_id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetOverrideLogicalId"></a>

```python
def reset_override_logical_id() -> None
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `to_hcl_terraform` <a name="to_hcl_terraform" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toHclTerraform"></a>

```python
def to_hcl_terraform() -> typing.Any
```

##### `to_metadata` <a name="to_metadata" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toMetadata"></a>

```python
def to_metadata() -> typing.Any
```

##### `to_terraform` <a name="to_terraform" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.toTerraform"></a>

```python
def to_terraform() -> typing.Any
```

Adds this resource to the terraform JSON output.

##### `add_depends_on` <a name="add_depends_on" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addDependsOn"></a>

```python
def add_depends_on(
  dependency: ITerraformDependable
) -> None
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addDependsOn.parameter.dependency"></a>

- *Type:* cdktn.ITerraformDependable

---

##### `add_move_target` <a name="add_move_target" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addMoveTarget"></a>

```python
def add_move_target(
  move_target: str
) -> None
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `move_target`<sup>Required</sup> <a name="move_target" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.addMoveTarget.parameter.moveTarget"></a>

- *Type:* str

The string move target that will correspond to this resource.

---

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `has_resource_move` <a name="has_resource_move" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.hasResourceMove"></a>

```python
def has_resource_move() -> TerraformResourceMoveByTarget | TerraformResourceMoveById
```

##### `import_from` <a name="import_from" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.importFrom"></a>

```python
def import_from(
  id: str,
  provider: TerraformProvider = None
) -> None
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.importFrom.parameter.id"></a>

- *Type:* str

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.importFrom.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `instance_fqn` <a name="instance_fqn" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.instanceFqn"></a>

```python
def instance_fqn(
  key: str | typing.Union[int, float]
) -> str
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.instanceFqn.parameter.key"></a>

- *Type:* str | typing.Union[int, float]

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `move_from_id` <a name="move_from_id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveFromId"></a>

```python
def move_from_id(
  id: str
) -> None
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveFromId.parameter.id"></a>

- *Type:* str

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `move_to` <a name="move_to" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveTo"></a>

```python
def move_to(
  move_target: str,
  index: str | typing.Union[int, float] = None
) -> None
```

Moves this resource to the target resource given by moveTarget.

###### `move_target`<sup>Required</sup> <a name="move_target" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveTo.parameter.moveTarget"></a>

- *Type:* str

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveTo.parameter.index"></a>

- *Type:* str | typing.Union[int, float]

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `move_to_id` <a name="move_to_id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveToId"></a>

```python
def move_to_id(
  id: str
) -> None
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.moveToId.parameter.id"></a>

- *Type:* str

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `reset_allowed_roles` <a name="reset_allowed_roles" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetAllowedRoles"></a>

```python
def reset_allowed_roles() -> None
```

##### `reset_ciphertext_wo` <a name="reset_ciphertext_wo" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetCiphertextWo"></a>

```python
def reset_ciphertext_wo() -> None
```

##### `reset_ciphertext_wo_version` <a name="reset_ciphertext_wo_version" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetCiphertextWoVersion"></a>

```python
def reset_ciphertext_wo_version() -> None
```

##### `reset_deletion_allowed` <a name="reset_deletion_allowed" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetDeletionAllowed"></a>

```python
def reset_deletion_allowed() -> None
```

##### `reset_hash_function` <a name="reset_hash_function" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetHashFunction"></a>

```python
def reset_hash_function() -> None
```

##### `reset_max_tweak_len` <a name="reset_max_tweak_len" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetMaxTweakLen"></a>

```python
def reset_max_tweak_len() -> None
```

##### `reset_namespace` <a name="reset_namespace" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetNamespace"></a>

```python
def reset_namespace() -> None
```

##### `reset_tweak_source` <a name="reset_tweak_source" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.resetTweakSource"></a>

```python
def reset_tweak_source() -> None
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isConstruct">is_construct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isTerraformElement">is_terraform_element</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isTerraformResource">is_terraform_resource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.generateConfigForImport">generate_config_for_import</a></code> | Generates CDKTN code for importing a TransformTransformationFpeImportedKey resource upon running "cdktn plan <stack-name>". |

---

##### `is_construct` <a name="is_construct" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isConstruct"></a>

```python
from cdktn_provider_vault import transform_transformation_fpe_imported_key

transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.is_construct(
  x: typing.Any
)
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

- *Type:* typing.Any

Any object.

---

##### `is_terraform_element` <a name="is_terraform_element" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isTerraformElement"></a>

```python
from cdktn_provider_vault import transform_transformation_fpe_imported_key

transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.is_terraform_element(
  x: typing.Any
)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isTerraformElement.parameter.x"></a>

- *Type:* typing.Any

---

##### `is_terraform_resource` <a name="is_terraform_resource" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isTerraformResource"></a>

```python
from cdktn_provider_vault import transform_transformation_fpe_imported_key

transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.is_terraform_resource(
  x: typing.Any
)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.isTerraformResource.parameter.x"></a>

- *Type:* typing.Any

---

##### `generate_config_for_import` <a name="generate_config_for_import" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.generateConfigForImport"></a>

```python
from cdktn_provider_vault import transform_transformation_fpe_imported_key

transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.generate_config_for_import(
  scope: Construct,
  import_to_id: str,
  import_from_id: str,
  provider: TerraformProvider = None
)
```

Generates CDKTN code for importing a TransformTransformationFpeImportedKey resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.generateConfigForImport.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

###### `import_to_id`<sup>Required</sup> <a name="import_to_id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.generateConfigForImport.parameter.importToId"></a>

- *Type:* str

The construct id used in the generated config for the TransformTransformationFpeImportedKey to import.

---

###### `import_from_id`<sup>Required</sup> <a name="import_from_id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.generateConfigForImport.parameter.importFromId"></a>

- *Type:* str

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
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.cdktfStack">cdktf_stack</a></code> | <code>cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.friendlyUniqueId">friendly_unique_id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.terraformMetaArguments">terraform_meta_arguments</a></code> | <code>typing.Mapping[typing.Any]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.terraformResourceType">terraform_resource_type</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.terraformGeneratorMetadata">terraform_generator_metadata</a></code> | <code>cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.dependsOn">depends_on</a></code> | <code>typing.List[str]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.fpeAlgorithm">fpe_algorithm</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.allowedRolesInput">allowed_roles_input</a></code> | <code>typing.List[str]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWoInput">ciphertext_wo_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWoVersionInput">ciphertext_wo_version_input</a></code> | <code>typing.Union[int, float]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.deletionAllowedInput">deletion_allowed_input</a></code> | <code>bool \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.hashFunctionInput">hash_function_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.maxTweakLenInput">max_tweak_len_input</a></code> | <code>typing.Union[int, float]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.mountInput">mount_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.nameInput">name_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.namespaceInput">namespace_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.templateInput">template_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.tweakSourceInput">tweak_source_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.allowedRoles">allowed_roles</a></code> | <code>typing.List[str]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWo">ciphertext_wo</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWoVersion">ciphertext_wo_version</a></code> | <code>typing.Union[int, float]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.deletionAllowed">deletion_allowed</a></code> | <code>bool \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.hashFunction">hash_function</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.maxTweakLen">max_tweak_len</a></code> | <code>typing.Union[int, float]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.mount">mount</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.name">name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.namespace">namespace</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.template">template</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.tweakSource">tweak_source</a></code> | <code>str</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.node"></a>

```python
node: Node
```

- *Type:* constructs.Node

The tree node.

---

##### `cdktf_stack`<sup>Required</sup> <a name="cdktf_stack" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.cdktfStack"></a>

```python
cdktf_stack: TerraformStack
```

- *Type:* cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `friendly_unique_id`<sup>Required</sup> <a name="friendly_unique_id" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.friendlyUniqueId"></a>

```python
friendly_unique_id: str
```

- *Type:* str

---

##### `terraform_meta_arguments`<sup>Required</sup> <a name="terraform_meta_arguments" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.terraformMetaArguments"></a>

```python
terraform_meta_arguments: typing.Mapping[typing.Any]
```

- *Type:* typing.Mapping[typing.Any]

---

##### `terraform_resource_type`<sup>Required</sup> <a name="terraform_resource_type" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.terraformResourceType"></a>

```python
terraform_resource_type: str
```

- *Type:* str

---

##### `terraform_generator_metadata`<sup>Optional</sup> <a name="terraform_generator_metadata" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.terraformGeneratorMetadata"></a>

```python
terraform_generator_metadata: TerraformProviderGeneratorMetadata
```

- *Type:* cdktn.TerraformProviderGeneratorMetadata

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.connection"></a>

```python
connection: SSHProvisionerConnection | WinrmProvisionerConnection
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.count"></a>

```python
count: typing.Union[int, float] | TerraformCount
```

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.dependsOn"></a>

```python
depends_on: typing.List[str]
```

- *Type:* typing.List[str]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.forEach"></a>

```python
for_each: ITerraformIterator
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.lifecycle"></a>

```python
lifecycle: TerraformResourceLifecycle
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.provider"></a>

```python
provider: TerraformProvider
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.provisioners"></a>

```python
provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner]
```

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `fpe_algorithm`<sup>Required</sup> <a name="fpe_algorithm" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.fpeAlgorithm"></a>

```python
fpe_algorithm: str
```

- *Type:* str

---

##### `allowed_roles_input`<sup>Optional</sup> <a name="allowed_roles_input" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.allowedRolesInput"></a>

```python
allowed_roles_input: typing.List[str]
```

- *Type:* typing.List[str]

---

##### `ciphertext_wo_input`<sup>Optional</sup> <a name="ciphertext_wo_input" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWoInput"></a>

```python
ciphertext_wo_input: str
```

- *Type:* str

---

##### `ciphertext_wo_version_input`<sup>Optional</sup> <a name="ciphertext_wo_version_input" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWoVersionInput"></a>

```python
ciphertext_wo_version_input: typing.Union[int, float]
```

- *Type:* typing.Union[int, float]

---

##### `deletion_allowed_input`<sup>Optional</sup> <a name="deletion_allowed_input" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.deletionAllowedInput"></a>

```python
deletion_allowed_input: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

---

##### `hash_function_input`<sup>Optional</sup> <a name="hash_function_input" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.hashFunctionInput"></a>

```python
hash_function_input: str
```

- *Type:* str

---

##### `max_tweak_len_input`<sup>Optional</sup> <a name="max_tweak_len_input" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.maxTweakLenInput"></a>

```python
max_tweak_len_input: typing.Union[int, float]
```

- *Type:* typing.Union[int, float]

---

##### `mount_input`<sup>Optional</sup> <a name="mount_input" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.mountInput"></a>

```python
mount_input: str
```

- *Type:* str

---

##### `name_input`<sup>Optional</sup> <a name="name_input" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.nameInput"></a>

```python
name_input: str
```

- *Type:* str

---

##### `namespace_input`<sup>Optional</sup> <a name="namespace_input" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.namespaceInput"></a>

```python
namespace_input: str
```

- *Type:* str

---

##### `template_input`<sup>Optional</sup> <a name="template_input" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.templateInput"></a>

```python
template_input: str
```

- *Type:* str

---

##### `tweak_source_input`<sup>Optional</sup> <a name="tweak_source_input" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.tweakSourceInput"></a>

```python
tweak_source_input: str
```

- *Type:* str

---

##### `allowed_roles`<sup>Required</sup> <a name="allowed_roles" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.allowedRoles"></a>

```python
allowed_roles: typing.List[str]
```

- *Type:* typing.List[str]

---

##### ~~`ciphertext_wo`~~<sup>Required</sup> <a name="ciphertext_wo" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWo"></a>

- *Deprecated:* Write-only: the provider never returns this value; reading it always yields null by protocol contract. The getter remains for compatibility and will be removed in a future prebuilt-provider major.

```python
ciphertext_wo: str
```

- *Type:* str

---

##### `ciphertext_wo_version`<sup>Required</sup> <a name="ciphertext_wo_version" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.ciphertextWoVersion"></a>

```python
ciphertext_wo_version: typing.Union[int, float]
```

- *Type:* typing.Union[int, float]

---

##### `deletion_allowed`<sup>Required</sup> <a name="deletion_allowed" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.deletionAllowed"></a>

```python
deletion_allowed: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

---

##### `hash_function`<sup>Required</sup> <a name="hash_function" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.hashFunction"></a>

```python
hash_function: str
```

- *Type:* str

---

##### `max_tweak_len`<sup>Required</sup> <a name="max_tweak_len" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.maxTweakLen"></a>

```python
max_tweak_len: typing.Union[int, float]
```

- *Type:* typing.Union[int, float]

---

##### `mount`<sup>Required</sup> <a name="mount" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.mount"></a>

```python
mount: str
```

- *Type:* str

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.name"></a>

```python
name: str
```

- *Type:* str

---

##### `namespace`<sup>Required</sup> <a name="namespace" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.namespace"></a>

```python
namespace: str
```

- *Type:* str

---

##### `template`<sup>Required</sup> <a name="template" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.template"></a>

```python
template: str
```

- *Type:* str

---

##### `tweak_source`<sup>Required</sup> <a name="tweak_source" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.tweakSource"></a>

```python
tweak_source: str
```

- *Type:* str

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.tfResourceType">tfResourceType</a></code> | <code>str</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKey.property.tfResourceType"></a>

```python
tfResourceType: str
```

- *Type:* str

---

## Structs <a name="Structs" id="Structs"></a>

### TransformTransformationFpeImportedKeyConfig <a name="TransformTransformationFpeImportedKeyConfig" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.Initializer"></a>

```python
from cdktn_provider_vault import transform_transformation_fpe_imported_key

transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig(
  connection: SSHProvisionerConnection | WinrmProvisionerConnection = None,
  count: typing.Union[int, float] | TerraformCount = None,
  depends_on: typing.List[ITerraformDependable] = None,
  for_each: ITerraformIterator = None,
  lifecycle: TerraformResourceLifecycle = None,
  provider: TerraformProvider = None,
  provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner] = None,
  mount: str,
  name: str,
  template: str,
  allowed_roles: typing.List[str] = None,
  ciphertext_wo: str = None,
  ciphertext_wo_version: typing.Union[int, float] = None,
  deletion_allowed: bool | IResolvable = None,
  hash_function: str = None,
  max_tweak_len: typing.Union[int, float] = None,
  namespace: str = None,
  tweak_source: str = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.dependsOn">depends_on</a></code> | <code>typing.List[cdktn.ITerraformDependable]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.mount">mount</a></code> | <code>str</code> | Path where the Transform secret backend is mounted. Changing this field replaces this resource. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.name">name</a></code> | <code>str</code> | Name of the transformation to create. Changing this field replaces this resource. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.template">template</a></code> | <code>str</code> | The name of the template to use. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.allowedRoles">allowed_roles</a></code> | <code>typing.List[str]</code> | The list of roles allowed to perform this transformation. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.ciphertextWo">ciphertext_wo</a></code> | <code>str</code> | A base64-encoded string containing the wrapped ephemeral AES key and the encrypted 256-bit AES key material (write-only). |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.ciphertextWoVersion">ciphertext_wo_version</a></code> | <code>typing.Union[int, float]</code> | Version identifier for `ciphertext_wo`. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.deletionAllowed">deletion_allowed</a></code> | <code>bool \| cdktn.IResolvable</code> | If true, this transformation can be deleted. |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.hashFunction">hash_function</a></code> | <code>str</code> | The hash function used for the RSA-OAEP step of creating the ciphertext (`SHA1`, `SHA224`, `SHA256`, `SHA384`, `SHA512`). |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.maxTweakLen">max_tweak_len</a></code> | <code>typing.Union[int, float]</code> | The maximum tweak length in bytes (0-32). |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.namespace">namespace</a></code> | <code>str</code> | Target namespace. (requires Enterprise). |
| <code><a href="#@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.tweakSource">tweak_source</a></code> | <code>str</code> | The source of the tweak value (`supplied`, `generated` or `internal`). |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.connection"></a>

```python
connection: SSHProvisionerConnection | WinrmProvisionerConnection
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.count"></a>

```python
count: typing.Union[int, float] | TerraformCount
```

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.dependsOn"></a>

```python
depends_on: typing.List[ITerraformDependable]
```

- *Type:* typing.List[cdktn.ITerraformDependable]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.forEach"></a>

```python
for_each: ITerraformIterator
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.lifecycle"></a>

```python
lifecycle: TerraformResourceLifecycle
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.provider"></a>

```python
provider: TerraformProvider
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.provisioners"></a>

```python
provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner]
```

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `mount`<sup>Required</sup> <a name="mount" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.mount"></a>

```python
mount: str
```

- *Type:* str

Path where the Transform secret backend is mounted. Changing this field replaces this resource.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#mount | TransformTransformationFpeImportedKey#mount}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.name"></a>

```python
name: str
```

- *Type:* str

Name of the transformation to create. Changing this field replaces this resource.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#name | TransformTransformationFpeImportedKey#name}

---

##### `template`<sup>Required</sup> <a name="template" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.template"></a>

```python
template: str
```

- *Type:* str

The name of the template to use.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#template | TransformTransformationFpeImportedKey#template}

---

##### `allowed_roles`<sup>Optional</sup> <a name="allowed_roles" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.allowedRoles"></a>

```python
allowed_roles: typing.List[str]
```

- *Type:* typing.List[str]

The list of roles allowed to perform this transformation.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#allowed_roles | TransformTransformationFpeImportedKey#allowed_roles}

---

##### `ciphertext_wo`<sup>Optional</sup> <a name="ciphertext_wo" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.ciphertextWo"></a>

```python
ciphertext_wo: str
```

- *Type:* str

A base64-encoded string containing the wrapped ephemeral AES key and the encrypted 256-bit AES key material (write-only).

Required with `ciphertext_wo_version`. Required to create the transformation, but may be omitted for a transformation adopted with `terraform import`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#ciphertext_wo | TransformTransformationFpeImportedKey#ciphertext_wo}

---

##### `ciphertext_wo_version`<sup>Optional</sup> <a name="ciphertext_wo_version" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.ciphertextWoVersion"></a>

```python
ciphertext_wo_version: typing.Union[int, float]
```

- *Type:* typing.Union[int, float]

Version identifier for `ciphertext_wo`.

Vault imports ciphertext on create; changing this value replaces the transformation. Removing it does not replace the resource. Required with `ciphertext_wo`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#ciphertext_wo_version | TransformTransformationFpeImportedKey#ciphertext_wo_version}

---

##### `deletion_allowed`<sup>Optional</sup> <a name="deletion_allowed" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.deletionAllowed"></a>

```python
deletion_allowed: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

If true, this transformation can be deleted.

Deletion is blocked while this is false, so it must be applied as `true` before the resource can be destroyed. Vault's import endpoint does not accept this parameter, so it is applied in an update immediately after the key is imported.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#deletion_allowed | TransformTransformationFpeImportedKey#deletion_allowed}

---

##### `hash_function`<sup>Optional</sup> <a name="hash_function" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.hashFunction"></a>

```python
hash_function: str
```

- *Type:* str

The hash function used for the RSA-OAEP step of creating the ciphertext (`SHA1`, `SHA224`, `SHA256`, `SHA384`, `SHA512`).

Vault uses `SHA256` if not set. Vault does not return this value, so it is not verified against the transformation.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#hash_function | TransformTransformationFpeImportedKey#hash_function}

---

##### `max_tweak_len`<sup>Optional</sup> <a name="max_tweak_len" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.maxTweakLen"></a>

```python
max_tweak_len: typing.Union[int, float]
```

- *Type:* typing.Union[int, float]

The maximum tweak length in bytes (0-32).

If the value is 0, the tweak length can be any value from 0 to 32 bytes. Vault does not allow this field to be changed after creation, so changing it returns an error from Vault. Requires Vault 2.2.0 or later.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#max_tweak_len | TransformTransformationFpeImportedKey#max_tweak_len}

---

##### `namespace`<sup>Optional</sup> <a name="namespace" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.namespace"></a>

```python
namespace: str
```

- *Type:* str

Target namespace. (requires Enterprise).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#namespace | TransformTransformationFpeImportedKey#namespace}

---

##### `tweak_source`<sup>Optional</sup> <a name="tweak_source" id="@cdktn/provider-vault.transformTransformationFpeImportedKey.TransformTransformationFpeImportedKeyConfig.property.tweakSource"></a>

```python
tweak_source: str
```

- *Type:* str

The source of the tweak value (`supplied`, `generated` or `internal`).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/vault/5.14.0/docs/resources/transform_transformation_fpe_imported_key#tweak_source | TransformTransformationFpeImportedKey#tweak_source}

---



