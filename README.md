<p align="center">
  <a href="https://www.springing.top" target="blank">
    <img src="images/logo.png" alt="Logo" width="156" height="156">
  </a>
  <h2 align="center" style="font-weight: 600">Spring-Superstar</h2>
  <p align="center">
    学习通在线刷课脚本 超星 学习通 云端刷课
  </p>
</p>

本项目宗旨是帮助大学生们解放双手，根据教程操作后就可以完成刷课，简单易懂，仅需手机就可以使用

>如果本项目对希望各位同学们给本仓库点一个免费的Star或者给小春子点一个Follow 谢谢大家！

![截图](/images/star.png)

## 用前必读必读！
默认fork仓库之后是公开的状态，也就是说你的账号和密码是处于一个明文状态！！很危险！！建议把仓库权限改为私有

之前本仓库就因为明文账号密码泄露导致一些同学账号被盗拿来恶作剧(不得不说世界上还是坏人多)，故提前在此说明，希望大家周知

## 快速开始

<a href="https://blog.springing.top/p/20241119/" target="blank">点击我查看操作说明</a>

<a href="https://github.com/Samueli924/chaoxing" target="blank">灵感来源</a>

## 并发说明

默认同时放 12 个视频，由两个参数控制：

| 参数 | 配置文件键 | 默认 | 含义 |
|---|---|---|---|
| `-j` / `--jobs` | `[common] jobs` | `12` | 同时处理的**章节数** |
| `--video-jobs` | `[common] video_jobs` | `12` | **全局**同时播放的视频数上限，所有课程/章节/任务点共享 |

- `--video-jobs` 是硬上限：即使一个章节里有多个视频任务点，同时播放的视频也不会超过这个数，避免触发超星的 403/验证码。
- 章节未开启（任务点被前面的章节锁住）时不再快速重试 5 次就放弃，而是按 15s/30s/60s/120s/180s 指数退避，最多 12 次。
- 12 路并发在 2 倍速下进度上报会排队，如果频繁出现 403，把 `--video-jobs` 降到 6~8 更稳。

## 赞助
>如果觉着代码对你有帮助，可以赞赏一下开发者

![截图](/images/reward.jpg)
