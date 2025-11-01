
# Python 调用指南

> 适用数据：Release 中解压得到的 `*.txt`、`*.bin`、`*.zst`（Zstd+Δ）文件
> 目标：在 **不把整文件一次性读入内存** 的前提下，用 Python 流式读取、转换与简单分析。

## 0. 环境准备

```bash
# 建议（可选）：安装加速库
pip install -U numpy zstandard
```

* `numpy`：可用内存映射快速随机访问 `.bin`。
* `zstandard`：在 Python 内直接流式解码 `.zst`。
* 没装这些库也可以按下文的“纯标准库”实现进行读取。

---

## 1. 快速认知三种格式

* **`.txt`**：每行一个十进制素数。优点可读，缺点体积大、解析慢。
* **`.bin`**：连续的 `uint64`（**little-endian**），无头部。最适合程序消费，支持随机访问。
* **`.zst`**：对**差分序列（Δ）**做 Zstd 压缩。第一个值等于首个素数；其后每个值等于“当前素数 − 上一个素数”。需要“解压 → 前缀和”还原。

---

## 2. 读取 `.bin`（uint64 little-endian）

### 2.1 流式（标准库，最通用）

```python
def iter_primes_bin(path, buf_bytes=8*1024*1024):
    import struct
    buf_bytes -= buf_bytes % 8
    with open(path, "rb") as f:
        while True:
            chunk = f.read(buf_bytes)
            if not chunk: break
            n = len(chunk) // 8 * 8
            for i in range(0, n, 8):
                (p,) = struct.unpack_from("<Q", chunk, i)
                yield p
            if n != len(chunk):
                raise RuntimeError("文件长度不是 8 的倍数，可能已损坏。")
```

用法：

```python
for i, p in enumerate(iter_primes_bin("primes.bin")):
    if i < 10: print(p)
    else: break
```

### 2.2 随机访问 / 二分查找（numpy，可选）

```python
import numpy as np

def mmap_bin(path):
    return np.memmap(path, dtype="<u8", mode="r")  # little-endian uint64

arr = mmap_bin("primes.bin")
print("总量：", arr.size)
print("第 100_000 个素数：", arr[99_999])
# 是否包含某数（返回布尔）
def contains(x):
    i = arr.searchsorted(x)
    return i < arr.size and arr[i] == x
```

> `.bin` 的数量也可以不用读取就得到：`os.path.getsize(path)//8`

---

## 3. 读取 `.txt`（每行一个十进制）

### 3.1 流式（标准库）

```python
def iter_primes_txt(path):
    with open(path, "r") as f:
        for line in f:
            s = line.strip()
            if s:
                yield int(s)
```

### 3.2 计数（慢，需遍历）

```python
sum(1 for _ in iter_primes_txt("primes.txt"))
```

---

## 4. 读取 `.zst`（Zstd + Δ）并直接得到素数流

### 4.1 Python 内部流式解码（推荐）

```python
def iter_primes_zst(path, buf_bytes=8*1024*1024):
    import zstandard as zstd, struct
    dctx = zstd.ZstdDecompressor()
    with open(path, "rb") as fh, dctx.stream_reader(fh) as reader:
        acc = 0
        leftover = b""
        buf_bytes -= buf_bytes % 8
        while True:
            chunk = reader.read(buf_bytes)
            if not chunk:
                break
            chunk = leftover + chunk
            n = len(chunk) // 8 * 8
            for i in range(0, n, 8):
                (delta,) = struct.unpack_from("<Q", chunk, i)
                acc += delta
                yield acc
            leftover = chunk[n:]
        if leftover:
            raise RuntimeError(".zst 解出的字节数不是 8 的倍数，源数据可能损坏。")
```

用法：

```python
for i, p in enumerate(iter_primes_zst("primes.zst")):
    if i < 10: print(p)
    else: break
```

### 4.2 转存为 `.bin`（更利于后续随机访问）

```python
def zst_to_bin(zst_path, bin_path, buf_bytes=8*1024*1024):
    import zstandard as zstd, struct
    dctx = zstd.ZstdDecompressor()
    with open(zst_path, "rb") as fh, dctx.stream_reader(fh) as reader, open(bin_path, "wb") as out:
        acc = 0
        leftover = b""
        buf_bytes -= buf_bytes % 8
        pack = struct.pack
        while True:
            chunk = reader.read(buf_bytes)
            if not chunk: break
            chunk = leftover + chunk
            n = len(chunk) // 8 * 8
            for i in range(0, n, 8):
                acc += int.from_bytes(chunk[i:i+8], "little", signed=False)
                out.write(pack("<Q", acc))
            leftover = chunk[n:]
        if leftover:
            raise RuntimeError("delta 流尾部不是 8 的倍数。")
```

---

## 5. 统一接口（一次写好，到处能用）

