# Kinova Gen3 机械臂平台使用手册

> 适用：Kinova Gen3 7DoF + Intel RealSense D435i（双相机）+ 知行 CTAG2F120S 夹爪。  
> 本手册合并了"交接说明"与"实验操作流程"，一份看完即可上手：配置 → 开关机 → 采集/评测 → 排障。  
> 全文只用命令行（终端脚本 + ROS2 命令），不依赖任何图形界面；所有与本机相关的地址、路径都用变量表示，按第 2 节填好后即可直接复制执行。

---

## 1. 平台组成与连接关系

| 角色    | 型号                                   | 接口                      |
| ----- | ------------------------------------ | ----------------------- |
| 机械臂   | Kinova Gen3，7 自由度                    | 以太网，Kortex 控制器          |
| 腕部相机  | Intel RealSense D435i（装在末端）          | USB 3.x                 |
| 固定相机  | Intel RealSense D435i（桌面外侧俯视 35–45°） | USB 3.x                 |
| 夹爪    | 知行 CTAG2F120S，行程 120 mm              | Modbus RTU（USB 转 485）   |
| 遥操作输入 | 3Dconnexion SpaceMouse               | USB（Linux 识别为 joystick） |
| 上位机   | Ubuntu + ROS2 Humble                 | —                       |

数据流：相机与 SpaceMouse 进上位机 → 上位机通过 ROS2 发布笛卡尔速度指令驱动机械臂、通过 Modbus 驱动夹爪 → 策略推理在本机或另一台 GPU 机器上以服务形式提供，由采集程序调用。

```
相机(腕/固定) ┐
SpaceMouse   ─┼→ 上位机(采集程序) ─→ ROS2 /twist_controller/commands ─→ Gen3
夹爪(Modbus) ┘        │
                      └─→ 策略服务 ─→ 动作指令回填
```

---

## 2. 现场填写：开跑前先填这几个变量

把下面的内容填好写进 `~/.bashrc` 或每次开终端时执行。**本手册所有命令都依赖这几个变量。**

```bash
# 1) 机械臂 IP（Kinova 出厂默认 192.168.1.10；改动过则以现场为准）
export ROBOT_IP="192.168.1.10"

# 2) 代码根目录（本项目所在位置）
export ROOT="$HOME/code/AI/InterActFlow"

# 3) 采集数据根目录（与配置文件里 dataset.root 一致）
export DATA_ROOT="$ROOT/datasets/data"

# 4) 夹爪串口（换 USB 口会变，用 ls /dev/ttyUSB* 确认）
export GRIPPER_PORT="/dev/ttyUSB0"

# 5) 策略服务地址（由部署策略的人提供）
export POLICY_A="http://<主机>:8000/act"
export POLICY_B="http://<主机>:8001/act"

# 6) 两台相机序列号（用 4.2 的命令读出来再填；写反=画面串台，整批数据作废）
export WRIST_SN="<腕部相机序列号>"
export FIXED_SN="<固定相机序列号>"
```

现场核对表（交接时逐项填，填不出来说明东西没交接完整）：

| 项           | 值      | 怎么确认                                          |
| ----------- | ------ | --------------------------------------------- |
| 机械臂 IP      |        | `ping $ROBOT_IP`                              |
| ROS2 发行版    | Humble | `echo $ROS_DISTRO`                            |
| Kortex 工作空间 |        | `ls ~/code/ros2_kortex_ws/install/setup.bash` |
| 腕部相机序列号     |        | 见 4.2 节命令                                     |
| 固定相机序列号     |        | 同上                                            |
| 夹爪串口        |        | `ls -l /dev/ttyUSB*`                          |
| 策略服务地址      |        | 由部署方提供，`nc -vz 主机 端口` 能通                    |

---

## 3. 官方资源（只列这三个硬件的上游仓库）

| 组件             | 仓库 / 来源                                                     | 用途                                                            |
| -------------- | ----------------------------------------------------------- | ------------------------------------------------------------- |
| 机械臂 ROS2 驱动    | `https://github.com/Kinovarobotics/ros2_kortex`             | `kortex_bringup`、`twist_controller`；ROS2 Humble 用 `humble` 分支 |
| Kortex API 与示例 | `https://github.com/Kinovarobotics/Kinova-kortex2_Gen3_G3L` | 底层 API、代码示例、协议说明                                              |
| 相机 ROS2 驱动     | `https://github.com/IntelRealSense/realsense-ros`           | `realsense2_camera` 节点                                        |
| 相机 SDK         | `https://github.com/IntelRealSense/librealsense`            | `pyrealsense2` 即由此构建                                          |
| 夹爪             | 厂家官网 `changingtek.com`（知行机器人），**无官方 GitHub 仓库**             | 型号 CTAG2F120S，Modbus RTU 寄存器表与 SDK 需向厂家索取                     |
| Modbus 客户端库    | `https://github.com/pymodbus-dev/pymodbus`                  | 夹爪通信依赖                                                        |

