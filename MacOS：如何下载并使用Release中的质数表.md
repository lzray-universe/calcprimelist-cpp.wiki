
# 在 MacOS 上解压并使用 primelist 归档（calcprimelist-cpp）

> 适用系统：macOS 12+（Intel 或 Apple Silicon）
> 适用对象：从本仓库 Release 页面下载的素数分块 zip 包（内含 `.txt` / `.bin` / `.zst` 文件），Release 名称：**primelist_for_6e12**

## 0. 准备环境

* 有至少数十 GB 的空闲磁盘空间（取决于你下载的分块数量与格式）。
* 具备终端（Terminal.app）基础使用能力。
* 如需处理 `.zst` 文件，建议安装命令行版 zstd（见下文 4.1）。

---

## 1. 下载

**方式 A · 浏览器（最简单）**

1. 打开仓库的 Release 页面，进入 **primelist_for_6e12**。
2. 在 **Assets** 中选择需要的分块 zip，下载到本地。

**方式 B · 终端 `curl`**

1. 在 Release 页面右击目标 zip 的“下载”按钮，复制直链。
2. 终端切到目标目录后执行：

   ```bash
   url='<粘贴直链>'
   out='prime-chunk.zip'
   curl -L "$url" -o "$out"
   ```

> 提示：大文件下载建议保持网络稳定；下载目录剩余空间最好 ≥ zip 文件大小的 2–3 倍。

---

## 2. 解压 zip

**方式 A · Finder**

* 双击 zip 或右键“打开”，系统自带的归档实用工具会自动解压到同目录。

**方式 B · 终端**

```bash
unzip -d primes prime-chunk.zip
```

解压后通常会得到一组同一区间/分块的不同格式文件，例如：

* `*.txt`：纯文本，**每行一个十进制素数**。
* `*.bin`：二进制，**连续的 `uint64`（little-endian）**，无额外头部。
* `*.zst`：在**相邻素数差分（Δ）**基础上再做 **Zstd 压缩**；使用前需“Zstd 解压 + 前缀和还原”。

---

## 3. 快速查看

### 3.1 文本 `.txt`

* 查看前 10 行：

  ```bash
  head -n 10 primes.txt
  ```
* 统计行数（即素数个数；大文件会耗时）：

  ```bash
  wc -l primes.txt
  ```

### 3.2 二进制 `.bin`（`uint64` little-endian）

macOS 下用 Python 做流式读取示例（不会把整文件读入内存）：

```python
# read_bin_preview.py
import struct, sys

path = sys.argv[1] if len(sys.argv) > 1 else "primes.bin"
count = int(sys.argv[2]) if len(sys.argv) > 2 else 10

with open(path, "rb") as f:
    for i in range(count):
        b = f.read(8)
        if len(b) < 8:
            break
        (p,) = struct.unpack("<Q", b)   # little-endian uint64
        print(p)
```

运行：

```bash
python3 read_bin_preview.py primes.bin 10
```

---

## 4. 处理 `.zst`（Zstd + Δ 编码）

`.zst` 体积更小，但需要两步还原：

1. **解压得到差分序列（delta）**
2. **对差分做前缀和（prefix sum）恢复为真素数**

### 4.1 安装 zstd（命令行）

* 已装 Homebrew 的用户：

  ```bash
  brew install zstd
  ```
* 图形界面用户可使用具备 Zstandard 支持的压缩软件（例如 Keka），也能解 `.zst`。本文示例以命令行为准。

### 4.2 解压出差分序列

```bash
zstd -d primes.zst -o primes.delta.bin
```

此时的 `primes.delta.bin` 是 **`uint64` little-endian 的差分值序列**：
第一个值等于首个素数，之后每个值等于“当前素数 − 上一个素数”。

### 4.3 前缀和还原为 `.bin` 或 `.txt`

下面的 Python 脚本会**流式**读取 `delta`，边累加边写出两种结果：`primes.bin`（uint64 序列）和 `primes.txt`（可选，若不需要可注释对应行）。

