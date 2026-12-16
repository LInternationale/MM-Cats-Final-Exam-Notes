# 猫氏期末复习笔记

本仓库收录 M. M. Cat 物理课程手写笔记的 LaTeX 源码。各门课程的整本笔记 PDF 通过 [GitHub Releases](https://github.com/LInternationale/MM-Cats-Final-Exam-Notes/releases) 发布。

| 课程 | 收录内容 | 文件 |
| --- | --- | --- |
| 信息光学 | 二维傅立叶分析、标量衍射理论、光学成像系统的传递函数、空间与时间相干性、光学全息、阿贝成像与空间滤波。含期中小测验和实验补充，书末附 39 道习题及参考答案。 | [第 1–6 章 LaTeX 源码](Publication/information-optics/main.tex) · [信息光学.pdf](https://github.com/LInternationale/MM-Cats-Final-Exam-Notes/releases/download/Winter.2026.1.1/information-optics.pdf) |
| 激光原理 | 激光的基本原理、开放式光腔、场和物质的共振相互作用、激光的振荡特性、模式选择、调 Q 与锁模。正文保留两套小测，书末附 242 道习题及参考答案。 | [第 1–4、6 章 LaTeX 源码](Publication/laser-physics/main.tex) · [激光原理.pdf](https://github.com/LInternationale/MM-Cats-Final-Exam-Notes/releases/download/Winter.2026.2.0/laser-physics.pdf) |
| 固体物理 | 已建排版框架，正文待录入 | [LaTeX 源码](Publication/solid-state-physics/main.tex) |

## 本地编译

安装带有中文支持的 TeX Live 和 `latexmk` 后，从仓库根目录运行以下命令即可生成信息光学笔记。其余课程可在对应目录使用同一条编译命令。

```sh
cd Publication/information-optics
latexmk -xelatex main.tex
```

编译生成的 `main.pdf` 位于课程目录中。

## 许可

本仓库采用知识共享「署名－非商业性使用－相同方式共享 4.0 国际」许可协议。详见 [LICENCE](LICENCE)。
