# P213 价签网页工具（GitHub Pages 版）

这个文件夹就是**可以直接拖到 GitHub 上的成品**：上传后打开一个 https 网址，手机/电脑都能用（手机只支持蓝牙控制，串口刷机只能在电脑上）。

包含 4 个页面：

| 文件 | 作用 | 平台 |
| --- | --- | --- |
| `index.html` | 蓝牙控制台：图片模式 / 日历 / 时钟、上传图片、编辑器、日志 | 电脑 Chrome/Edge、安卓 Chrome |
| `uart_flasher.html` | 串口刷机（刷 `ATC_Paper.bin`） | **仅电脑** |
| `serial_log.html` | 串口日志查看 | **仅电脑** |
| `ATC_TLSR_PaperBLEcontrol.html` | 上游原始 BLE 调试台（读 Flash、裸发命令） | 电脑 |

---

## 一、发布到 GitHub Pages（5 分钟，免费）

1. 打开 <https://github.com/new>，仓库名填 **`p213-tools`**（随便起），选 **Public**，点 Create。
2. 在新仓库页面点 **uploading an existing file**，把本文件夹里的
   `index.html`、`uart_flasher.html`、`serial_log.html`、`ATC_TLSR_PaperBLEcontrol.html`、`js/` **全部拖进去**，
   点 **Commit changes**。
3. 进仓库的 **Settings → Pages**：
   - *Source*：`Deploy from a branch`
   - *Branch*：`main` / `(root)`
   - 点 **Save**
4. 等 1~2 分钟，刷新 Settings → Pages，会显示：

   ```
   Your site is live at https://<你的用户名>.github.io/p213-tools/
   ```

5. 打开这个网址就是控制台。手机上也打开同一个网址即可（安卓 Chrome 支持蓝牙）。

---

## 二、为什么必须用网址，而不是 QQ 发的文件

- **手机**：QQ 传过来的是 `content://` 链接，浏览器把它当成“不可信来源”，直接禁用 Web Bluetooth → 页面能打开但连不上设备。换成 `https://` 就正常了（GitHub Pages 自带 https）。
- **电脑**：`file://` 打开 `uart_flasher.html` 时，串口刷机可以用；但用本地服务（`http://localhost`）更稳。
  想本地起服务就用仓库里的 `打开控制页.bat`。

## 三、手机 / 电脑能做什么

| 功能 | 电脑 Chrome/Edge | 安卓 Chrome | iPhone |
| --- | --- | --- | --- |
| 蓝牙控制（日历/时钟/上传图片） | ✅ | ✅ | ❌（iOS 不支持 Web Bluetooth） |
| 串口刷机 / 看串口日志 | ✅ | ❌ | ❌ |

---

## 四、注意

- 刷机需要先把 **RTS→RST** 飞线接好（或手动复位时按住不放）。
- 串口刷机按钮初始显示 **Open**；点一次变 **Close**（表示已连接），再点一次是断开。
- 这个仓库只是静态页面，不含任何固件；固件请从本地 `Firmware/ATC_Paper.bin` 选择上传。
