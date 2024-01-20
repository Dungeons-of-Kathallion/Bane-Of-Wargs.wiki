## Introduction

Yaml templates are a feature of the [YAML](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html) language. They allow us to create dictionaries with default values than be re-used while creating new dictionaries, so we don't repeat same code over and over. This is particularly used while creating upgrade-able [weapons items](https://github.com/Dungeons-of-Kathallion/Bane-Of-Wargs/wiki/Creating-Items#weapons). But it can also be used in other cases like map zones or map points.

## Creating & Using Templates

You can create a template by doing this:

```yaml
generic weapon: &generic_weapon:
  display name: "Generic Weapon"
  gold: 8.7
  [...]
```
By doing this, it will create a new key called 'generic weapon', but it will also create a template named 'generic_weapon'. You can after re-use this template by creating a new dictionary key like this:

```yaml
generic weapon upgrade 2:
  << : *generic_weapon
  new attribute: "this is a new attribute"
  [...]
```

Now like this, the 'generic weapon upgrade 2' key will have a key 'new attribute' but it will also inherit the 'generic_weapon' template keys. So the 'generic weapon upgrade 2' dictionary actually looks like this for the parser:

```python
generic_weapon_upgrade_2 = {
  "new attributes": "this is a new attribute",
  "display name": "Generic Weapon",
  "gold": 8.7
}
```