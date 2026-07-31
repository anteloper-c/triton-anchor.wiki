# 后端接入全流程

> [!NOTE]
> triton-anchor 采用“前端核心 + 后端插件”架构。硬件后端应作为独立 Python 包存在，通过 `entry_points` 自动发现，无需修改 Triton 或 triton-anchor 源码。

## 接入总览

```text
@triton.jit kernel
       │
       ▼
MyDeviceBackend(BaseBackend)
       │  TTIR → AnchorIR → 硬件 IR → bytes
       ▼
MyDeviceDriver(DriverBase)
       │  设备、stream、launcher、runtime
       ▼
目标芯片执行
```

## 1. 建立独立后端包

推荐最小结构：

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

后端独立发布可以隔离 C++ ABI、硬件 SDK 和运行时依赖，也便于独立测试和版本管理。

## 2. 注册插件

在 `pyproject.toml` 中注册到 `triton.backends`：

```toml
[project.entry-points."triton.backends"]
my_device = "triton_mydevice"
```

安装后验证：

```bash
python3 -c "from triton.backends import backends; print(backends)"
```

## 3. 导出核心类型

```python
# triton_mydevice/__init__.py
from .compiler import MyDeviceBackend
from .driver import MyDeviceDriver

compiler_cls = MyDeviceBackend
driver_cls = MyDeviceDriver
```

`compiler_cls` 和 `driver_cls` 是 Triton 发现机制读取的模块级接口。

## 4. 声明硬件能力和 AnchorIR 轨道

后端需要根据自身架构选择计算范式与输出轨道：

| 典型硬件 | 推荐轨道 | 说明 |
| --- | --- | --- |
| Tensor Processor / NPU | Linalg | 面向张量计算原语和专用存储层次 |
| RISC-V Matrix 扩展 | Linalg | 面向矩阵扩展及后续硬件 lowering |
| SIMT/GPGPU | TritonGPU | 面向 thread/warp/shared-memory 模型 |

正式选择前应核对[AnchorIR 规范](AnchorIR-Specification)与[兼容性矩阵](Compatibility-Matrix)。

## 5. 实现编译器后端

`MyDeviceBackend` 继承 `BaseBackend`，至少需要处理：

- `supports_target()`：识别目标。
- `parse_options()`：解析编译选项。
- `pack_metadata()`：向 Launcher 传递元数据。
- `load_dialects()`：加载自定义 MLIR Dialect。
- `add_stages()`：注册从 TTIR 到最终二进制的编译阶段。

典型 stage 链路：

```python
def add_stages(self, stages, options):
    stages["ttir"] = lambda src, metadata: make_ttir(src, metadata, options)
    stages["linalg"] = lambda src, metadata: make_linalg(src, metadata, options)
    stages["so"] = lambda src, metadata: make_binary(src, metadata)
```

> [!CAUTION]
> 最后一个编译 stage 必须返回 `bytes`，不能只返回文件路径。Triton 的缓存系统会接管字节流并写入缓存。

## 6. 实现运行时驱动

`driver.py` 中的四个职责应清晰分离：

| 组件 | 主要职责 |
| --- | --- |
| Device Utils | 查询属性、加载编译产物 |
| Launcher | 解析 JIT 参数并调用硬件运行时 |
| Device Interface | 提供 device/stream/event 等抽象 |
| Driver | 选择目标设备并暴露 Triton 所需入口 |

重点核对：

- Launcher 对 Triton 框架参数与用户 Kernel 参数的切分是否正确。
- `get_current_target()` 返回的 backend 名称是否与 entry point 一致。
- Event、Stream 和同步语义是否满足 autotuner 与 benchmark 需要。
- 编译元数据是否完整传递到 Launcher。

## 7. 测试与验收

最小冒烟测试至少覆盖：

```python
from triton.backends.compiler import GPUTarget
from triton_mydevice.compiler import MyDeviceBackend
from triton_mydevice.driver import MyDeviceDriver

target = GPUTarget("my_device", 0, 32)
assert MyDeviceBackend.supports_target(target)
assert MyDeviceDriver().is_active()
```

然后逐级验证：

1. Python 包可导入。
2. entry point 可发现。
3. TTIR stage 可运行。
4. AnchorIR 验证通过。
5. 最终 stage 返回 `bytes`。
6. Launcher 可加载并调用最小 Kernel。
7. 错误路径能给出可定位的诊断。

## 接入检查清单

### 包与发现

- [ ] 后端位于独立仓库或独立发行包。
- [ ] `pyproject.toml` 注册 `triton.backends` entry point。
- [ ] 包模块导出 `compiler_cls` 与 `driver_cls`。
- [ ] 安装后可从 `triton.backends.backends` 中发现。

### 编译链

- [ ] 目标判断、选项解析和元数据打包已实现。
- [ ] AnchorIR 轨道与硬件能力声明一致。
- [ ] 自定义 Dialect 在使用前完成注册。
- [ ] hook 前后验证均通过。
- [ ] 最终 stage 返回 `bytes`。

### 运行时

- [ ] Driver 提供当前设备、stream、capability 与 target。
- [ ] Launcher 正确解析参数并调用硬件运行时。
- [ ] 同步、Event 与 Stream 语义已验证。
- [ ] 编译产物生命周期与缓存行为明确。

### 质量门槛

- [ ] 纯 Python 单元测试通过。
- [ ] 最小 Kernel 端到端测试通过。
- [ ] 失败日志包含 stage、目标和关键编译选项。
- [ ] 已记录支持的 triton-anchor、Triton、LLVM 与 SDK 版本。

---

**文档维护**

- 权威来源：[docs/custom_backend.md](https://github.com/RACE-org/triton-anchor/blob/main/docs/custom_backend.md)
- 同步状态：已基于 `main` 分支公开内容提炼并补充接入检查表（2026-07-31）
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
- 本页定位：硬件后端从建包到验收的流程导航
