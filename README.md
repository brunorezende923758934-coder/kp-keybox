# kp-keybox（人工维护版）

基于 `wangyishanjiadao/kp-keybox` Fork 改造的 **纯人工维护** Android Keybox 分发仓库，已移除原仓库的 GitHub Actions 自动同步任务与爬虫脚本，仅保留静态 `key` 与 `meta.txt`，避免上游镜像停更或被覆盖。

兼容 `keybox` / `automation` 模块（`source_takr.sh`）以及 `kptool-ksu-cli`（`src/keybox.rs`）的原有拉取格式。

---

## 一、仓库文件说明

| 文件 | 格式与用途 |
| :--- | :--- |
| `key` | **标准单行 Base64**（无折行、末尾 LF）编码的 `keybox.xml`。客户端拉取后执行 `base64 -d` 并校验 `<AndroidAttestation>` 与证书链，即可写入 Oh My Keymint / Tricky Store。 |
| `meta.txt` | 键值对元数据（LF 换行），供客户端展示版本号、序列号、到期时间等信息。 |

`meta.txt` 字段约定：

```ini
source=TAKR
version=70
serial=e6b9df76915c2fd4d14d50f151b88c13
manufacturer=nubia
expires=2026-12-30T06:55:29Z
updated=2026-12-18T18:18:00Z
sha256=96dc59af1066f513fbea32b54f40cc088410fd85e51620d22d9585b38bb0310b
```

> 说明：设备端 `source_takr.sh` 会读取 `version=`、`serial=`、`expires=` 三个字段；其余字段为人工运维参考。

---

## 二、客户端拉取地址

- **Raw 直链**：
  - `https://raw.githubusercontent.com/brunorezende923758934-coder/kp-keybox/main/key`
  - `https://raw.githubusercontent.com/brunorezende923758934-coder/kp-keybox/main/meta.txt`
- **加速代理前缀**（按原有方式直接拼接在 Raw 直链前）：
  - `https://gh-proxy.com/`
  - `https://gh-proxy.org/`
  - `https://githubproxy.cc/`
  - `https://gh.llkk.cc/`
  - `https://api-ghp.fjy.zone/`

若要让下游模块 / CLI 切换到本仓库，只需将 `route.sh` 中的 `KP_SOURCE` 与 `keybox.rs` 中的 `KP_RAW` 改为上面的 `key` 直链即可。

---

## 三、人工上传 / 更新 Keybox 流程

### 方式 A：本地转换后 Git 推送（推荐）

拿到新的明文 `keybox.xml` 后，在仓库根目录运行下面命令（Windows PowerShell / Linux / macOS 通用，需 Python 3）：

```bash
python -c '
import base64, datetime as dt, hashlib, pathlib, re, sys
xml_path = pathlib.Path(sys.argv[1])
version  = sys.argv[2]   # 例如 70
expires  = sys.argv[3]   # 例如 2026-12-30T06:55:29Z
mfr      = sys.argv[4]   # 例如 nubia / OnePlus / unknown
raw = xml_path.read_bytes()
txt = raw.decode("utf-8", "replace")
assert "<AndroidAttestation>" in txt and "<NumberOfKeyboxes>" in txt and txt.count("BEGIN CERTIFICATE") >= 2
m = re.search(r"DeviceID=\"([^\"]+)\"", txt)
serial = m.group(1) if m else ""
pathlib.Path("key").write_bytes((base64.b64encode(raw).decode("ascii") + "\n").encode("ascii"))
now = dt.datetime.now(dt.timezone.utc).replace(microsecond=0).isoformat().replace("+00:00", "Z")
meta = (
    f"source=TAKR\nversion={version}\nserial={serial}\n"
    f"manufacturer={mfr}\nexpires={expires}\nupdated={now}\n"
    f"sha256={hashlib.sha256(raw).hexdigest()}\n"
)
pathlib.Path("meta.txt").write_bytes(meta.encode("utf-8"))
print("OK:", serial, hashlib.sha256(raw).hexdigest()[:16])
' "path/to/keybox.xml" "70" "2026-12-30T06:55:29Z" "nubia"
```

提交并推送：

```bash
git add key meta.txt
git commit -m "update keybox: TAKR v70"
git push origin main
```

### 方式 B：GitHub 网页端直接编辑更新

1. 本地将 `keybox.xml` 转为**单行无换行 Base64**：
   - **PowerShell**：`[Convert]::ToBase64String([IO.File]::ReadAllBytes("keybox.xml")) | Set-Clipboard`
   - **Linux / macOS**：`base64 -w0 keybox.xml`（macOS 用 `base64 -i keybox.xml | tr -d '\n'`）
2. 在 GitHub 网页打开本仓库的 `key` 文件 → 点击右上角编辑 → 粘贴覆盖全部内容 → 提交。
3. 同步编辑 `meta.txt`，更新 `version`、`serial`、`manufacturer`、`expires`、`updated`、`sha256`。

---

## 四、注意事项

- **严禁提交明文 `keybox.xml` 以外的私有凭据或 Token**，本仓库为公开仓库。
- **格式校验**：`key` 必须是标准 Base64 字母表（`A-Za-z0-9+/`），不可包含 BOM 或多余 HTML 内容；换行符保持 `LF`。
- **关于 RKP 制造商信息**：RKP 硬件 Keybox 的叶证书扩展 OID `1.3.6.1.4.1.11129.2.1.30`（CBOR）仅携带 `manufacturer`（制造商，如 `nubia` / `OnePlus`）、形态（`PHONE`）与安全补丁日期，不包含具体机型型号名。
- **有效期检查**：更新前建议核对叶证书 `NotAfter` 及 Google 官方吊销表 `https://android.googleapis.com/attestation/status?encrypted=0`。
