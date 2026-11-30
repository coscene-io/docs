---
sidebar_position: 1
title: RegisterMessageConverterArgs<Src>
---

# RegisterMessageConverterArgs\<Src\>

```typescript
type RegisterMessageConverterArgs<Src> = object;
```

此类型表示传递给 `ExtensionContext.registerMessageConverter` 的参数。

## 类型参数

| 类型参数 |
| -------------- |
| Src            |

## 属性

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

#### 参数

| 参数 | 类型 |
| --- | --- |
| msg | `Src` |
| event | [Immutable](../6-other/2-immutable.md)\<[MessageEvent](../6-other/3-message-event.md)\<Src\>\> |
| globalVariables? | `Readonly<Record<string, ` [VariableValue](../6-other/8-variable-value.md) `>>` |

#### 返回值

`unknown`

---

### panelSettings?

```typescript
optional panelSettings: Record<string, Record<string, unknown>>;
```

可选的面板级自定义设置，按面板类型分组，用于向转换器提供针对特定话题的可配置参数（可在 `event.topicConfig` 中读取）。 