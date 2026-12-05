# LegendBox ROM repository

本仓库包含 [LegendBox](https://github.com/WanliuStudios/LegendBox) 模拟器运行所需的全部 ROM。
开发版本建议直接 `git clone` 本仓库到 `LegendBox.exe` 同级的 `roms/` 目录，
而不是下载带标签的发布包。

LegendBox 专注于 LEGEND（联想启用 Lenovo 之前的品牌）整机的模拟，因此与 LEGEND
机型相关的 BIOS / VGA / 声卡 / 网卡 ROM 是本仓库的重点；其余 ROM 沿用 86Box 的
上游 ROM 集合，以保证通用设备仍可工作。

## 目录结构

```
roms/
  machines/   整机 BIOS（按机型分目录）
  video/      显卡 BIOS
  sound/      声卡 ROM / 固件
  network/    网卡 Boot ROM
  scsi/       SCSI 卡 BIOS
  hdd/        硬盘控制器 ROM
  floppy/     软盘控制器 ROM
  printer/    打印机 ROM
  rtc/        实时时钟 ROM
```

## 使用方式

1. 克隆本仓库，放到可执行文件同级的 `roms` 目录：

   ```bash
   git clone https://github.com/WanliuStudios/LegendBox-roms.git roms
   ```

2. 或在启动参数里指定 ROM 路径：`LegendBox.exe -R <roms 目录>`。

注意：部分 ROM 属于开发分支上的机型/设备，在正式版里不会出现任何效果。如果
某个设备在列表中缺失，请先确认所用的 LegendBox 构建是否支持该设备。

## 贡献 ROM

在提交新 ROM 之前，使用该 ROM 的代码必须已经合入
[LegendBox](https://github.com/WanliuStudios/LegendBox) 仓库。请先提交 LegendBox 的
Pull Request，再在这里提交对应的 ROM；删除同样遵循这一顺序。

如果开发仍在分支上进行，可以先在这里建立对应分支，等上游功能就绪后再合入 master。

## 提交规范

- 不要使用含糊的提交信息。

  **可以接受：**
  - `Add LEGEND Kaitian 2080 BIOS`
  - `Remove ASUS P5B-VM ROM`

  **不可接受：**
  - `Add files via upload`
  - `Romset update`
  - `Delete ROM`

- 新增与删除分成不同的提交。
- 标题不超过 50 个字符；确实需要长说明时，把细节写进提交正文。

## 版权与许可

本仓库中的文件均为各自权利人的财产，出于**历史保存**的目的在此提供，不代表任何
授权分发。各文件版权归其原始权利人之所有，见仓库根目录的 `LICENSE`。
模拟器本体 LegendBox 以 GPLv2 或更高版本发布，但**不涵盖**本仓库的 ROM 内容。

## Bochs VBE BIOS 的许可

Bochs VBE BIOS 来自 [bochs-emu/VGABIOS](https://github.com/bochs-emu/VGABIOS)，
以 LGPLv2.1 授权。
