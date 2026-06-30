# 10 学习资源索引

本页整理学生在实训中需要查阅的核心资源。优先阅读官方资料，再参考博客或视频。

## 芯片与模块

### ADS1292R

- TI 产品页: https://www.ti.com/product/ADS1292R
- ADS1292R datasheet: https://www.ti.com/lit/ds/symlink/ads1292r.pdf

重点阅读：

- Pin configuration。
- SPI interface。
- Register map。
- Data format。
- Lead-off detection。
- Recommended operating conditions。

### MAX30102

- Analog Devices 产品页: https://www.analog.com/en/products/max30102.html
- MAX30102 datasheet: https://www.analog.com/media/en/technical-documentation/data-sheets/MAX30102.pdf

重点阅读：

- I2C interface。
- FIFO operation。
- SpO2 mode。
- LED pulse amplitude。
- Sample rate。
- ADC range。
- Interrupt status。

## STM32 工具链

- STM32CubeMX: https://www.st.com/en/development-tools/stm32cubemx.html
- STM32CubeCLT: https://www.st.com/en/development-tools/stm32cubeclt.html
- STM32 VS Code Extension: https://marketplace.visualstudio.com/items?itemName=stmicroelectronics.stm32-vscode-extension

重点掌握：

- `.ioc` 工程配置文件。
- HAL 外设句柄。
- `USER CODE BEGIN` 和 `USER CODE END`。
- 中断回调函数。
- DMA 与阻塞式读取的差异。
- VS Code 断点调试。

## 上位机

- pySerial: https://pyserial.readthedocs.io/
- pyqtgraph: https://pyqtgraph.readthedocs.io/

重点掌握：

- 串口打开、读取、关闭。
- 文本协议解析。
- 实时绘图刷新率。
- 固定长度数据缓存。
- CSV 保存和回放。

## 立创EDA

- EasyEDA Pro 文档: https://prodocs.easyeda.com/

重点掌握：

- 原理图符号。
- PCB 封装。
- 网络名。
- ERC 和 DRC。
- BOM 导出。
- Gerber 导出。

## 生理信号与算法关键词

主线关键词：

- ECG R peak detection。
- PPG peak detection。
- Pulse oximetry。
- SpO2 ratio of ratios。
- Red and infrared PPG。
- Motion artifact in PPG。
- Biomedical signal filtering。

进阶关键词：

- PPG foot point detection。
- Pulse arrival time。
- Pulse transit time。
- Cuffless blood pressure estimation。
- Individual calibration。

阅读时重点判断：

- 研究是否用于临床测量，还是只做教学估计或趋势分析。
- 是否需要个体标定。
- 数据集采集条件是否与本项目相似。
- 算法是否适合在 STM32 上实时运行。