> 夹爪没有公开代码仓库，寄存器地址、使能位、位置/力矩单位都必须以厂家手册为准。项目里的 `modbus_gripper.py` 已按手册实现，换型号时不要照抄寄存器。

---

## 4. 首次配置

### 4.1 ROS2 与机械臂驱动

```bash
# 安装 ROS2 Humble 后，装驱动（推荐二进制）
sudo apt install ros-$ROS_DISTRO-kortex-bringup

# 或从源码编译
export COLCON_WS=~/code/ros2_kortex_ws
mkdir -p $COLCON_WS/src && cd $COLCON_WS
git clone -b humble --single-branch https://github.com/Kinovarobotics/ros2_kortex.git src/ros2_kortex
vcs import src --skip-existing --input src/ros2_kortex/ros2_kortex.$ROS_DISTRO.repos
rosdep install --ignore-src --from-paths src -y -r
colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release --parallel-workers 3
```

记录环境入口（建议写成一个 `setup_robot.sh`，所有终端 source 它）：

```bash
# ~/code/robot_env/setup_robot.sh
source /opt/ros/humble/setup.bash
source ~/code/ros2_kortex_ws/install/setup.bash
export ROS_DOMAIN_ID=0
```

**这个文件一定要跟着交接走**，缺了它后面所有命令都会静默失败。

### 4.2 相机

```bash
sudo apt install ros-$ROS_DISTRO-realsense2-camera
# 查看两台相机序列号，记进配置
python3 -c "import pyrealsense2 as rs; [print(d.get_info(rs.camera_info.serial_number)) for d in rs.context().query_devices()]"
```

两台相机都要插 USB 3.x（`lsusb -t` 中显示 `5000M`）。插在 USB 2.0 口或 Hub 上会导致首帧超时、深度流断开。

### 4.3 Python 环境

```bash
cd $ROOT
python3 -m venv .venv && source .venv/bin/activate
pip install -r kinova_vla_collect/requirements.txt
python -c "import pyrealsense2, rclpy, pymodbus, serial, numpy; print('ok')"
```

**必须用项目虚拟环境**。系统 python 没有 `pyrealsense2`，会直接报 `ModuleNotFoundError`。

### 4.4 设备权限

```bash
sudo usermod -aG dialout $USER        # 串口（夹爪）
```

RealSense 与 SpaceMouse 按发行版的 udev 规则安装；SpaceMouse 在 Linux 上稳定路径是 `/dev/input/by-id/*3Dconnexion*-joystick`。不要用 `chmod a+rw /dev/hidraw*` 这种方式图省事，它会同时放开键盘等所有 HID 设备。

### 4.5 实时调度（长时间运行必需）

```bash
cd $ROOT/kinova_vla_collect && sudo scripts/configure_ros2_realtime.sh
```

执行后**注销并重新登录**。验证方法：新终端里 `ulimit -r` 应大于 0，且 `ros2 control list_controllers` 长时间运行不再周期性报超时。未启用也能跑，但高负载下容易出现控制器周期超时。

---

## 5. 开机流程

### 5.1 上电顺序

1. 确认急停松开、工作区无人手无线缆。
2. 机械臂控制箱上电，等待 Kortex 自检完成（约 1–2 分钟，指示灯稳定）。
3. 上位机网卡设在与机械臂同网段，`ping $ROBOT_IP` 有回包。
4. 双相机 USB 3.x、夹爪串口、SpaceMouse 接收器依次插好。
5. 最后启动软件。

### 5.2 环境与自检

```bash
source ~/code/robot_env/setup_robot.sh

ping -c 3 $ROBOT_IP
ls -l $GRIPPER_PORT
ls -l /dev/input/by-id/*3Dconnexion*-joystick
df -h $ROOT            # 采集前确保有足够空间
```

### 5.3 启动机械臂驱动

```bash
ros2 launch kortex_bringup gen3.launch.py \
  robot_ip:=$ROBOT_IP dof:=7 \
  use_internal_bus_gripper_comm:=false \
  robot_controller:=twist_controller \
  robot_pos_controller:=joint_trajectory_controller \
  robot_velocity_controller:=joint_velocity_controller \
  launch_rviz:=false
```

