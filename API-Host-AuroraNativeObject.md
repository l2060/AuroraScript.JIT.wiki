# AuroraNativeObject

已移除。可实例化的宿主 Type 派生 [`ScriptObject`](API-Host-ScriptObject)，并由生成代码实现 [`IAuroraNativeInstance`](API-Host-IAuroraNativeInstance)。普通实例方法由生成器放入该 NativeType 独享的冻结原型；不要再创建单独的 NativeMembersPrototype 类型。请使用 [`AuroraNativeTypeAttribute`](API-Host-AuroraNativeTypeAttribute)。

[返回 .NET 宿主 API 参考](API-Host-Reference) · [宿主原生导出](Host-Native-Exports)
