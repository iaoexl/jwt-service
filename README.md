# JWT令牌服务（JwtService）

> 在某能耗系统的对接测试中，采用了 `JWT令牌` 进行安全认证。原版 [JwtService.java](java/JwtService.java) 脚本依赖复杂的 Java 运行环境，且需额外加载 [java-jwt-3.4.0.jar](java/java-jwt-3.4.0.jar) 依赖库，部署成本较高。
> 
> [main.py](src/main.py)  脚本在Windows环境中运行、测试，适配 [Python 3.14](https://www.python.org/downloads/release/python-31410/)（兼容 3.10+），已在 Python 3.14.10 + PyJWT 2.15.1 下验证。运行时需要将 `src/config.example.ini` 重命名为 `src/config.ini`

```cmd
cd src
copy config.example.ini config.ini
```

## 安装依赖
``` bash
pip install -r requirements.txt
```

## notepad++ 运行python脚本

在 Notepad++ 的“运行 → 运行”对话框中输入以下命令并保存：

```cmd
cmd /k cd /d "$(CURRENT_DIRECTORY)" && python -u "$(FULL_CURRENT_PATH)"
```

- `python -u` 关闭输出缓冲，确保结果立即显示。
- `cmd /k` 保留控制台窗口；不要再追加 `& pause` 或 `& exit`，否则只剩“请按任意键继续…”或窗口立即关闭。
- 若使用 NppExec 插件，命令为：`npp_console 1 | python -u "$(FULL_CURRENT_PATH)"`。
- 修改 Notepad++ 运行命令后需重启 Notepad++ 才能生效（退出时 Notepad++ 会回写 `shortcuts.xml`）。
- 脚本本身不再等待回车；测试密钥长度不足的 PyJWT 警告已过滤，生产环境请改用至少 32 字节密钥。

## 代码推送与镜像同步说明

本项目的代码推送流程如下：

```text
本地代码 → AtomGit → 自动镜像同步 → 腾讯云 CNB / GitHub / Gitee
```

## 你可以在这些地方找到我 (Find Me Here)

<p align="center">
  <a href="https://gitcode.com/techtest/JwtService.git" target="_blank" rel="noopener">
    <img src="images/6e5e33151cf7d4b69bc75e984af332d9.png" width="18" height="18" alt="GitCode">&nbsp;GitCode
  </a>
  <span style="color: #999;">&nbsp;/&nbsp;</span>
  <a href="https://atomgit.com/techtest/JwtService.git" target="_blank" rel="noopener">&nbsp;AtomGit
  </a>
  &nbsp;&nbsp;
  <a href="https://cnb.cool/iaoexl/techtest/JwtService.git" target="_blank" rel="noopener">
    <img src="images/204dc4444f152572ee9977c2ee15b1e4.png" width="18" height="18" alt="腾讯云 CNB">&nbsp;腾讯云 CNB
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/iaoexl/JwtService.git" target="_blank" rel="noopener">
    <img src="images/c31718c62908f5248d95dff0fe0c96f7.png" width="18" height="18" alt="GitHub">&nbsp;GitHub
  </a>
  &nbsp;&nbsp;
  <a href="https://gitee.com/techtest/JwtService.git" target="_blank" rel="noopener">
    <img src="images/2765d9743c9a0ddfdf7a9bd9df4cab82.png" width="18" height="18" alt="Gitee">&nbsp;Gitee
  </a>
</p>

<!--
## 支持这个项目（Support This Project）

如果这个项目对你有帮助，欢迎[赞助支持](SPONSOR.md)。
-->