验收（新终端）：

```bash
ros2 control list_controllers
ros2 topic echo /joint_states --once
```

期望 `twist_controller` 与 `joint_state_broadcaster` 为 `active`，`/joint_states` 有消息。

**后台只能有一个 Kortex 实例**，重复启动会互相抢控制器，表现为"怎么切都到不了 active"。清场：`pgrep -af kortex`。

### 5.4 启动前的外设确认

驱动起来之后，**先确认外设都正常，再进入采集或评测**。三条命令分别对应双相机、夹爪、遥操作输入：

```bash
cd $ROOT && source .venv/bin/activate

# 1) 双相机：两路都要出画面，并确认哪一路是腕部、哪一路是固定（接反=整批数据作废）
python3 experiments/view_two_d435i.py --wrist-serial $WRIST_SN --fixed-serial $FIXED_SN

# 2) 夹爪：能开合、能回读位置
python3 experiments/test_ctag_gripper.py --action cycle --repeat 2

# 3) SpaceMouse：只看原始轴读数，不发指令、机械臂不会动
jstest /dev/input/js0        # 推动旋钮时 axes 数值应变化，松开回 0
```

以上都通过才继续：双路画面正常且不接反 → 机械臂能读到末端位姿与关节角 → 夹爪有动作且回读一致 → SpaceMouse 轴读数随推动变化。

> SpaceMouse 的设备号不固定：如果 `js0` 不存在，用 `ls /dev/input/js*` 找当前号，优先用 `/dev/input/by-id/*3Dconnexion*-joystick`。注意 `teleop_spacemouse_twist_fake.py` 名字带 fake，但默认发布到 `/twist_controller/commands`，**会真的让机械臂动**，不要拿它做"只检查输入"的测试。

### 5.5 策略服务（做评测才需要）

策略服务通常部署在另一台 GPU 机器上，地址与协议由部署方给（ACT 类服务形如 `http://<主机>:8000/act`，openpi 类形如 `ws://<主机>:8000`）。填进第 2 节的 `POLICY_A` / `POLICY_B` 后先探活，再动机械臂：

```bash
# 通不通：能建连说明服务在监听（探测端口，不执行推理）
nc -vz <主机> <端口>

# 服务端打印的模型版本 / checkpoint 必须与本次实验登记一致，抄进当天实验记录
```

**基线与待评方法必须是两个独立服务**，同一个模型兼任两边，对比结果没有意义。地址填错、服务未起时，`run_policy.py` 会在超时后报错退出——先解决连通性，不要靠调超时参数绕过。

---

## 6. 三种日常任务

### 6.1 采集训练数据（遥操作）

```bash
cd $ROOT && source .venv/bin/activate
export PYTHONPATH=$ROOT/kinova_vla_collect/src:$PYTHONPATH
python kinova_vla_collect/scripts/collect_spacemouse.py \
  --config kinova_vla_collect/configs/collect_grasp_v1.yaml \
  --device-path /dev/input/js0 --no-calibrate --disable-button1-episode-toggle
```

跑一集的顺序：启动程序（夹爪先打开）→ **先推一下 SpaceMouse 确认读到非零值** → 按 `s` 开始 → 遥操作 → 结束 → 检查帧数 → 保存或丢弃 → `Ctrl-C` 退出释放相机与串口。

规则：

- 控制频率 5 Hz，单 episode 上限 500 帧，超限自动结束，**事后补标签无效**；
- 物体 ID 保留大小写，`red_ball_A` 不能写成 `red_ball_a`；
- 成功判定只有一条：**物体被抬离桌面并稳定保持**。夹爪闭合、电机受力都不算；
- 失败样本照样保存，但必须标记主失败原因。

### 6.2 论文对比评测

按顺序做，**每一步都要人站在急停旁**：

1. 先跑最小冒烟，确认策略连通、动作方向和幅度正常：

```bash
cd $ROOT && source .venv/bin/activate
export PYTHONPATH=$ROOT/kinova_vla_collect/src:$PYTHONPATH
python3 experiments/run_robot_step_test.py        # 只走一小步，最安全
python3 experiments/run_robot_multistep_test.py   # 确认连续执行
```

2. 再跑完整 rollout（`--config` 是相对路径，必须在 `kinova_vla_collect/` 下执行）：

```bash
cd $ROOT/kinova_vla_collect && source $ROOT/.venv/bin/activate
export PYTHONPATH=$ROOT/kinova_vla_collect/src:$PYTHONPATH
python scripts/run_policy.py \
  --config configs/collect_pick_red_block.yaml \
  --server-url "$POLICY_A" --real --max-steps 500
```

