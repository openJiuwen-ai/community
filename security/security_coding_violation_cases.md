# 典型违反安全编码案例

本案例集作为[代码检视 Checklist](code_review_checklist_mechanism.md) 必检项的参考，帮助开发者识别常见的安全编码问题。

## 案例1：未对安全函数返回值进行校验

> 修改前：

进行内存拷贝过程中，未对拷贝函数返回值进行校验，导致拷贝失败时无法捕获失败信息。

```c
(void) memcpy_s(output_addr, output->size, input_addr, input->size);
```

> 修改后：

```c
if (memcpy_s(output_addr, output->size, input_addr, input->size) != EOK) {
    ...
}
```

## 案例2：未对指针是否为空进行校验

> 修改前：

`primitive`由外部传入，使用指针`primitive`前，未对指针是否为空进行校验，若指针为空，则调用`name()`成员函数时会产生空指针引用导致程序挂死。

```c++
AbstractBasePtr InferImplPad(const AnalysisEnginePtr &, const PrimitivePtr &primitive,
                             const AbstractBasePtrList &args_spec_list) {
  const std::string op_name = primitive->name();  // 未对primitive指针进行校验
  ...
}
```

> 修改后：

```c++
AbstractBasePtr InferImplPad(const AnalysisEnginePtr &, const PrimitivePtr &primitive,
                             const AbstractBasePtrList &args_spec_list) {
  if (primitive == nullptr) {
    // 返回错误或抛出异常
    ...
  }
  const std::string op_name = primitive->name();  // 校验指针是否为空后再使用该指针
  ...
}
```

## 案例3：未对外部输入进行校验

> 修改前：

外部传入的参数未做合法性校验即用于拼接文件路径，存在路径穿越风险。

```python
def read_user_file(file_name):
    path = os.path.join(BASE_DIR, file_name)
    with open(path, "r", encoding="utf-8") as f:
        return f.read()
```

> 修改后：

```python
def read_user_file(file_name):
    path = os.path.realpath(os.path.join(BASE_DIR, file_name))
    if not path.startswith(os.path.realpath(BASE_DIR) + os.sep):
        raise ValueError("invalid file path")
    with open(path, "r", encoding="utf-8") as f:
        return f.read()
```

## 案例4：异常被宽泛捕获并静默忽略

> 修改前：

使用裸 `except` 捕获所有异常且未记录日志，掩盖了潜在的安全问题。

```python
try:
    result = parse_request(payload)
except:
    result = None
```

> 修改后：

```python
try:
    result = parse_request(payload)
except (ValueError, KeyError) as exc:
    logger.warning("invalid request payload: %s", exc)
    return None
```

更多编码要求参见 [Python 安全编码规范](coding_guild_python_zh_cn.md) 与 [C++ 安全编码规范](coding_guild_cpp_zh_cn.md)。
