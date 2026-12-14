<div align="center">
  <img src="web/icons/Icon-192.png" width="96" height="96" alt="禾序 Hexu 应用图标" />

  <h1>禾序 · Hexu（南财校园助手）</h1>

  <p>
    <strong>为南京财经大学学生打造的独立校园 App —— 把教务课表、校园服务、学业日历与课程资料收拢在一起。</strong>
  </p>

  <p>
    <a href="https://github.com/LexianLix/hexu-updates/releases/latest"><img src="https://img.shields.io/github/v/release/LexianLix/hexu-updates?style=flat-square&color=2B7A58&label=Release" alt="Latest Release" /></a>
    <a href="https://github.com/LexianLix/hexu-updates/releases"><img src="https://img.shields.io/github/downloads/LexianLix/hexu-updates/total?style=flat-square&color=201E1D&label=Downloads" alt="Downloads" /></a>
    <img src="https://img.shields.io/badge/Android-7.0%2B%20(arm64--v8a)-1A636E?style=flat-square&logo=android&logoColor=white" alt="Android 7.0+" />
    <img src="https://img.shields.io/badge/Built%20with-Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
  </p>

  <p>
    <a href="https://myhexu.xyz/#download"><strong>官网极速下载</strong></a> ·
    <a href="https://github.com/LexianLix/hexu-updates/releases/latest">GitHub APK</a> ·
    <a href="https://github.com/LexianLix/hexu-materials">学习资料库</a> ·
    <a href="https://github.com/LexianLix/hexu-updates/issues">问题反馈</a> ·
    <a href="https://myhexu.xyz/">作者主页</a>
  </p>
</div>

---

## 核心功能

| 场景 | 主要能力 |
| :--- | :--- |
| **上课与考试** | 一键同步教务课表，查看周课表、调课记录、考试安排与学期成绩/学分/绩点；Android 16 支持实时上课胶囊与桌面课表微件。 |
| **课程学习资料** | 联动 [hexu-materials](https://github.com/LexianLix/hexu-materials) 按课程筛选精编复习笔记与模拟卷，支持下载、收藏、评论及本地投稿审核上架。 |
| **校园生活服务** | 校方公告、班车时刻、仙林校区地图与馆藏查询；应用内快捷直达空教室、第二课堂、校园卡与宿舍电费，支持取件条码自动提亮与恢复。 |
| **学业日历与专注** | 统一管理课程、考试、待办、备忘录、倒数日与专注计时，支持到期提醒、系统日历导出与蓝牙近场交换。 |

---

## 下载与更新

| 渠道 | 入口 | 说明 |
| :--- | :--- | :--- |
| **官网直链（推荐）** | [myhexu.xyz/#download](https://myhexu.xyz/#download) | 国内加速节点，手机扫码/直下即装 |
| **GitHub Releases** | [最新版本页](https://github.com/LexianLix/hexu-updates/releases/latest) | 下载 `hexu-v<版本>-android-arm64-v8a.apk`（Android 7.0+） |
| **应用内自动更新** | **设置 → 应用更新** | 自动读取 [`update.json`](update.json) 并校验 SHA-256 完整性与签名覆盖安装 |

---

## 仓库用途与问题反馈

本仓库用于公开发布 **禾序 Android 正式安装包**、维护应用内更新清单 [`update.json`](update.json) 以及收集同学的 Bug 反馈与功能建议。

- 涉及个人教务与校园数据的功能均通过校方官方页面登录鉴权，课表、待办与备忘录优先保存在本机加密存储中。
- 提交 [GitHub Issue](https://github.com/LexianLix/hexu-updates/issues/new) 时，请附上应用版本号、手机型号与复现步骤，**并务必遮挡截图中的姓名、学号与隐私信息**。

---

## 致谢

界面与轻透玻璃动效设计参考 [漫匣 Manxia](https://github.com/LexianLix/manxia)，字体采用 [Noto Sans SC](https://github.com/google/fonts/tree/main/ofl/notosanssc)，基于 [Flutter](https://flutter.dev/) 构建。

---

<p align="center">
  <strong><a href="https://myhexu.xyz/">Lexian</a> 独立作品矩阵</strong><br/>
  <sub>桌面工作台 &amp; 开源教材：</sub>
  <a href="https://github.com/LexianLix/Codara">构川 Codara</a> ·
  <a href="https://github.com/LexianLix/foliora">阅屿 Foliora</a> ·
  <a href="https://github.com/LexianLix/neiora">邻栖 Neiora</a> ·
  <a href="https://github.com/LexianLix/OpenCS-Textbooks">知序 OpenCS</a> ·
  <a href="https://github.com/LexianLix/asteria">Asteria</a><br/>
  <sub>移动应用 &amp; 声场：</sub>
  <a href="https://github.com/LexianLix/ondune">音潋 Ondune</a> ·
  <a href="https://github.com/LexianLix/manxia">漫匣 Manxia</a> ·
  <a href="https://github.com/LexianLix/echora">聆汐 Echora</a> ·
  <a href="https://myhexu.xyz/hexu/">禾序 Hexu</a><br/>
  <sub>AI 工程系统：</sub>
  <a href="https://github.com/LexianLix/PromptMesh">PromptMesh</a> ·
  <a href="https://github.com/LexianLix/CodeVoyager">CodeVoyager</a>
</p>