```python
class PrimeReader:
    """统一迭代接口：from_bin / from_txt / from_zst"""
    def __init__(self, it, count=None, nth=None):
        self._it = it
        self._count = count
        self._nth = nth  # 随机访问函数（仅 .bin 可高效实现）

    @classmethod
    def from_bin(cls, path, use_numpy=False):
        if use_numpy:
            import numpy as np
            arr = np.memmap(path, dtype="<u8", mode="r")
            return cls((int(x) for x in arr), count=arr.size, nth=lambda i: int(arr[i]))
        else:
            import os, struct
            def it():
                with open(path, "rb") as f:
                    while True:
                        b = f.read(8)
                        if not b: break
                        if len(b) < 8: raise RuntimeError("损坏的 .bin")
                        yield struct.unpack("<Q", b)[0]
            size = None
            try:
                size = os.path.getsize(path) // 8
            except OSError:
                pass
            def nth(i):
                with open(path, "rb") as f:
                    f.seek(i*8)
                    b = f.read(8)
                    if len(b) < 8: raise IndexError("index out of range")
                    import struct
                    return struct.unpack("<Q", b)[0]
            return cls(it(), count=size, nth=nth)

    @classmethod
    def from_txt(cls, path):
        def it():
            with open(path) as f:
                for line in f:
                    s = line.strip()
                    if s: yield int(s)
        return cls(it())  # count/nth 无法 O(1) 获得

    @classmethod
    def from_zst(cls, path):
        def it():
            import zstandard as zstd, struct
            dctx = zstd.ZstdDecompressor()
            with open(path, "rb") as fh, dctx.stream_reader(fh) as reader:
                acc = 0
                leftover = b""
                while True:
                    chunk = reader.read(8*1024*1024)
                    if not chunk: break
                    chunk = leftover + chunk
                    n = len(chunk) // 8 * 8
                    for i in range(0, n, 8):
                        (d,) = struct.unpack_from("<Q", chunk, i)
                        acc += d
                        yield acc
                    leftover = chunk[n:]
                if leftover:
                    raise RuntimeError("delta 流尾部不是 8 的倍数")
        return cls(it())

    # 常用便捷方法
    def head(self, n=10):
        out = []
        for i, x in enumerate(self._it):
            out.append(x)
            if i+1 >= n: break
        return out

    def count(self):
        if self._count is not None:
            return self._count
        # 流式计数（可能很慢）
        c = 0
        for _ in self._it: c += 1
        self._count = c
        return c

    def nth(self, i):
        if self._nth is None:
            raise NotImplementedError("当前格式不支持 O(1) 随机访问，请先转为 .bin")
        return self._nth(i)

    def __iter__(self):
        return self._it
```

用法示例：

```python
# 任选其一：
pr = PrimeReader.from_bin("primes.bin", use_numpy=True)
# pr = PrimeReader.from_txt("primes.txt")
# pr = PrimeReader.from_zst("primes.zst")

print("前 10 个：", pr.head(10))
# 仅 .bin 支持 O(1) 随机访问
try:
    print("第 1,000,000 个：", pr.nth(1_000_000-1))
except NotImplementedError:
    print("请先把该格式转换为 .bin 再做随机访问")
```

---

## 6. 常见任务示例

### 6.1 统计素数数量

```python
# .bin（常数时间）
import os
n = os.path.getsize("primes.bin") // 8

# 其他格式（线性时间）
n = sum(1 for _ in PrimeReader.from_txt("primes.txt"))
# 或
n = sum(1 for _ in PrimeReader.from_zst("primes.zst"))
```

### 6.2 总和 / 平均值（流式，任意格式）

```python
def sum_and_mean(prime_iter):
    total = 0
    count = 0
    for p in prime_iter:
        total += p; count += 1
    return total, (total / count if count else 0)

total, mean = sum_and_mean(PrimeReader.from_bin("primes.bin"))
```

### 6.3 判断某数是否在列表中

```python
# 高效方式：仅 .bin，使用 numpy 的二分
import numpy as np
arr = np.memmap("primes.bin", dtype="<u8", mode="r")
def contains(x):
    i = arr.searchsorted(x)
    return i < arr.size and arr[i] == x
print(contains(1_000_000_007))
```

### 6.4 合并多个分块（已按区间顺序）

```python
from itertools import chain
it = chain(
    iter_primes_bin("part1.bin"),
    iter_primes_bin("part2.bin"),
    iter_primes_bin("part3.bin"),
)
# 流式消费 it 即可
```

### 6.5 `.zst` → `.bin` → numpy（推荐流程）

```python
zst_to_bin("part.zst", "part.bin")
import numpy as np
arr = np.memmap("part.bin", dtype="<u8", mode="r")
print(arr[:10])  # 直接切片查看
```

### 6.6 递增性快速抽样校验

```python
def monotonic_check_bin(path, sample=1_000_000):
    import struct
    with open(path, "rb") as f:
        prev = 0
        for i in range(sample):
            b = f.read(8)
            if not b: break
            (p,) = struct.unpack("<Q", b)
            if p <= prev:
                raise SystemExit(f"非递增：index={i}, {p} <= {prev}")
            prev = p
    print("递增检查通过（样本）")

monotonic_check_bin("primes.bin")
```

---

## 7. 性能与可靠性建议

* **尽量顺序读写、避免一次性载入**：所有示例均为流式或内存映射。
* **优先 `.bin` 做计算**：解析成本最低；随机访问友好。
* **批量转换建议落地 `.bin`**：对 `.zst` 先转 `.bin`，再做 numpy/二分等操作。
* **文件校验**：`.bin` / `delta.bin` 的大小应是 8 的整数倍；否则很可能是下载或解压损坏。
* **SSD 更佳**：I/O 密集任务在 SSD 上显著更快。

---

