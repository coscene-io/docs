---
sidebar_position: 1
title: RegisterMessageConverterArgs<Src>
---

# RegisterMessageConverterArgs\<Src\>

```typescript
type RegisterMessageConverterArgs<Src> = object;
```

This type represents the parameters passed to `ExtensionContext.registerMessageConverter`.

## Type Parameters

| Type Parameter |
| -------------- |
| Src            |

## Properties

### fromSchemaName

```typescript
fromSchemaName: string;
```

---

### toSchemaName

```typescript
toSchemaName: string;
```

---

### converter()

```typescript
converter: (msg: Src, event: Immutable<MessageEvent<Src>>, globalVariables?: Readonly<Record<string, VariableValue>>) => unknown;
```

#### Parameters

| Parameter | Type |
| --- | --- |
| msg | `Src` |
| event | [Immutable](../6-other/2-immutable.md)\<[MessageEvent](../6-other/3-message-event.md)\<Src\>\> |
| globalVariables? | `Readonly<Record<string, ` [VariableValue](../6-other/8-variable-value.md) `>>` |

#### Returns

`unknown`

---

### panelSettings?

```typescript
optional panelSettings: Record<string, Record<string, unknown>>;
```

Optional per-panel settings grouped by panel type, exposing configurable per-topic options to the converter via `event.topicConfig`.
