# 两个 Defender Control，都叫 v2.1

整理旧软件时翻出三个文件，主程序没了，倒是留下了两张名片。

`ReadMe.txt` 开头写着 **BlueLife、Velociraptor**，下面是 `www.sordum.org`。`dControl.ini` 的头两行也留下了同一个网址，还写明了生成它的程序和版本。顺着这两条线索，找到了 [Sordum 的 Defender Control v2.1](https://www.sordum.org/9480/defender-control-v2-1/)。

再去 GitHub 一搜，巧了，[pgkt04 的项目](https://github.com/pgkt04/defender-control/releases/tag/v2.1)也叫 Defender Control，连版本号都是 v2.1。难道当年那个小工具后来开源了？

## 答案藏在 v1.0 里

翻到 [pgkt04 在 v1.0 时写的 README](https://github.com/pgkt04/defender-control/blob/v1.0/README.md)，作者开篇就提到了当时很流行的 Sordum 工具，接着解释了自己为什么另写一个开源版本。

那开源版是在 Sordum 停更后才出现的吗？把两边的发布记录放在一起，时间就对上了。

| 日期 | 发生了什么 |
| --- | --- |
| 2021-07-22 | pgkt04 发布了[开源项目的 v1.0](https://github.com/pgkt04/defender-control/releases/tag/v1.0)。 |
| 2022-03-01 | Sordum 发布了 [v2.1](https://www.sordum.org/9480/defender-control-v2-1/)，也就是这次收藏的版本。 |
| 2022-10-04 | Sordum 团队在[官网评论区宣布停更](https://www.sordum.org/9480/defender-control-v2-1/#comment-36149)。 |
| 2026-11-27 | 四年多后，pgkt04 的项目也发布了 [v2.1](https://github.com/pgkt04/defender-control/releases/tag/v2.1)。 |

<sub>GitHub 发布日期按 UTC 记录，Sordum 日期沿用官网标注。</sub>

开源版问世时，Sordum 那一版还在更新。两个项目并行过一段时间，后来才撞上了同一个版本号。pgkt04 的实现采用 [MIT 许可](https://github.com/pgkt04/defender-control/blob/v2.1/LICENSE)。Sordum 则在[免费软件许可](https://www.sordum.org/eula/)中写明不提供源码。

给以后翻收藏夹的自己留个提醒，文件夹名里记得加上作者。光写 `Defender Control v2.1`，隔几年还得再考古一遍。

---

## 收藏卡 · Sordum / Defender Control / v2.1

**发布于 2022-03-01** · [原始出处](https://www.sordum.org/9480/defender-control-v2-1/) · 本页仅记录出处和校验值，未收录软件包。

### 官方公布的 SHA-256

主程序 `dControl.exe` 的校验值引自 Sordum 版本页。留存文件里缺少主程序，所以这条记录只能供比对。

```text
1ef6c1a4dfdc39b63bfe650ca81ab89510de6c0d3d7c608ac5be80033e559326  dControl.exe
```

### 留存文件的 SHA-256

以下数值取自这次留存的三个文件，可用来识别相同副本。Sordum 版本页没有列出这三个文件的校验值。

```text
8e9a84da243905685ca77b6ef71841e610b88b7963d4de59f6dcbdd1621ecacd  dControl.ini
af42a17d428c8e9d6f4a6d3393ec268f4d12bbfd01a897d87275482a45c847e9  Defender_Settings.vbs
d3b0219253a58ccb394559751299bd16dba1120e02cb11571c3b6a085b1027f8  ReadMe.txt
```
