# Android 构建与更新

Compat2 以 RF 和 Plus 的源码快照为基础。[baseline.json](baseline.json) 记录了固定的上游版本、依赖 APK 摘要和构建版本名。使用 Windows PowerShell 7，在仓库根目录执行以下命令。构建目录放在仓库外。

## 1. 准备环境

使用 Git、JDK 17、Python 3、Android SDK Platform 37.0、Build Tools 35.0.0、NDK 27.3.13750724、CMake 3.30.3 和 Ninja。设置 `JAVA_HOME` 和 `ANDROID_HOME`，确保 Python 能通过 `python` 命令运行。Gradle Wrapper 使用 8.14.5。初次编译需要联网下载依赖。Windows 建议使用简短的工作路径。

```powershell
git submodule update --init --recursive --jobs 6
$ErrorActionPreference = 'Stop'
$root = (Get-Location).Path
$out = [IO.Path]::GetFullPath((Join-Path $root '../rf-plus-build'))
New-Item -ItemType Directory -Path $out -Force | Out-Null
$cfg = Get-Content -Raw tools/rf-plus/baseline.json | ConvertFrom-Json
$ndk = "$env:ANDROID_HOME/ndk/27.3.13750724"
$env:PATH = "$env:ANDROID_HOME/cmake/3.30.3/bin;$env:JAVA_HOME/bin;$env:PATH"
Invoke-WebRequest -Uri $cfg.upstreamApk -OutFile "$out/upstream.apk"
python tools/rf-plus/prepare.py "$out/upstream.apk" $out --sha256 $cfg.upstreamSha256
if ($LASTEXITCODE) { throw 'RF APK verification failed' }
```

脚本校验上游 APK 后提取驱动、着色器运行库、C++ 共享运行库和 Vulkan 验证层。模拟器核心由下方源码编译。

## 2. 编译 ARM64 原生库

```powershell
$flags = @(
  '-G', 'Ninja', '-S', $root, '-B', "$out/obj",
  "-DCMAKE_TOOLCHAIN_FILE=$ndk/build/cmake/android.toolchain.cmake",
  '-DANDROID_ABI=arm64-v8a', '-DANDROID_PLATFORM=android-29',
  '-DCMAKE_BUILD_TYPE=Release', '-DANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES=ON',
  '-DENABLE_QT=OFF', '-DENABLE_SDL2=OFF', '-DENABLE_GDBSTUB=OFF',
  '-DENABLE_OPENGL=OFF', '-DENABLE_TESTS=OFF', '-DENABLE_LTO=OFF',
  "-DPython3_EXECUTABLE=$((Get-Command python).Source)"
)
cmake @flags
if ($LASTEXITCODE) { throw 'CMake configuration failed' }
ninja -C "$out/obj" -j 8 citra-android hook_impl main_hook file_redirect_hook gsl_alloc_hook yuv_shared SPIRV-Tools-shared
if ($LASTEXITCODE) { throw 'Native build failed' }
$strip = "$ndk/toolchains/llvm/prebuilt/windows-x86_64/bin/llvm-strip.exe"
Get-ChildItem "$out/obj" -Recurse -File -Filter '*.so' | ForEach-Object {
    & $strip --strip-unneeded -o "$out/prebuilt/arm64-v8a/$($_.Name)" $_.FullName
    if ($LASTEXITCODE) { throw $_.Name }
}
```

## 3. 打包与签名

```powershell
$env:GIT_TAG_NAME = $cfg.versionName -replace '-vanilla$', ''
$env:GITHUB_ACTIONS = 'true'
Push-Location src/android
try {
    .\gradlew.bat :app:packageVanillaRelease "-PprebuiltCore=$out/prebuilt" "-PgpuDriver=$out/gpu.zip" "-PshaderRuntime=$out/runtime"
    if ($LASTEXITCODE) { throw 'Gradle failed' }
} finally { Pop-Location }
$apk = "$root/src/android/app/build/outputs/apk/vanilla/release/app-vanilla-release.apk"
$tools = "$env:ANDROID_HOME/build-tools/35.0.0"
& "$tools/aapt2.exe" dump badging $apk | Select-String '^package:|^native-code:'
```

