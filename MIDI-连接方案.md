# MIDI 连接方案

## 双连接架构

电钢琴有两种主流连接方式，我们的方案都支持：

| 方式 | 协议 | 适配器 | 延迟 |
|------|------|--------|------|
| **蓝牙 BLE** | MIDI over BLE (Apple MIDI BLE spec) | flutter_midi_command | ~30-50ms |
| **USB OTG** | USB MIDI Class Compliant | usb_serial | ~5-10ms |

### MidiService 设计

```dart
class MidiService {
  // 单例模式
  static final MidiService _instance = MidiService._internal();
  factory MidiService() => _instance;

  // 统一事件流（无论 BLE 还是 USB）
  Stream<MidiEvent> get midiStream => _midiStreamController.stream;

  // 连接状态流
  Stream<MidiConnectionState> get connectionState => ...;

  // 连接/断开
  Future<bool> connect(MidiDevice device);
  void disconnect();
  Future<bool> autoConnect();
}
```

**关键设计决策**：BLE 和 USB 的事件格式不同，统一转换为 `MidiEvent` 后通过同一个 `Stream` 分发。上层代码不需要关心底层连接方式。

---

## BLE 连接的坑

### 问题：stopScanningForBluetoothDevices() 清空设备列表

**现象**：扫描完成后调用 `stopScanningForBluetoothDevices()` 想节省电量，结果设备列表被清空，连接时找不到设备。

**根因**：`flutter_midi_command` 内部在停止扫描时会清空已发现设备的 Map。

**解决方案**：扫描完成后不主动停止，保持扫描运行直到：
- 连接成功 → 停止扫描
- 连接失败/超时 → 继续扫描
- 用户退出页面 → 停止扫描

### 问题：设备引用失效

**现象**：扫描期间拿到的 `MidiDevice` 对象，在延迟几秒后用于连接时变成 null。

**根因**：插件内部设备引用在扫描状态变化时可能被 GC 或替换。

**解决方案**：
1. 扫描期间缓存原始设备引用 Map
2. 连接时优先从缓存中查找
3. 添加 15 秒连接超时
4. 防重复点击（连接中不允许再次点击）

---

## 自动连接

### 流程

```
App 启动 → SplashPage 登录成功
    → 后台触发 MidiService.autoConnect()
        → 加载已知设备列表 (SharedPreferences)
        → 扫描所有设备 (BLE + USB)
        → 匹配已知设备 → 自动连接最近连接过的
        → 连接成功 → 保存到已知设备
```

### 已知设备存储

```json
{
  "midi_known_devices": [
    {
      "name": "Yamaha P-125",
      "type": "bluetooth",
      "lastConnected": "2026-03-22T03:00:00Z"
    }
  ]
}
```

最多保留 10 个已知设备，按最近连接时间排序，优先连接最新的。

### 设备列表页优化

- **进入页面时**：已连接设备置顶（绿色卡片 + 断开按钮），下方显示扫描到的其他设备
- **扫描缓存**：30 秒内重复调用 `scanAllDevices()` 返回缓存结果，避免重复扫描
- **已连接时不自动扫描**：直接显示状态，点刷新才重新扫描

---

## USB MIDI 协议

USB MIDI 使用 4 字节包格式：

```
[Cable Number | Code Index Number, MIDI_0, MIDI_1, MIDI_2]
```

常见消息的 CIN 映射：
- Note On (3字节): CIN = 0x9
- Note Off (3字节): CIN = 0x8
- Control Change (3字节): CIN = 0xB
- Program Change (2字节): CIN = 0xC → 第4字节填 0x00
