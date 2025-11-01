# 在 Windows 上解压并使用 primelist 归档（calcprimelist-cpp）

> 对应的 Release：**primelist_for_6e12**（自动生成的分块，区间 [1, 6e12)）——该页面显示为 *“Automated prime chunks for [1,6e12]”*，下有若干打包的 Assets。([[GitHub](https://github.com/lzray-universe/calcprimelist-cpp/releases/tag/primelist_for_6e12)][1])
> 程序的导出格式支持 `text`、`binary`、`zstd（Zstd+Δ）`，其中 `binary` 为 *uint64 little-endian*；`zstd` 是“Δ 编码后的 uint64 序列再用 Zstd 压缩”。([[GitHub](https://github.com/lzray-universe/calcprimelist-cpp)][2])

## 0. 准备与注意事项

* **系统**：Windows 10/11（64 位）。
* **磁盘空间**：数据量很大，请在 **NTFS** 分区准备充足空间（建议几十 GB 以上，具体取决于你下载的分块数量）。
* **工具（任选其一）**

  * 仅解压 ZIP：用 Windows 文件资源管理器或 PowerShell（内置）。
  * 需要解 `.zst`：

    * 用 **7-Zip**（新版已支持 `.zst`），或
    * 用 **zstd 命令行**（Windows 预编译版 `zstd.exe`）。
* **长路径**：Windows 支持长路径后更稳（组策略/注册表可启用；一般不必改）。

---

## 1. 下载 Release 资产

1. 打开仓库的 Release 页面，找到 **primelist_for_6e12**。
2. 在 **Assets** 区逐个下载你需要的 ZIP 包（每个 ZIP 里包含若干 `.txt` / `.bin` / `.zst` 文件，按区间分块）。([[GitHub](https://github.com/lzray-universe/calcprimelist-cpp/releases/tag/primelist_for_6e12)][1])

> 可选：若 Release 提供了校验文件（如 `.sha256`），可在 PowerShell 验证：

```powershell
Get-FileHash .\yourfile.zip -Algorithm SHA256
```

---

## 2. 解压 ZIP

### 方案 A：文件资源管理器（图形界面）

* 右键 ZIP → **全部提取(E)** → 选择目标文件夹 → 完成。

### 方案 B：PowerShell

```powershell
# 在目标目录执行：
Expand-Archive -Path .\primes_chunk_001.zip -DestinationPath .\primes_chunk_001

# 多个 ZIP 可循环：
Get-ChildItem . -Filter *.zip | ForEach-Object {
  $name = [System.IO.Path]::GetFileNameWithoutExtension($_.FullName)
  Expand-Archive -Path $_.FullName -DestinationPath ".\$name"
}
```

### 方案 C：7-Zip（命令行）

```cmd
7z x primes_chunk_001.zip -oprimes_chunk_001
```

---

## 3. 各类文件的含义与直接使用

### 3.1 `.txt`

* **内容**：每行一个十进制素数，以换行 `\n` 分隔（人类可读，体积较大）。([[GitHub](https://github.com/lzray-universe/calcprimelist-cpp)][2])
* **查看/处理**：

  * 快速看前几行：

    ```powershell
    Get-Content .\primes_1e9_2e9.txt -TotalCount 10
    ```
  * 统计行数（约等于该分块内素数个数）：

    ```powershell
    (Get-Content .\primes_1e9_2e9.txt).Count
    ```

### 3.2 `.bin`

* **内容**：按顺序把每个素数写成 **little-endian 的 uint64**，无头部（体积适中，读取高效）。([[GitHub](https://github.com/lzray-universe/calcprimelist-cpp)][2])
* **示例：用 Python 读取**

  ```python
  import struct
  primes = []
  with open('primes.bin', 'rb') as f:
      while True:
          b = f.read(8)
          if not b: break
          (x,) = struct.unpack('<Q', b)
          primes.append(x)
  print(len(primes), primes[:10])
  ```

  > 该读取方式与仓库 README 对 `binary` 的定义一致。([[GitHub](https://github.com/lzray-universe/calcprimelist-cpp)][2])

### 3.3 `.zst`（Zstd+Δ）

* **含义**：文件内保存的是 **差分（Δ）序列**，每个元素为 `uint64 little-endian`；需 **先解 Zstd** 得到差分序列，再 **前缀和** 还原为素数。([[GitHub](https://github.com/lzray-universe/calcprimelist-cpp)][2])

#### 解码步骤

**步骤 1：解压 `.zst` 得到差分序列（原始二进制）**

* 7-Zip（图形界面）：双击 `.zst` → “解压到…”

* 7-Zip（命令行）：

  ```cmd
  7z x primes_1e9_2e9.zst -oprimes_1e9_2e9_unpacked
  ```

  解压后得到一个**无扩展名或 .bin 的文件**（视打包方式而定），记为 `delta.bin`。

* 或用 `zstd.exe`：

  ```cmd
  zstd -d primes_1e9_2e9.zst -o delta.bin
  ```

**步骤 2：把差分序列还原成 primes（得到 `.bin` 和/或 `.txt`）**

* 下面脚本 **流式处理**，不会一次性读入内存，可处理超大文件。

  **生成 `primes.bin`（uint64 LE）**

  ```python
  import struct

  total = 0
  with open('delta.bin','rb') as fin, open('primes.bin','wb') as fout:
      while True:
          b = fin.read(8)
          if not b: break
          (d,) = struct.unpack('<Q', b)  # 差分
          total += d                      # 前缀和
          fout.write(struct.pack('<Q', total))
  ```

  **可选：同时导出 `primes.txt`**

  ```python
  import struct

  total = 0
  with open('delta.bin','rb') as fin, open('primes.txt','w', buffering=1024*1024) as ftxt:
      while True:
          b = fin.read(8)
          if not b: break
          (d,) = struct.unpack('<Q', b)
          total += d
          ftxt.write(f"{total}\n")
  ```

> 如果你只需**快速查询/转换**，建议优先产出 `primes.bin`，它更紧凑、读取更快；`primes.txt` 体积较大，仅在需要人读或与其他文本工具互操作时再导出。([[GitHub](https://github.com/lzray-universe/calcprimelist-cpp)][2])

---

## 4. 结合仓库程序/库进一步使用

* 你可以直接用本仓库的可执行程序 `prime-sieve` 生成/验证区间数据，或把静态/共享库集成到你的项目里（CMake、C++ 接口、以及导出的 C ABI/DLL）。编译与用法详见 README 中的“快速开始/输出格式/库集成”等章节。([[GitHub](https://github.com/lzray-universe/calcprimelist-cpp)][2])

---

## 5. 常见问题（FAQ）

**Q：解压/解码失败（Data error）？**
A：请先确认 ZIP 完整下载；对 `.zst`，务必先解出 `delta.bin`，再做前缀和还原。若用 7-Zip，请更新到较新版本（已支持 Zstandard）。

**Q：生成 `.txt` 很慢/很大？**
A：`txt` 适合人读但不利于磁盘/带宽；批量处理建议优先使用 `binary` 或保留 `.zst`。([[GitHub](https://github.com/lzray-universe/calcprimelist-cpp)][2])

**Q：Python 没装怎么办？**
A：可以只用 `zstd.exe` 解出 `delta.bin`，然后用你熟悉的语言按“uint64 小端差分 + 前缀和”的逻辑还原即可（思路同上）。([[GitHub](https://github.com/lzray-universe/calcprimelist-cpp)][2])