```python
# delta_to_primes.py
import struct, sys

delta_path = sys.argv[1] if len(sys.argv) > 1 else "primes.delta.bin"
bin_out    = sys.argv[2] if len(sys.argv) > 2 else "primes.bin"
txt_out    = sys.argv[3] if len(sys.argv) > 3 else "primes.txt"

acc = 0
bufsz = 8 * 1024  # 按 8 字节对齐的块读（可调）
# 确保 bufsize 是 8 的整数倍
bufsz -= bufsz % 8

f_txt = open(txt_out, "w", buffering=1024*1024)
with open(delta_path, "rb") as f_in, open(bin_out, "wb") as f_bin, f_txt:
    leftover = b""
    while True:
        chunk = f_in.read(bufsz)
        if not chunk:
            break
        chunk = leftover + chunk
        # 按 8 字节切片
        n = (len(chunk) // 8) * 8
        for i in range(0, n, 8):
            (delta,) = struct.unpack_from("<Q", chunk, i)
            acc += delta
            f_bin.write(struct.pack("<Q", acc))
            f_txt.write(f"{acc}\n")
        leftover = chunk[n:]
    if leftover:
        raise RuntimeError("delta.bin 尾部长度不是 8 的倍数，文件可能损坏。")
```

运行：

```bash
python3 delta_to_primes.py primes.delta.bin primes.bin primes.txt
```

验证（查看前 10 个）：

```bash
python3 read_bin_preview.py primes.bin 10
head -n 10 primes.txt
```

> 如只想得到 `.bin`，可在脚本里将写入 `txt` 的两行注释掉；或运行后删除 `primes.txt`。

---

## 5. 进阶用法与互转

### 5.1 文本 → 二进制

将每行十进制整数写为一个 `uint64`（little-endian）：

```python
# txt_to_bin.py
import struct, sys

txt = sys.argv[1] if len(sys.argv) > 1 else "primes.txt"
bin_out = sys.argv[2] if len(sys.argv) > 2 else "primes.bin"

with open(txt, "r") as fin, open(bin_out, "wb") as fout:
    for line in fin:
        s = line.strip()
        if not s: continue
        p = int(s)
        fout.write(struct.pack("<Q", p))
```

### 5.2 二进制 → 文本

```python
# bin_to_txt.py
import struct, sys

bin_in = sys.argv[1] if len(sys.argv) > 1 else "primes.bin"
txt_out = sys.argv[2] if len(sys.argv) > 2 else "primes.txt"

with open(bin_in, "rb") as fin, open(txt_out, "w") as fout:
    while True:
        b = fin.read(8)
        if len(b) < 8:
            break
        (p,) = struct.unpack("<Q", b)
        fout.write(f"{p}\n")
```

---

## 6. 性能与稳定性建议

* **优先流式处理**：不要用会一次性读入全文件的命令（例如把大文件直接 `cat | python` 并在脚本里 `read()` 全部）。上面的脚本均为块读/顺序写。
* **SSD 更友好**：随机读写少，顺序写多；尽量在 SSD 上进行转换与导出。
* **校验文件**：若脚本报“尾部不是 8 的倍数”，通常是下载或解压损坏，建议重新下载该分块。
* **分区合并**：若你下载了多个相邻分块的 `.bin`，可用 `cat` 直接顺序连接（注意顺序正确）：

  ```bash
  cat part1.bin part2.bin part3.bin > primes_all.bin
  ```

---

## 7. 常见问题（FAQ）

**Q：如何查看自己的 zstd 是否可用？**
A：终端执行 `zstd --version`。若提示找不到命令，请先安装（例如 `brew install zstd`）。

**Q：`.zst` 解压出来的 `*.delta.bin` 很大，前缀和还原会占用很多内存吗？**
A：不会。脚本是流式的，内存占用与文件大小无关，主要消耗在 I/O。

**Q：Apple Silicon 与 Intel 有区别吗？**
A：命令相同。若从第三方下载图形界面工具，请选择与芯片匹配的版本（或通用版本）。

**Q：我只要前几百万个素数做实验，有必要转成 `.txt` 吗？**
A：不必。读取 `.bin` 性能更高，建议在程序内直接按 8 字节读取 `uint64`。

-