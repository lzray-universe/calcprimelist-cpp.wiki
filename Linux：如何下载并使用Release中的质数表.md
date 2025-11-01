
# 在 Linux 上解压并使用 primelist 归档（calcprimelist-cpp）

> 适用系统：主流 64 位 Linux 发行版（Ubuntu/Debian、Fedora/RHEL、Arch 等）
> 适用对象：从本仓库 Release 页面下载的素数分块 zip 包（内含 `.txt` / `.bin` / `.zst` 文件），Release 名称：**primelist_for_6e12**

---

## 0. 准备环境

* 建议剩余磁盘空间：不少于将要下载 zip 总大小的 **2–3 倍**。
* 具备基本命令行使用能力（`bash`、包管理器、`unzip` 等）。
* 如要使用 `.zst` 文件，需安装命令行工具 **zstd**（见下文 5.1）。

---

## 1. 下载

**方式 A · 浏览器**
进入 Release 页面，打开 **primelist_for_6e12**，在 **Assets** 中选择需要的分块 zip 文件，直接下载。

**方式 B · 命令行（支持断点续传）**

* 使用 `wget`：

  ```bash
  url='<将直链粘贴到这里>'
  out='prime-chunk.zip'
  wget -c "$url" -O "$out"      # -c 可断点续传
  ```

* 使用 `curl`：

  ```bash
  url='<将直链粘贴到这里>'
  out='prime-chunk.zip'
  curl -L "$url" -o "$out"
  ```

> 提示：下载大文件时请确认网络稳定，下载目录空间充足。

---

## 2. 解压 zip

**方式 A · unzip**

```bash
unzip -d primes prime-chunk.zip
```

**方式 B · 桌面环境**

* 在文件管理器中双击 zip 或选中右键“解压到…”。

解压后通常能看到同一分块下的不同格式文件：

* `*.txt`：纯文本，每行一个十进制素数。
* `*.bin`：二进制，连续的 `uint64`（**little-endian**），无头部。
* `*.zst`：对“相邻素数差分（Δ）序列”做 **Zstd** 压缩；使用前需“解压 + 前缀和还原”。

---

## 3. 快速查看

### 3.1 文本 `.txt`

```bash
head -n 10 primes.txt     # 查看前 10 行
wc -l primes.txt          # 行数即素数数量（大文件会耗时）
```

### 3.2 二进制 `.bin`（`uint64` little-endian）

使用 Python 流式预览前 10 个素数（不会一次读入全文件）：

```python
# read_bin_preview.py
import struct, sys

path = sys.argv[1] if len(sys.argv) > 1 else "primes.bin"
count = int(sys.argv[2]) if len(sys.argv) > 2 else 10

with open(path, "rb") as f:
    for _ in range(count):
        b = f.read(8)
        if len(b) < 8:
            break
        (p,) = struct.unpack("<Q", b)  # little-endian uint64
        print(p)
```

运行：

```bash
python3 read_bin_preview.py primes.bin 10
```

（可选）C++ 读取示例：

```cpp
// read_bin_preview.cpp
#include <bits/stdc++.h>
using namespace std;
int main(int argc, char** argv){
    string path = argc>1 ? argv[1] : "primes.bin";
    size_t n = argc>2 ? stoull(argv[2]) : 10;
    ifstream in(path, ios::binary);
    uint64_t x; size_t i=0;
    while (i<n && in.read(reinterpret_cast<char*>(&x), 8)) {
        cout << x << "\n";
        ++i;
    }
}
```

编译运行：

```bash
g++ -O2 -std=c++17 read_bin_preview.cpp -o read_bin_preview
./read_bin_preview primes.bin 10
```

---

## 4. 文件大小与对齐校验（可选但推荐）

`*.bin` 与 `*.delta.bin` 都应满足 **文件大小是 8 的整数倍**。快速检查：

```bash
size=$(stat -c%s primes.bin)   # macOS 请用: stat -f%z
echo $(( size % 8 ))           # 输出 0 表示对齐正常
```

---

## 5. 处理 `.zst`（Zstd + Δ 编码）

`.zst` 体积最小，但需要两步恢复为真实素数序列：

1. **解压** 得到差分序列（`uint64` little-endian）
2. **前缀和** 对差分累加，还原为素数序列

### 5.1 安装 zstd（命令行）

* Ubuntu / Debian：

  ```bash
  sudo apt-get update
  sudo apt-get install -y zstd
  ```
* Fedora / RHEL：

  ```bash
  sudo dnf install -y zstd
  ```
* Arch / Manjaro：

  ```bash
  sudo pacman -S --noconfirm zstd
  ```

安装完成后可用 `zstd --version` 验证。

### 5.2 解压出差分序列

```bash
zstd -d primes.zst -o primes.delta.bin
```

得到的 `primes.delta.bin` 含义：

* 第一个 `uint64`：首个素数本身
* 后续每个 `uint64`：当前素数与前一个素数的 **差值**

### 5.3 前缀和还原为 `.bin` 与（可选）`.txt`

#### 方式 A · 先落地 `delta.bin` 再还原

