# Backend-Integration-Guide

triton-anchor 采用“前端核心 + 后端插件”架构。硬件后端作为独立 Python 包存在，通过 `entry_points` 被 Triton 自动发现和加载，不需要修改 Triton 或 triton-anchor 源码。

本页整理现有后端文档中的完整接入流程。接口示例和最新实现要求以[自定义硬件后端指南原文](https://github.com/anteloper-c/triton-anchor/blob/main/docs/custom_backend.md)为准。

## 1. 架构总览

```text
@triton.jit 装饰的函数
    │
    ▼  首次调用时触发编译
compiler.py — MyDeviceBackend(BaseBackend)
    │  add_stages() 定义编译管线
    │  TTIR → Linalg → 硬件 IR → .so/.elf
    │
    ▼  编译完成后加载执行
driver.py — MyDeviceDriver(DriverBase)
    │  launcher_cls → MyDeviceLauncher
    │  设备管理接口（target、stream、device）
    │
    ▼  每次 Kernel 调用时
MyDeviceLauncher.__call__()
    └── 加载编译产物并调用硬件运行时 API
```

## 2. 建立独立后端包

现有文档给出的项目结构如下：

```text
triton-mydevice-backend/
├── pyproject.toml
├── CMakeLists.txt
├── csrc/
├── triton_mydevice/
│   ├── __init__.py
│   ├── compiler.py
│   └── driver.py
└── tests/
    └── test_smoke.py
```

- `pyproject.toml`：依赖配置和 entry point 注册。
- `CMakeLists.txt`、`csrc/`：可选的自定义 Dialect、Pass 和 Pybind11 构建。
- `compiler.py`：继承 `BaseBackend`，定义编译管线。
- `driver.py`：继承 `DriverBase`，定义 Launcher 与设备接口。
- `tests/`：后端发现和运行时冒烟测试。

## 3. 注册后端插件

在后端包的 `pyproject.toml` 中注册到 `triton.backends`：

```toml
[project.entry-points."triton.backends"]
my_device = "triton_mydevice"
```

安装后，Triton 会从该分组自动发现后端。

## 4. 导出编译器和驱动

后端包入口需要导出 `compiler_cls` 与 `driver_cls`：

```python
# triton_mydevice/__init__.py
from .compiler import MyDeviceBackend
from .driver import MyDeviceDriver

compiler_cls = MyDeviceBackend
driver_cls = MyDeviceDriver
```

如果后端需要在 `import triton_mydevice` 时立即激活，原文还提供了主动写入 `triton.backends.backends` 并设置当前 Driver 的方式。一般情况下优先使用 entry point 自动发现机制。

## 5. 实现编译器后端

`MyDeviceBackend` 继承 `BaseBackend`。现有指南要求实现或处理以下核心接口：

| 接口 | 作用 |
| --- | --- |
| `supports_target()` | 判断后端是否支持当前 target |
| `parse_options()` | 解析 `@triton.jit` 编译选项 |
| `pack_metadata()` | 将编译元数据传递给 Launcher |
| `load_dialects()` | 注册自定义 MLIR Dialect |
| `add_stages()` | 定义从 TTIR 到最终产物的编译 stages |

最小结构示例：

```python
from triton.backends.compiler import BaseBackend, GPUTarget

class MyDeviceBackend(BaseBackend):
    binary_ext = "so"

    @staticmethod
    def supports_target(target: GPUTarget):
        return target.backend == "my_device"

    def parse_options(self, opts):
        ...

    def pack_metadata(self, metadata):
        ...

    def load_dialects(self, ctx):
        ...

    def add_stages(self, stages, options):
        stages["ttir"] = lambda src, metadata: make_ttir(src, metadata, options)
        stages["linalg"] = lambda src, metadata: make_linalg(src, metadata, options)
        stages["so"] = lambda src, metadata: make_binary(src, metadata)
```

### 编译阶段

每个普通 stage 接收 `(module, metadata)` 并返回下一阶段输入。典型流程为：

1. TTIR 优化：运行 inliner、combine、canonicalizer、CSE、LICM 等 pass。
2. TTIR 到 Linalg：使用 triton-anchor 的 Adapter 或转换 pass。
3. Linalg 到硬件产物：调用硬件编译工具链并生成 `.so`、`.elf` 或其他二进制。

> [!CAUTION]
> 最后一个编译 stage 必须返回 `bytes`，不能返回文件路径。Triton 缓存系统会接管字节流；产物路径等信息可通过 metadata 传给 Launcher。

## 6. 实现运行时驱动

`driver.py` 包含四类组件：

| 组件 | 职责 |
| --- | --- |
| Device Utils | 查询设备属性，通过 `load_binary()` 传递编译产物 |
| Launcher | 解析 JIT 参数并调用硬件运行时 API |
| Device Interface | 提供 Device、Stream、Event 和同步语义 |
| Driver | 设备管理入口，继承 `DriverBase` |

驱动最小结构：

```python
from triton.backends.compiler import GPUTarget
from triton.backends.driver import DriverBase

class MyDeviceUtils:
    @staticmethod
    def load_binary(name, kernel_obj, shared, device):
        return (None, kernel_obj, None, None)

class MyDeviceLauncher:
    def __init__(self, src, metadata):
        self.kernel_name = getattr(metadata, "name", "kernel")
        self.so_path = getattr(metadata, "so_path", "")

    def __call__(self, *args, **kwargs):
        grid_x, grid_y, grid_z = args[0], args[1], args[2]
        kernel_user_args = args[9:]
        # 调用硬件运行时 API

class MyDeviceInterface:
    # 实现 current_device、synchronize、Event、Stream 等接口
    ...

class MyDeviceDriver(DriverBase):
    def __init__(self):
        super().__init__()
        self.utils = MyDeviceUtils()
        self.launcher_cls = MyDeviceLauncher

    @staticmethod
    def is_active():
        return True

    def get_current_target(self):
        return GPUTarget("my_device", 0, 0)

    def get_device_interface(self):
        return MyDeviceInterface
```

实现时还需要根据 Triton 接口补充当前设备、当前 Stream、设备能力和切换设备等方法。

## 7. 测试与验证

现有指南提供的最小冒烟测试检查 target 支持和 Driver 激活状态：

```python
from triton.backends.compiler import GPUTarget
from triton_mydevice.compiler import MyDeviceBackend
from triton_mydevice.driver import MyDeviceDriver

target = GPUTarget("my_device", 0, 32)
assert MyDeviceBackend.supports_target(target)

driver = MyDeviceDriver()
assert driver.is_active()
print(f"current_target: {driver.get_current_target()}")
```

安装后还应验证 entry point 是否被 Triton 发现：

```bash
python3 -c "from triton.backends import backends; print(backends)"
```

## 8. 接入检查清单

### 包与注册

- [ ] 后端以独立 Python 包维护。
- [ ] `pyproject.toml` 已注册 `triton.backends` entry point。
- [ ] 包入口已导出 `compiler_cls` 和 `driver_cls`。
- [ ] 安装后可从 `triton.backends.backends` 中发现。

### 编译器

- [ ] `BaseBackend` 的目标判断、选项解析和元数据接口已实现。
- [ ] `add_stages()` 已覆盖 TTIR、硬件感知 IR 和最终二进制阶段。
- [ ] 自定义 Dialect 在使用前完成注册。
- [ ] 最后一个 stage 返回 `bytes`。

### 运行时

- [ ] Driver 提供 target、device、stream 和 capability 等接口。
- [ ] Launcher 能区分 Triton 框架参数与用户 Kernel 参数。
- [ ] 编译元数据能够传递到 Launcher。
- [ ] Device、Stream、Event 和同步语义满足运行需要。

### 测试

- [ ] 后端发现测试通过。
- [ ] `supports_target()` 测试通过。
- [ ] Driver 激活和当前 target 测试通过。
- [ ] 最小 Kernel 的编译与执行链路通过。

---

**文档维护**

- 权威来源：[docs/custom_backend.md](https://github.com/anteloper-c/triton-anchor/blob/main/docs/custom_backend.md)
- 同步状态：已基于当前 `main` 分支公开内容整理
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