3. 换方法时只改 `--server-url`（基线与方法各用各自的地址），其余参数保持一致。

规则：

- 同一物体、同一摆放，未跑完全部方法前不得移动物体；
- 每轮结束立刻**当场判定成功/失败并写进当天实验记录**，没标签的 rollout 不进统计；
- 每轮开始前核对服务端 checkpoint 与本次实验登记一致，不一致的整轮作废。`run_policy.py --dry-run` 可在不动机器人的前提下验证配置是否通。

### 6.3 只调机械臂

笛卡尔小步测试，**每步幅度先给小值**，确认方向正确再放大：

```bash
cd $ROOT && source .venv/bin/activate
python3 experiments/test_kinova_twist.py --dx 0.005 --duration 0.4 --stop-duration 0.8
python3 experiments/test_kinova_continuous_servo.py --dz 0.002 --steps 5
python3 experiments/test_ctag_gripper.py --action cycle --repeat 2
```

这些脚本**不做碰撞规划**，必须清空工作区且手能摸到急停。`test_kinova_continuous_servo.py` 默认限速 0.02 m/s、6°/s，不要为了"快一点"改大。

---

## 7. 关机流程

1. 停止当前任务（`Ctrl-C` 结束采集/评测程序），确认机械臂静止；
2. 把臂收回桌面上方：用小步反向指令撤回（`test_kinova_twist.py --dz -0.005 --duration 0.4`），不要徒手推；
3. 确认零速——持续发布零 twist，直到机械臂完全停住再松开：

```bash
ros2 topic pub -r 20 /twist_controller/commands geometry_msgs/msg/Twist \
"{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
```

4. 确认没有任何程序还占着设备（否则下次启动会说 `Device or resource busy`）：

```bash
pgrep -af "collect_spacemouse|run_policy|run_robot_|realsense"
```

5. 停 Kortex：在 launch 终端 `Ctrl-C`；
6. 夹爪保持全开不承力，避免电机长时间堵转；
7. 备份当天数据，再断机械臂电源、拔相机；
8. **当天写实验记录**：日期、代码版本、模型版本、条件表、成功/失败数、异常与处置、原始产物位置。

> 已知现象：Kortex 退出阶段偶发 `SIGSEGV`。出现后先看日志、确认急停可用，不要连续重启。

---

## 8. 配置改哪里

主配置 `kinova_vla_collect/configs/collect_grasp_v1.yaml`：

| 字段                                     | 含义                         | 影响                               |
| -------------------------------------- | -------------------------- | -------------------------------- |
| `control.hz`                           | 采集频率                       | 改大则帧数增长快、更早触上限                   |
| `control.max_steps`                    | 单 episode 帧上限              | 超限自动结束，标签不可补写                    |
| `control.max_delta_m`                  | 单步平移上限                     | 安全相关，不要随意放大                      |
| `control.workspace.*`                  | 工作区软边界                     | 需与桌面实际范围一致                       |
| `camera.wrist_serial` / `fixed_serial` | 两台相机的序列号                   | **填反=画面串台，整批数据作废**               |
| `camera.width/height/fps`              | 分辨率与帧率                     | 与标定内参绑定，改了要重标定                   |
| `kinova.ip`                            | 机械臂地址                      | 与第 2 节 `ROBOT_IP` 一致             |
| `kinova.max_linear_speed`              | 速度上限                       | 影响运动快慢与安全裕度                      |
| `kinova.workspace_enforced`            | 是否强制限位                     | 为 `false` 时靠人盯，建议开启前先验证          |
| `gripper.mode`                         | `ctag_rtu` 走串口 / `tcp` 走网口 | 与 `serial_port` 或 `host:port` 对应 |
| `gripper.open/close_pos_mm`            | 开合行程                       | 超过实际行程会顶机械限位                     |
| `gripper.close_torque`                 | 抓取力                        | 过大会压坏物体或堵转                       |
| `gripper.tip_offset_ee_m`              | 指尖相对末端的偏移                  | 影响位姿换算正确性                        |

驱动侧配置 `configs/default_config.json`：末端 TF 帧（`end_effector_link`）、单步限制、手眼外参。

**改配置的规矩**：一次只改一个字段 → 跑最小测试 → 记进当天实验记录 → 再动下一个。

---

## 9. 故障速查