```python
# delta_to_primes.py
import struct, sys

delta_path = sys.argv[1] if len(sys.argv) > 1 else "primes.delta.bin"
bin_out    = sys.argv[2] if len(sys.argv) > 2 else "primes.bin"
txt_out    = sys.argv[3] if len(sys.argv) > 3 else "primes.txt"

acc = 0
bufsz = 8*1024*1024
bufsz -= bufsz % 8  # 8 字节对齐

f_txt = open(txt_out, "w", buffering=1024*1024)
with open(delta_path, "rb") as fin, open(bin_out, "wb") as fbin, f_txt:
    leftover = b""
    while True:
        chunk = fin.read(bufsz)
        if not chunk: break
        chunk = leftover + chunk
        n = (len(chunk)//8)*8
        for i in range(0, n, 8):
            (d,) = struct.unpack_from("<Q", chunk, i)
            acc += d
            fbin.write(struct.pack("<Q", acc))
            f_txt.write(f"{acc}\n")
        leftover = chunk[n:]
    if leftover:
        raise RuntimeError("delta.bin 尾部不是 8 的倍数，文件可能损坏。")
```

运行：

```bash
python3 delta_to_primes.py primes.delta.bin primes.bin primes.txt
```

#### 方式 B · **流式管道**（无需中间文件）

直接从 `.zst` 解压的字节流喂给脚本（只写出 `primes.bin`，如需文本可加第三个参数）：

```python
# delta_stdin_to_primes.py
import sys, struct

bin_out = sys.argv[1] if len(sys.argv) > 1 else "primes.bin"
txt_out = sys.argv[2] if len(sys.argv) > 2 else None

acc = 0
bufsz = 8*1024*1024
bufsz -= bufsz % 8

fbin = open(bin_out, "wb")
ftxt = open(txt_out, "w", buffering=1024*1024) if txt_out else None

leftover = b""
while True:
    chunk = sys.stdin.buffer.read(bufsz)
    if not chunk: break
    chunk = leftover + chunk
    n = (len(chunk)//8)*8
    for i in range(0, n, 8):
        (d,) = struct.unpack_from("<Q", chunk, i)
        acc += d
        fbin.write(struct.pack("<Q", acc))
        if ftxt: ftxt.write(f"{acc}\n")
    leftover = chunk[n:]
if leftover:
    raise SystemExit("输入数据长度不是 8 的倍数，源可能损坏。")

fbin.close()
if ftxt: ftxt.close()
```

运行（写出 `primes.bin`）：

```bash
zstd -dc primes.zst | python3 delta_stdin_to_primes.py primes.bin
```

或同时写出文本：

```bash
zstd -dc primes.zst | python3 delta_stdin_to_primes.py primes.bin primes.txt
```

> 完成后可用第 3 节或第 4 节的方式检查结果。

---

## 6. 互转（文本 ↔ 二进制）

**文本 → 二进制（每行十进制写成一个 `uint64`）**

```python
# txt_to_bin.py
import struct, sys
src = sys.argv[1] if len(sys.argv)>1 else "primes.txt"
dst = sys.argv[2] if len(sys.argv)>2 else "primes.bin"
with open(src) as fin, open(dst, "wb") as fout:
    for line in fin:
        s = line.strip()
        if not s: continue
        p = int(s)
        fout.write(struct.pack("<Q", p))
```

**二进制 → 文本**

```python
# bin_to_txt.py
import struct, sys
src = sys.argv[1] if len(sys.argv)>1 else "primes.bin"
dst = sys.argv[2] if len(sys.argv)>2 else "primes.txt"
with open(src, "rb") as fin, open(dst, "w") as fout:
    while True:
        b = fin.read(8)
        if len(b) < 8: break
        (p,) = struct.unpack("<Q", b)
        fout.write(f"{p}\n")
```

---

## 7. 合并分块

* 二进制合并（确保分块顺序正确且相邻）：

  ```bash
  cat part1.bin part2.bin part3.bin > primes_all.bin
  ```
* 文本合并（同样需保证顺序正确）：

  ```bash
  cat part1.txt part2.txt part3.txt > primes_all.txt
  ```

---

## 8. 校验与常见问题（FAQ）

**Q1：如何快速验证 `.bin` 是否完整？**
A：检查文件大小是否为 8 的整数倍（见第 4 节）。若不是，说明下载/解压可能损坏。

**Q2：如何做“单调递增”快速检查？**
A：用脚本流式验证前若干万/百万个，示例：

```python
# monotonic_check.py
import struct, sys
path = sys.argv[1] if len(sys.argv)>1 else "primes.bin"
limit = int(sys.argv[2]) if len(sys.argv)>2 else 1000000
with open(path, "rb") as f:
    prev = 0
    for i in range(limit):
        b = f.read(8)
        if len(b) < 8: break
        (p,) = struct.unpack("<Q", b)
        if p <= prev: 
            raise SystemExit(f"非递增：index={i}, {p} <= {prev}")
        prev = p
print("递增检查通过（样本）")
```

**Q3：`.zst` 解压失败？**
A：确认已安装 `zstd` 并可执行 `zstd --version`；若仍失败，重新下载该分块并再次解压。

**Q4：内存会不会不够？**
A：以上脚本均为**流式**处理，内存占用与文件大小基本无关，主要消耗在磁盘 I/O。建议在 SSD 上进行转换与合并。

**Q5：我只想要 `.bin`，能否不生成 `.txt`？**
A：可以。在脚本中去掉写入文本的两行，或运行后删除 `primes.txt`。

---