没有配置发布密钥时，Gradle 默认用调试签名。要维护自己的长期发行版，请使用自己的签名密钥并妥善备份。Compat2 测试包沿用 AOSP 公开 testkey，只用于兼容测试，不能证明发布者身份。将匹配证书和私钥保留在仓库外，通过本地环境变量 `PLUS_CERT`、`PLUS_KEY` 指向各自文件。使用 Android Build Tools 签名并核实结果。

```powershell
$target = "$out/Azahar-RF-Plus-arm64.apk"
& "$tools/apksigner.bat" sign --key $env:PLUS_KEY --cert $env:PLUS_CERT --out $target $apk
if ($LASTEXITCODE) { throw 'Signing failed' }
& "$tools/apksigner.bat" verify --verbose --print-certs $target
if ($LASTEXITCODE) { throw 'Signature verification failed' }
& "$tools/zipalign.exe" -c -P 16 4 $target
if ($LASTEXITCODE) { throw 'Alignment failed' }
Get-FileHash $target -Algorithm SHA256
```

检查证书 SHA-256 与记录一致，包名保持不变，版本号高于设备已安装版本。Gradle 按时间生成 versionCode，新构建的哈希会变化。不要在代码或 APK 中保存 GitHub 令牌。

## 4. 后续更新

1. 运行 `pwsh -File tools/rf-plus/check-update.ps1`。比较 experimental 与已记录的 RF 提交，另查 [发布页](https://github.com/rfandango/azahar-rf/releases) 确认是否为候选版。
2. 首次在新克隆中执行 `git remote add upstream https://github.com/rfandango/azahar-rf.git`。在独立更新分支上，按下节说明应用上游两个提交之间的增量。检查文件加载、系统安装、JNI、Gradle 和子模块的冲突，再同步子模块。
3. 更新 `baseline.json` 的上游提交、发布地址、摘要和版本名，同步修改 `src/android/app/build.gradle.kts` 里的 versionName。仅在需要时移植新的 Plus 变化。重新执行第 1 至 3 节，在 Release 记录实际版本号和 APK 摘要。
4. 在设备上测试覆盖安装、用户目录、游戏内存档、游戏列表、Plus 菜单、驱动和 Mod。确认无回退后，给对应源码提交打新标签，在 Release 上传测试 APK 和 SHA-256 文件。之前的版本保留供对比。降级安装可能受 Android 限制，测试前先备份数据。

本项目通过 GitHub Releases 手动更新。应用内更新器仍指向 RF 上游。

### 以快照为基准更新

本仓库的根提交包含兼容补丁，RF 基线的提交号保存在 baseline.json。后续只需拉取上次和本次的源码，无需下载 RF 全部历史。使用新建的干净分支操作，在下列命令中将 `$next` 设为已核实的完整 RF 提交号。

```powershell
$base = (Get-Content -Raw tools/rf-plus/baseline.json | ConvertFrom-Json).rf
if ($next -notmatch '^[a-f0-9]{40}$' -or $next -eq $base) { throw 'Choose a new RF commit first' }
if (git status --porcelain) { throw 'Start from a clean working tree' }
git fetch upstream --no-tags --depth=1 $base $next
if ($LASTEXITCODE) { throw 'Fetch failed' }
git switch -c "sync-rf-$($next.Substring(0,9))"
if ($LASTEXITCODE) { throw 'Cannot create update branch' }
$delta = Join-Path ([IO.Path]::GetTempPath()) ("rf-" + [guid]::NewGuid().ToString() + ".patch")
git diff --binary --full-index --output=$delta $base $next
if ($LASTEXITCODE) { throw 'Diff failed' }
git apply --3way --index $delta
git status --short
```

如果存在冲突，逐个审阅并解决，再执行 `git submodule sync --recursive` 和 `git submodule update --init --recursive`。此流程只把 RF 新增的差异叠加到本分支，不会重放历史上的全部改动。