| 现象                                  | 原因               | 处置                                               |
| ----------------------------------- | ---------------- | ------------------------------------------------ |
| `ping $ROBOT_IP` 不通                 | 网段不对 / 未上电       | 确认上位机网卡同网段，重启控制箱                                 |
| 控制器到不了 `active`                     | 有第二个 Kortex 实例   | `pgrep -af kortex` 清干净                           |
| `ros2 control` 无响应                  | 没 source 环境脚本    | 重开终端 source `setup_robot.sh`                     |
| `ModuleNotFoundError: pyrealsense2` | 用了系统 python      | 用 `$ROOT/.venv/bin/python`                       |
| 相机 `Device or resource busy`        | 上次进程未释放          | `pgrep -af "collect_spacemouse\|run_policy"` 结束残留进程，等 2–3 秒再启动 |
| 腕部相机无帧 / 首帧很慢                       | USB 2.0 或 Hub    | 直连主板 USB3，`lsusb -t` 确认 5000M                    |
| 两路画面接反                              | 节点绑错序列号          | 核对 YAML 两个序列号                                    |
| 夹爪不动 / Modbus 报错                    | 串口被占、波特率、unit id | `ls -l $GRIPPER_PORT`，单独跑 `test_ctag_gripper.py` |
| SpaceMouse 无输入                      | 设备路径 / 权限        | 用 by-id 路径；重插接收器                                 |
| episode 全零动作                        | 旋钮没推 / 按钮误触发     | 先验证非零再按开始；禁用 button1 切换                          |
| 帧数到上限后补标签无效                         | episode 已落盘      | 重录                                               |
| 策略连不上                               | 服务未起 / 网络不通      | 先确认服务端在监听，再查本机到该地址的连通性                           |
| 策略效果与昨天不同                           | 模型版本不一致          | 核对服务端启动日志中的 checkpoint                           |
| Kortex `internal_fault` / 反馈超时      | 控制器锁存故障          | 重启 bringup，检查急停与线缆                               |
| 高负载下周期超时                            | 实时调度未启用          | 跑 `configure_ros2_realtime.sh` 后重新登录             |

---

## 10. 红线与责任边界

**触发即停，不许"再试一次"**：零速指令或急停失效 / 夹爪状态不明 / 相机断流或序列号变化 / 线缆进入运动包络 / 连续 3 次同一未解释失败 / 数据写入失败或磁盘将满 / 链路退出出现未解释崩溃。

停下来就要写：时间、现象、复现步骤、处置。重启后"好像好了"不算解决。

**这些决定不能外包**：机械臂上电与运动必须有人在场且能摸到急停；改速度/工作区/夹爪力矩要留记录；删数据目录、删实验记录一律先问；不要为了图方便把速度上限、工作区限制临时放大或关掉，跑完必须恢复并记录。

---

## 11. 出问题怎么查、怎么问

排查顺序，从外往里，不要跳步：

```
① 网络通吗 → ② 环境 source 了吗、用的是不是 .venv → ③ 控制器 active 吗
→ ④ 话题有数据吗 → ⑤ 夹爪/SpaceMouse 通吗 → ⑥ 策略服务通吗 → ⑦ 数据对不对
```

问 AI 时，把这四段一起贴上，比只描述现象有效得多：

1. **平台**：Kinova Gen3 7DoF + 双 D435i + 知行 CTAG2F120S 夹爪，Ubuntu + ROS2 Humble，控制链路是 ROS2 `twist_controller`（发 `/twist_controller/commands`），夹爪走 Modbus RTU 串口，策略服务是远程 WebSocket。
2. **你执行的命令**（原样）。
3. **完整报错**（含 traceback，不要截断）。
4. **已确认的事实**（`ping` 结果、`ros2 control list_controllers` 输出、`ros2 topic hz` 输出）。

同时记住：任何建议让你 `rm -rf` 数据目录、`chmod 777`、放大速度限制、或在没人在场时让机械臂动起来的，都不执行。

---

## 12. 交接确认清单

- [ ] 变量已填好，`ping $ROBOT_IP` 通
- [ ] 能独立起驱动，看到 `twist_controller: active`
- [ ] 能跑 5.4 的三项外设确认，说得清哪路画面是腕部、哪路是固定
- [ ] 知道两台相机的序列号，并知道接反的后果
- [ ] 能跑一次采集并说清成功判定标准
- [ ] 能跑一次评测并当场打成功/失败标签
- [ ] 能按第 7 节完成关机，包括零速确认与数据备份
- [ ] 知道主配置在哪、改一个字段后要做什么
- [ ] 能复述第 10 节红线，以及"停了要写什么"
- [ ] 能按第 11 节顺序定位至少 3 个常见故障
