# HEART SYNC - 实时心率预测监测系统
基于 Web Bluetooth API 与 Three.js 实现的**低延迟实时心率可视化监测页面**，支持蓝牙心率设备直连、本地心跳预测、3D 粒子心脏动效、ECG 波形实时渲染。

## 核心特性
- 蓝牙 BLE 心率设备实时连接与数据读取
- 本地心跳预测算法，降低视觉延迟，动画更丝滑
- 3D 粒子心脏 + ECG 心电波形双视觉展示
- 移动端自适应优化（心脏自动缩小、无裁切）
- 心率上下限报警、声音/震动提醒
- 健康报告生成、多视图切换
- 页面启动强制免责提示（仅供娱乐）
- 心跳音默认关闭，支持手动开关

---

# 🔌 重点：传输协议与数据通信机制
本项目**严格遵循蓝牙 BLE 官方标准协议**，使用通用属性规范 **GATT（Generic Attribute Profile）** 与心率设备进行数据交互，是行业标准的健康设备通信方案。

##  通信协议标准
- 通信类型：**BLE 蓝牙低功耗协议**
- 上层规范：**GATT 服务与特征值模型**
- 应用场景：心率带、心率手表、健身设备等蓝牙心率外设

##  核心 GATT 服务
项目使用蓝牙 SIG 官方定义的 **心率服务（Heart Rate Service）**
- **服务 UUID**：`heart_rate`
  完整 128 位 UUID：`0000180D-0000-1000-8000-00805F9B34FB`

##  核心数据特征值
心率数据通过以下特征值主动推送：
- **特征值 UUID**：`heart_rate_measurement`
  完整 128 位 UUID：`00002A37-0000-1000-8000-00805F9B34FB`

## 4. 数据帧解析规则（关键协议逻辑）
设备推送的二进制数据格式：
1. **第 0 字节 = 标志位**
   - 位 0 = 0：心率值为 **8 位无符号整数（uint8）**
   - 位 0 = 1：心率值为 **16 位无符号整数（uint16）**
2. **第 1 字节 / 第 1~2 字节 = 实际心率 BPM**

项目中解析代码：
```js
const bpm = (val.getUint8(0) & 1) === 0 
  ? val.getUint8(1) 
  : val.getUint16(1, true);
```

##  传输方式
- 使用 **Notification 主动推送模式**
- 设备有新心率时**立即推送**，无需轮询
- 超低延迟，适合实时监测与动画同步

##  本地低延迟预测优化（项目亮点）
为解决蓝牙传输微小延迟，项目实现：
1. 根据实时 BPM 计算心跳间隔：`beatInterval = 60000 / bpm`
2. 本地按时间自动触发心跳动画与音效
3. 视觉与真实心率**1:1 同步**，无卡顿、无延迟

---

# 技术栈
- HTML5 / CSS3 / JavaScript ES6+
- Web Bluetooth API（BLE 心率协议）
- Three.js（3D 粒子心脏渲染）
- Canvas 2D（ECG 心电波形绘制）
- Web Audio API（心跳音/报警音效）



# 项目预览
## 桌面端效果
![心率监测桌面端预览](https://mfis.one/heartrate/heart-sync-desktop.png "桌面端 3D 心脏+ECG 波形效果")

## 网页使用
Go to https://mfis.one/heartrate/


#Develop By:
![MatrixFive Studio](https://mfis.one/heartrate/MatrixFiveStudio.png "MatrixFive Studio")

