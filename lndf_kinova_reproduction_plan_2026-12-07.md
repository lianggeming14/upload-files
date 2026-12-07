# L-NDF 复现与成功率审计执行方案

日期：2026-12-07　版本：v1

目标是先复跑 L-NDF 的公开实现，再用 Kinova 机械臂测量连续执行的可靠性，判断结果差异来自评测口径、对象分布、算法还是工程适配。第一轮使用官方权重，不从头训练、不加入 VLA、不改进模型。

用户已授权在设备型号不明时采用明确的假定配置。本方案据此固定硬件与实验选择；执行人员在设备接入时核对实物即可，无需在出方案阶段继续补充型号。**这是执行计划，不是已完成的复现报告。官方命令已对照源码，安装、权重下载、环境移植及实机运行尚未验收。**

## 1 复现对象与判断边界

论文为 *Local Neural Descriptor Fields: Locally Conditioned Object Representations for Manipulation*，采用 [arXiv v2](https://arxiv.org/pdf/2302.03573v2)。L-NDF 根据点云与少量操作示范优化抓取或放置位姿，再由规划器执行；它不是 VLA，不需要训练语言动作模型。

论文 Table I 是 PyBullet 仿真结果；真实机器人采用 Franka Panda，真实部分没有给出完整试验分母与成功率总表。论文的几何预训练包含 mug、bowl、bottle 三类，所以“没有目标类别的操作示范”不等于“预训练没有见过该类别”。本次实机换用 Kinova，应称为跨平台实机复现。[论文 V–VI 节](https://arxiv.org/html/2302.03573v2#S5)

主任务选定**杯柄抓取迁移**。优先对照论文任意姿态下的杯子抓取 93.0% 和带柄瓶子抓取 81.5%；带柄碗 54.0% 作为第二批扩展。它们都是特定仿真任务的数值，不能直接作为 Kinova 的验收线。挂架任务中，杯子示范到带柄瓶子的直立放置率为 90%，完整任务率只有 13.5%；不得单独用放置率代表完整操作能力。[Table I](https://arxiv.org/pdf/2302.03573v2#page=5)

需要分别回答三个问题：

1. 公开代码、官方权重和公开资产能否稳定运行，结果与论文相应单元差多少？
2. 在完全相同的测试场景下，允许重试与仅一次尝试、理想化重置与连续执行，分别改变多少成功率？
3. 在本方案限定的真实物体与姿态上，L-NDF 的首次抓柄成功率、失败类型和相对 NDF 的收益是多少？

公开代码的固定基准为 `elchun/lndf_robot@5418659b02839cee00d7a7703dfda8ba93b232f8`。**尚未取得论文每个表格单元对应的历史配置、资产清单与原始日志，不能断言这个提交就是论文实际运行版本。**结果较低也不能直接推出论文造假。

## 2 固定硬件与软件配置

| 项目 | 本方案采用的配置 | 执行时必须记录的内容 |
| --- | --- | --- |
| 机械臂 | Kinova Gen3，7 自由度，固定底座 | 实物型号、固件、关节数、实际机器人 IP |
| 夹爪 | Robotiq 2F-85，两指夹持，安装于 Gen3 | 指尖尺寸、实际开口与指令映射、工具坐标 |
| 相机 | 两台外置 RealSense D435，固定于桌面两侧 | 序列号、固件、内参与深度尺度、相机到基座外参 |
| 计算机 | 本机实测 RTX 5070 Ti，16303 MiB 显存 | Linux 下驱动版本、可用内存和磁盘空间 |
| 主系统 | 独立 Ubuntu 22.04 安装环境，保留现有 Windows | 操作系统与内核版本；不把 Windows 环境当作已安装 Ubuntu |
| 模型环境 | Python 3.10、PyTorch 2.7.1、torchvision 0.22.1、CUDA 12.8 构建 | 通过小测后冻结完整依赖清单 |
| 机器人环境 | ROS 2 Humble、MoveIt 2、官方 ros2_kortex Humble 软件包 | 所有 deb 包版本、URDF、SRDF、控制器与规划配置 |

主机内存按 32 GB、可用磁盘按 100 GB 规划；这是资源预留，不是本机实测值。先统计实际可用空间再下载。可选重训另预留至少 300 GB，按解压后体积调整。

选择 Ubuntu 22.04 和 Humble，是因为 Kinova 官方提供这条组合与 Gen3 7DOF＋2F-85 的 MoveIt 配置。模型环境与 ROS 环境使用不同进程，通过本地文件交接点云和位姿，避免旧研究依赖污染机器人驱动。[Kinova Humble 说明](https://github.com/Kinovarobotics/ros2_kortex/tree/humble)

作者给出的历史环境为 Python 3.6.13、PyTorch 1.10.1+cu102。本机采用现代环境属于适配；PyTorch 2.7 开始提供 Blackwell 与 CUDA 12.8 支持，但这不证明所有 L-NDF 扩展已兼容 5070 Ti。[作者环境答复](https://github.com/elchun/lndf_robot/issues/3)、[PyTorch 公告](https://pytorch.org/blog/pytorch-2-7/)

## 3 先建立可追溯的工作目录

以下 shell 命令在计划中的 Ubuntu Bash 执行；本文没有在当前 Windows 上执行这些安装或运动命令。

```bash
mkdir -p ~/lndf_repro/{vendor,artifacts,manifests,configs,logs,results,calibration,real_trials}
cd ~/lndf_repro/vendor
git clone --recursive https://github.com/elchun/lndf_robot.git
cd lndf_robot
git checkout 5418659b02839cee00d7a7703dfda8ba93b232f8
git submodule update --init --recursive
git rev-parse HEAD > ../../manifests/lndf_commit.txt
git submodule status --recursive > ../../manifests/submodules.txt
source lndf_env.sh
```

保留未改源码；移植补丁单独保存为 `artifacts/compatibility.patch`。统计审计补丁另存 `artifacts/evaluation_audit.patch`。环境修补与改变试验规则不能混在同一个差异文件中。

建立 `manifests/experiment.yaml`，至少包含：代码与补丁 SHA256、checkpoint SHA256、实际示范文件列表、对象清单及排除理由、全部随机种子、最终 YAML、PyBullet 版本、模型损失与优化参数、硬件和固件版本。每次实验复制一份到该 run 目录，正式试验中不覆盖。

**验收：**版本文件存在，工作树变化能完整解释；所有结果都能回溯到同一个清单。不能只保存最终截图或终端里的百分比。

## 4 第一步 建立模型运行环境

### 4.1 创建现代候选环境

在已安装 Conda 的 Ubuntu 终端执行：

```bash
conda create -n lndf-repro python=3.10 -y
conda activate lndf-repro
python -m pip install --upgrade pip setuptools wheel
python -m pip install torch==2.7.1 torchvision==0.22.1 --index-url https://download.pytorch.org/whl/cu128
python -m pip install --no-index 'torch-scatter==2.1.2+pt27cu128' -f https://data.pyg.org/whl/torch-2.7.0+cu128.html
```

这两个核心安装组合来自 [PyTorch 版本页](https://pytorch.org/get-started/previous-versions/#v271) 和 [PyG 官方轮子目录](https://data.pyg.org/whl/torch-2.7.0+cu128.html)。轮子存在不等于已经通过本机运行测试。

随后执行 GPU 小测：

```bash
python - <<'PY'
import torch
from torch_scatter import scatter_add
assert torch.cuda.is_available()
x = torch.randn(64, 8, device='cuda', requires_grad=True)
index = torch.arange(64, device='cuda') % 8
y = scatter_add(x, index, dim=0)
y.square().mean().backward()
torch.cuda.synchronize()
assert torch.isfinite(y).all() and torch.isfinite(x.grad).all()
print(torch.__version__, torch.version.cuda, torch.cuda.get_device_name(0))
print('CUDA and scatter forward/backward passed')
PY
```

**通过标准：**能完成 GPU 前向与反向，结果有限，不出现设备架构或扩展加载错误。只打印 `cuda.is_available=True` 不算通过。

### 4.2 安装研究依赖并保留兼容补丁

不要直接把原始 `requirements.txt` 当作已验证的 Python 3.10 环境。按以下顺序处理：

1. 复制为 `requirements.port.txt`，保留原件。为避免 NumPy 2 与旧代码接口变化，候选版本固定为 `numpy==1.26.4`；核心 torch/torchvision 从此文件移除，使用上一步版本。
2. 将历史约束 `cffi<=1.12.3` 改为候选 `cffi==1.16.0`。其余依赖先保留；对无法安装的旧包逐项记录完整错误和替代版本，不能一次性全部升级。
3. 若 `pymunk==5.5.0` 安装失败，先检索它在所选推理/评估路径中的 import。只有确认该路径完全不使用它，才从本次推理环境移除，并记录“未覆盖训练或其他功能”。实际需要时必须完成 API 兼容修改，不能靠忽略 import 继续跑。
4. 记录 `pybullet` 的实际解析版本。改物理引擎版本属于可能影响成功率的差异；不能只归为无影响的依赖升级。
5. 安装修改后的依赖，再执行 `python -m pip install -e . --no-deps`。`setup.py` 使用 `lndf_robot` 名称而源码位于 `src/ndf_robot`，若导入失败，先设置 `PYTHONPATH=$PWD/src` 验证源码，再修正包发现和资源路径，记录补丁。
6. `setup.py` 指向 `Improbable-AI/airobot` 的 `qa` 分支；先克隆该来源，记录解析后的提交，再安装。它不是 `.gitmodules` 中的子模块，不能假定递归克隆 L-NDF 已带上它。
7. 按作者步骤在 `pybullet-planning/pybullet_tools/ikfast/franka_panda` 目录执行 `python setup.py`，返回仓库根目录重新 `source lndf_env.sh`。旧 CPython 3.6 的 kdtree 二进制若被使用，按其 `setup.py` 为 Python 3.10 重编译，不能复制改名充当兼容库。
8. 完成模型加载和短评估后，运行 `python -m pip freeze > ../../manifests/pip-freeze.txt` 与 `python -m pip check`，保存兼容补丁及安装日志。

第 5–6 项的实际命令如下；必须先完成上面的依赖文件修改，安装出错时停在该步：

```bash
cd ~/lndf_repro/vendor/lndf_robot
python -m pip install -r requirements.port.txt
python -m pip install -e . --no-deps
export PYTHONPATH="$PWD/src${PYTHONPATH:+:$PYTHONPATH}"
cd ~/lndf_repro/vendor
git clone --branch qa --single-branch https://github.com/Improbable-AI/airobot.git
git -C airobot rev-parse HEAD > ../manifests/airobot_commit.txt
python -m pip install -e ./airobot
cd lndf_robot
source lndf_env.sh
python -c "import ndf_robot, airobot, pybullet, torch_scatter; print('imports passed')"
```

`airobot` 安装也可能带入旧依赖；用安装后的 `pip freeze` 核对 torch、NumPy 和 PyBullet 版本未被意外改变。正式重建环境时使用记录的 airobot 提交，不再次追随移动的 `qa` 分支。

依赖与打包风险依据：[requirements](https://github.com/elchun/lndf_robot/blob/5418659b02839cee00d7a7703dfda8ba93b232f8/requirements.txt)、[setup.py](https://github.com/elchun/lndf_robot/blob/5418659b02839cee00d7a7703dfda8ba93b232f8/setup.py)。这些步骤是明确的移植工作，不应写成“安装即完成复现”。

**失败分支：**GPU/扩展问题未解决时，只做 CPU 权重结构检查，不开始成功率统计；环境两天仍未通过小测，形成失败日志与补丁清单，再选择兼容旧栈的另一台设备作对照。不能把环境无法运行计作模型抓取失败，也不能在没有对照的情况下认定移植前后数值等价。

## 5 第二步 下载并核验模型和资产

在仓库根目录、已激活模型环境时执行：

```bash
source lndf_env.sh
bash scripts/download_weights.sh
bash scripts/download_demos.sh
bash scripts/download_obj_data.sh
find src/ndf_robot/model_weights -type f -name '*.pth' -exec sha256sum {} + > ../../manifests/weights.sha256
```

README 的仿真段落引用了不存在的 `download_demo_weights.sh`；这里使用源码中真实存在的 `download_weights.sh`，记为文档勘误。该脚本包含 L-NDF、无 SE(3) 约束版本和 NDF 权重入口。[下载脚本](https://github.com/elchun/lndf_robot/blob/5418659b02839cee00d7a7703dfda8ba93b232f8/scripts/download_weights.sh)

逐项核验：

- checkpoint 是实际模型文件，不是 HTML 错误页；记录大小、SHA256与下载地址。
- 检查 checkpoint 是直接 state_dict 还是带键的容器；按模型定义严格加载，missing/unexpected keys 必须为空。失败时停止，不用 `strict=False` 掩盖结构不匹配。
- 原加载接口在现代 PyTorch 下可能受到 `weights_only` 默认值变化影响；先检查公开文件结构和具体错误，不要把所有加载统一改为不受限反序列化。
- 对四组演示解包、列出全部文件，检查有限点云、有效刚体变换、源对象身份、单位。loader 会打乱再取最多 10 份，实际包有几份必须实数统计；不足 10 份不能复制文件凑数。
- 输出每类候选 CAD、训练排除、演示排除和 avoid 排除后的 ID 清单及数量。核对演示和最终测试实例无重叠。

下载地址存在仅说明有入口；如果资产失效，保存 HTTP 状态与缺失文件列表，优先恢复作者资产。用自建演示或自制网格替换后必须另立实验名称，不能继续叫相同资产复现。

**验收：**两个主模型严格加载；实际示范列表和可用测试对象清单齐全；固定一份点云能完成 500 步位姿优化并返回有限的刚体变换。保存优化损失、候选位姿、运行时间和峰值显存。

## 6 第三步 跑通原始仿真入口

第一轮仍使用作者的仿真 Panda，不把仿真机器人提前替换为 Kinova。

| 配置 | 实际入口 | 原配置 trials |
| --- | --- | ---: |
| `lndf_grasp.yml` | `EvaluateGraspTeleport` | 200 |
| `lndf_rack_grasp.yml` | `EvaluateRackPlaceGraspIdealStep` | 5 |
| `lndf_shelf_bottle_grasp.yml` | `EvaluateShelfPlaceGraspIdeal` | 5 |
| `lndf_shelf_rim_grasp.yml` | `EvaluateShelfPlaceGraspIdeal` | 200 |

先只复制抓取配置做 5 次冒烟试验：

```bash
cd ~/lndf_repro/vendor/lndf_robot/src/ndf_robot/eval
python - <<'PY'
from pathlib import Path
import yaml
folder = Path('eval_configs')
c = yaml.safe_load((folder/'lndf_grasp.yml').read_text())
c['setup_args']['exp_dir_suffix'] = 'audit_smoke_seed0'
c['setup_args']['seed'] = 0
c['evaluator']['num_trials'] = 5
(folder/'audit_smoke.yml').write_text(yaml.safe_dump(c, sort_keys=False))
PY
CUDA_VISIBLE_DEVICES=0 python evaluate_general.py --config_fname audit_smoke.yml
```

检查 5 个 trial 都有结束记录；失败也必须记录。人工看全部 5 次回放，核对抓点、对象重置、夹爪动作及成功标记。这里的验收是程序与记录正确，**不是要求 5 次都抓取成功**。

抓取配置的关键默认值为：`CONV_OCC`、`lndf_weights.pth`、500 优化步、20 个初始候选、随机平移开启、1000 个矩形 query 点；矩形参数 `x=0.08, y=0.04, z1=0.05, z2=0.02`。`any_pose=True`，缩放区间 `[0.95,1.05]`。这些首先按原文件保留。[抓取 YAML](https://github.com/elchun/lndf_robot/blob/5418659b02839cee00d7a7703dfda8ba93b232f8/src/ndf_robot/eval/eval_configs/lndf_grasp.yml)

该配置未显式设置 `cos_loss`，公开优化器默认走 L1；rack 与 shelf_bottle 显式采用另一设置。原样运行时保留此差异。若另做论文公式一致性实验，另存配置，不能悄悄修改后与原版混算。[优化器](https://github.com/elchun/lndf_robot/blob/5418659b02839cee00d7a7703dfda8ba93b232f8/src/ndf_robot/opt/optimizer_lite.py#L43)

## 7 第四步 审计成功率统计

### 7.1 已在公开代码确认的行为

| 行为 | 对结果解释的影响 |
| --- | --- |
| `random.choices(..., k=num_trials)` 有放回抽样 | 200 次 trial 不是 200 个独立物体；另报唯一 ID 数与每 ID 出现次数 |
| 抓取入口把对象重置到夹爪对应位置，最多闭合尝试 5 次 | 不能当成从相机观察到接近、抓起的一次连续执行成功率 |
| rack/shelf 可把对象重置到预测放置终态，并重试 | 单独放置率不是抓取成功后的条件放置率 |
| 正常返回的点云和 IK 失败仍进入 trial 分母 | 目前不能声称所有失败被剔除；异常退出需要另查 |
| shelf 计算了 upright，但所读成功条件没有要求 upright | 需同时报告代码判据与“直立放置”判据 |

证据：[抓取与重试](https://github.com/elchun/lndf_robot/blob/5418659b02839cee00d7a7703dfda8ba93b232f8/src/ndf_robot/eval/experiments/evaluate_grasp_teleport.py#L256)、[有放回抽样与计数](https://github.com/elchun/lndf_robot/blob/5418659b02839cee00d7a7703dfda8ba93b232f8/src/ndf_robot/eval/experiments/evaluate_grasp_teleport.py#L367)、[放置与计数](https://github.com/elchun/lndf_robot/blob/5418659b02839cee00d7a7703dfda8ba93b232f8/src/ndf_robot/eval/experiments/evaluate_rack_place_grasp_ideal_step.py#L490)、[Shelf 判据](https://github.com/elchun/lndf_robot/blob/5418659b02839cee00d7a7703dfda8ba93b232f8/src/ndf_robot/eval/experiments/evaluate_shelf_place_grasp_ideal.py#L600)。

对象筛选、query 调整和理想化评估本身可以是合理的研究设计。审计要量化它们限定了什么结论；不能据公开版本的一处实现直接推断论文的历史结果不真实。

### 7.2 固定第一批实验矩阵

主矩阵采用两种目标：`mug_std` 与 `bottle_handle_std`；使用同一组杯柄示范，`any_pose=True`。方法先做原配置 L-NDF 与原配置 NDF；随机种子固定 `0,1,2,3,4`，每格 200 trials。

- 首批 seed 0：2 类 × 2 方法 × 200 = **800 trials**。
- 全部 5 seeds：2 类 × 2 方法 × 5 × 200 = **4000 trials**，包含首批，不再另算。
- 带柄碗、直立姿态、几何 ICP/RANSAC、挂架和放架属于预先列出的扩展，独立编号，不能选择表现好的扩展并入主结果。

生成配置时仅在对应官方方法配置上改 `test_obj_class`、`seed`、`num_trials` 和唯一输出目录。保存每个展开后的 YAML。原 NDF 与 L-NDF 的 query、优化初始化等不同，第一张表比较的是公开系统配置，不是单一网络结构的因果消融。

### 7.3 逐项改变评测条件

保持 checkpoint、对象 ID、缩放、初始位姿和点云一致，依次运行：

1. **A 原实现：**保留原重置与最多 5 次尝试，复跑公开配置。
2. **B 单次尝试：**只把内部物理抓取次数改为 1，其他不变。与 A 使用相同场景；不能同时改 query 或缩放。
3. **C 连续执行扩展：**从真实观测位置规划接近、闭合、抬升，取消对象瞬移。优先用同一 Panda 仿真做，规划失败计为失败。它属于新增执行协议，不是原论文数值的直接替代。
4. **D 放置扩展：**在同一保存状态上同时计算原代码成功、直立成功、抓放连续成功，报告三者；不要删除原统计再声称纠正了论文。

B 至少完成与主矩阵相同的 4000 trials，才能形成五 seed 比较。完整预算明确分成三组：`A_original` 原配置独立抽样 4000 次；`A_replay` 在共同场景清单上保留原重试规则 4000 次；`B_replay` 在相同清单上只尝试一次 4000 次，**合计 12000 次**，不包含 5 次冒烟。第 7.2 节的首批 800 次已经包含在 `A_original` 中。配对差异使用 `A_replay` 与 `B_replay`，不把不匹配的原始场景硬拼成配对。

C/D 先各选预登记的一个任务、seed 0、每方法 200 trials 作工程验证，通过后另定扩大规模；不把小样本扩展包装成完整 Table I 复现。它们的次数另计，不包含在上述 12000 次中。

仅设置相同 seed 不足以保证方法间场景相同：模型初始化会消耗不同随机数。需要新增“场景清单回放”接口，保存每次 `object_id、scale、初始位姿、重力静置后的状态、点云`。A 的原采样结果先原样记录；配对审计用清单回放，明确标注这是统计控制补丁。每个被抽到的对象即使重复，也保留全部 trial。

### 7.4 显存或运行时间不足时

先测 20 个开发 trial 的中位数与 P95 时间、显存。16 GB 下若 20 候选并行导致 OOM，先研究分块计算候选，但验证不改变初始化、目标函数、更新次数与选优规则。不能直接把 128³ 改成 64³，或将 500 步缩成 100 步，再称同配置复现。若无法保持等价，使用有足够资源的机器或将结果标为缩减配置。

计算预算按 `trial 数 × 实测每次耗时` 估算，不预先承诺几小时能跑完。

## 8 第五步 建立 Kinova 控制链路

### 8.1 安装与空载验收

先按 [ROS 2 Humble Ubuntu 安装文档](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html) 配置官方软件源并安装 Desktop；随后在未激活 Conda 的终端执行：

```bash
source /opt/ros/humble/setup.bash
sudo apt install ros-humble-kortex-bringup ros-humble-kinova-gen3-7dof-robotiq-2f-85-moveit-config ros-humble-rmw-cyclonedds-cpp
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
ros2 launch kinova_gen3_7dof_robotiq_2f_85_moveit_config robot.launch.py robot_ip:=192.168.1.10 use_fake_hardware:=true
```

这里的 `192.168.1.10` 是方案中的网络地址，接入时以控制页面的实际 IP 为准。虚拟硬件中先完成打开夹爪、移动到预抓位、接近、抬升的规划，核对关节数、工具与桌面模型。虚拟控制器成功只验收接口，不产生物理抓取成功率。

实物与假定型号一致、驱动及固件兼容后，关闭虚拟节点，启动真实驱动：

```bash
ros2 launch kinova_gen3_7dof_robotiq_2f_85_moveit_config robot.launch.py robot_ip:=192.168.1.10 use_fake_hardware:=false
ros2 control list_controllers
ros2 topic echo /joint_states --once
ros2 action list -t
```

以上启动方式来自 [Kinova Humble 分支](https://github.com/Kinovarobotics/ros2_kortex/tree/humble)。不自动升级机械臂固件。驱动能读取连续关节反馈、控制器 active、MoveIt 场景与实物一致后，才进行有人值守的空载动作。

### 8.2 固定执行参数

工作区以基座坐标的正前方为准，先验证中心点 `x=0.45 m, y=0` 附近的 0.30 m × 0.30 m 桌面区域可达；桌面高度实测，不写死为基座 z=0。在规划场景中加入桌面、相机支架和固定障碍，环境碰撞网格留 5 mm 余量。

目标物按观测点云构建 3 mm 体素碰撞几何，不能用填满把手孔的整物体凸包替代。预抓阶段不允许机器人与目标接触；最终接近和闭合时，仅在允许碰撞矩阵中放开两指尖与目标的预定接触，掌部、手臂、桌面与其他障碍继续检查。闭合后把目标几何按抓取时的相对位姿附着到夹爪，携物进行抬升规划。离桌的首个 10 mm 只执行竖直向上运动，允许目标与原支撑面的初始接触，但禁止向下穿透；随后撤销目标与桌面的接触例外，仅保留目标与指定指尖的接触。归还到支撑面并打开夹爪后 detach，再恢复目标为世界坐标碰撞物。释放过程对目标与支撑面的接触例外单独限定，不关闭整张桌面的碰撞检查。

开发阶段上限：笛卡尔平移速度 0.05 m/s；最后 30 mm 接近段 0.02 m/s；关节速度和加速度缩放均 0.10。规划时间限 5 s、最多 3 次内部规划尝试，所有方法一致。无可行轨迹即本次失败，不用人工换抓点。

先用 30 g–300 g、无液体的硬质不透明物体。夹持力在开发物体上从厂家允许的低档开始，每档完成 5 次空载/试块验证，选择能连续保持 3 s 且不损伤物体的最低档，冻结并记录实际指令单位。不能把驱动中的百分比或关节位置当作牛顿或毫米。

将夹爪开口指令映射通过 10、30、50、70 mm 量块实际测量，误差目标不超过 2 mm。工具中心定义为平行指尖闭合面的中点；记录它相对 flange/link 的固定变换。仿真 Panda 的工具变换不能直接用于 2F-85。

**验收：**人工指定抓点的开发物体抓起保持，至少 18/20 次成功；20 次空载轨迹不碰撞、不丢反馈。达不到时先修标定和控制，不进入模型正式评测。急停或碰撞发生后终止当前动作，保留失败记录。

## 9 第六步 相机 标定与点云

### 9.1 固定采集条件

两台 D435 放在工作区两侧，光轴夹角约 60–90°，到目标区域约 0.6–0.9 m，保证把手区域至少从一个方向可见。深度采用 640×480、30 FPS；RGB 图像与深度使用相应内参和明确的对齐方式。记录每台相机序列号与参数；接入使用官方 [librealsense](https://github.com/realsenseai/librealsense)。

相机固定后预热 10 分钟；静态目标每次取 5 帧做有效深度中值，每台相机的取帧窗口不超过 200 ms，双机窗口中心时间差不超过 100 ms。若双相机干扰明显，分别采集后融合，记录实际时间差并标为顺序采集；主试验中物体和机械臂保持静止，不宣称动态同步。

### 9.2 相机到机器人基座标定

将刚性标定板固定到末端，采集 20 个不同位置与朝向；至少覆盖三轴转动，单轴变化不少于 20°，覆盖工作区中心及四角。每个姿态同步记录 flange 位姿和两台相机中的板位姿，另留 5 个姿态验证。

约定 `T_A_B` 把 B 坐标转换到 A。固定相机的标定方程是：

`T_base_flange(i) · T_flange_board = T_base_camera · T_camera_board(i)`。

对每台相机采用固定相机的 eye-to-hand 求解，具体使用 OpenCV `calibrateHandEye` 的 Park 方法：先将每个 `T_base_flange` 求逆得到 `T_flange_base`；将其旋转和平移作为接口第一组输入，将 PnP 得到的 `T_camera_board` 作为第二组输入。在这个坐标重命名下，返回的是 `T_base_camera`，不是末端到相机变换。随后逐帧计算 `T_flange_board(i)=T_flange_base(i)·T_base_camera·T_camera_board(i)`，检查它是否恒定，并用上面的原方程交叉验证。方法与变换方向依据 [OpenCV eye-to-hand 公式](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html)。

标定板采用 8×6 个内角点、格长 25 mm 的刚性棋盘格，实测格长误差控制在 0.1 mm 内。每台相机用 `findChessboardCornersSB` 检测角点，再以真实格长和相机内参调用 `solvePnP` 得到 `T_camera_board`。板的正面和原点做不遮挡角点的固定标记，拒绝原点翻转或检测不完整的帧。外参计算与点云使用同一个相机光学坐标；若 PnP 来自彩色图、点云来自深度图，必须先按设备外参转换到同一光学坐标后再融合。

在未参与求解的 5 个姿态上，目标为重投影误差中位数 ≤1 px、工作区三维位置误差中位数 ≤3 mm、最大 ≤5 mm。额外用已知尺寸量块验证深度长度误差 ≤2%。这是本方案的工程验收目标，若达不到就重标或缩小工作区，不能靠在正式测试抓点上人工加偏移修正。

保存 `calibration/camera1.json`、`camera2.json`、`tool.json`、原始标定观测及验证报告。每次移动相机或夹爪后重新验收。

### 9.3 从观测生成模型输入

1. 将有效深度按内参与深度尺度反投影，统一米制；利用外参转到机器人基座。
2. 根据预登记工作区裁剪，RANSAC 去桌面，阈值 3 mm；去掉距桌面不足 5 mm 的背景点，并记录薄边可能受影响。
3. 第一阶段每次只有一个目标，取目标连通簇，融合两相机；不人工勾出把手，不向模型提供物体 CAD 位姿。
4. 以 2 mm 体素降采样，固定随机种子。模型需要的输入点数与原 loader 保持一致；不要自行假定“2048 点”就是作者设置。
5. 原始目标点少于 500 时记录 `PERCEPTION_FAIL`；开发集可调整一次阈值，但正式测试开始前冻结。保存未过滤、过滤后、实际送入模型三份点云。
6. 逐项复刻优化器对点云的中心化或缩放处理，保存其正反变换。用已知 50 mm 平移和 30° 旋转的合成输入检查反变换和工具坐标链，不能只看可视化方向大致正确。

单物体分割是本次主要实机条件。杂乱场景与未知目标分割属于后续扩展，不能用单物体结果宣称已经解决它们。

## 10 第七步 采集实机示范并接入模型

### 10.1 示范与开发数据

准备两只不同的源杯子，每只提供 5 次抓柄示范，共 10 次。每次保存完整物体点云、抓取闭合前的 TCP 变换、夹爪开度、机器人关节、相机参数和视频。示范均实际夹住把手后抬起保持 3 s；失败示范留档，使用预先规定的“按时间顺序前 10 个有效示范”，不事后挑对测试物体最有利的一组。

另备 8 个开发物体：2 只新杯、2 个带柄碗、2 个带柄瓶、2 个其他带柄小容器。它们只用于标定、输入处理、query/夹爪适配和工程验收，不进入正式测试。示范物体、开发物体和测试物体身份互斥。

首版使用官方 checkpoint，实机示范只用于形成参考描述子，不用这些少量示范重新训练整个网络。示范记录转换为 loader 所需字段时，先用官方包的字段清单与形状做逐项对应；`label_demos.py` 的输出与现 evaluator 格式不同，不能直接改扩展名作为转换。[作者示范说明](https://github.com/elchun/lndf_robot/blob/5418659b02839cee00d7a7703dfda8ba93b232f8/README.md#add-demonstrations)

### 10.2 必须补写的适配模块

公开代码没有可直接启动的 Kinova 实机总入口。下面是实施者需要新增的模块和明确交付物，**这些名称是本方案约定，不是声称作者已有这些脚本**。

| 模块 | 输入与输出 | 验收 |
| --- | --- | --- |
| `capture_cloud.py` | 两相机帧＋标定 → 米制基座点云 NPZ | 静态量块尺寸与位置通过第 9 节标准 |
| `record_demo.py` | 点云＋TCP＋夹爪状态 → 单次示范 | 字段完整、变换可逆、视频与记录一致 |
| `infer_grasp.py` | 点云＋冻结示范＋checkpoint → 候选位姿与损失；适配层附加夹爪规则 | 同一输入重复运行可追踪，保留全部 20 候选 |
| `execute_grasp` ROS 节点 | 基座 TCP 目标 → MoveIt 轨迹及执行结果 | 拒绝过期点云，记录 IK/碰撞/超时，执行链不做人工修正 |
| `audit_replay.py` | 冻结场景清单 → 仿真 A/B 配对结果 | 两方法实际输入逐项一致 |
| `score_trials.py` | trial 记录＋视频判定 → 分母、对象均值、置信区间 | 可从原始行重算每个百分比 |

模型进程写入 `request.npz`/`prediction.json`，ROS 进程按同一个 `trial_id` 读取。位姿输出明确使用米、弧度或旋转矩阵、`T_base_tcp`，包含捕获时间、模型与标定摘要。推理期间场景保持静止；模型总推理预算固定 120 s，超时记 `INFERENCE_TIMEOUT`。执行前重新拍照检查场景，相对参考场景位移超过 5 mm 或转角超过 5° 时取消该预测并记场景变化，不能执行旧目标。该检查不重新选择抓点；不能用过短的点云有效期把正常的迭代优化全部拒绝。

query 与工具坐标先在模型局部坐标中定义，再转换到 2F-85 TCP。第一次默认沿用公开 query 作为候选方案；如果它与实际指尖接触几何不匹配，在 8 个开发物体上比较原 query 与按实测指尖生成的 query，各固定 20 个开发试验。两种模型享有同等调参次数，选定后冻结；最终明确标注“Kinova query 适配”，不称作者原始实机设置。

正式候选选择：按描述子损失排序，用相同的 IK 与碰撞检查选择第一个可执行候选；最多检查全部 20 个。全部不可行记 `NO_FEASIBLE_GRASP`。不能看到失败视频后人工挑另一个候选重新算首次成功。

夹爪开度由适配层控制，不是声称 L-NDF 原生预测了开度。开发阶段先采用实际测量的 80 mm 预张开，闭合使用第 8.2 节冻结的最低有效力档，闭合超时 3 s；若任一开发物体在该开度下无法合理接近，可以统一调整一次后重新验收两模型，并将最后开度写入配置。正式阶段不按物体人工切换。夹爪实际反馈与预张开/闭合指令均进入日志。

**工具坐标合同：**优化器适配出口统一表示 `T_base_query`，即已经撤销中心化与尺度处理的 query 参考架位姿；先用一份已知示范确认原返回量的含义，不能把 Panda 末端或归一化坐标当作 Kinova TCP。以开发示范建立固定变换 `T_query_tcp`，得到 `T_base_tcp=T_base_query·T_query_tcp`。TCP 的 +z 明确定义为从预抓位指向接触位，+x 定义为两指闭合轴，+y 按右手系确定。

所选 Kinova 配置的 MoveIt 组为 `manipulator`，基座为 `base_link`，目标 link 为 `end_effector_link`。把该 link 记为 F，保存实测 `T_F_tcp`，提交给 MoveIt 的目标为 `T_base_F=T_base_tcp·inverse(T_F_tcp)`；预抓位为 `p_pre=p_grasp−0.08·R_grasp[:,2]`，旋转与抓取位相同。对整条 query→TCP→F 链做已知平移/旋转回放，核对两指闭合轴和接近方向，再执行空载动作。[官方 SRDF](https://github.com/Kinovarobotics/ros2_kortex/blob/humble/kortex_moveit_config/kinova_gen3_7dof_robotiq_2f_85_moveit_config/config/gen3.srdf)

### 10.3 连续动作与成功定义

每次先保存场景，推理后移动至抓点沿接近轴后退 80 mm 的预抓位，再直线接近、闭合、沿基座竖直方向抬高 120 mm、保持 3 s。初始物体高度与抬升后的最低点由视频或深度确认；命令行程留出 20 mm 余量，成功判定仍要求物体实际抬升至少 100 mm。

主指标“首次抓柄成功”同时满足：两指作用于指定把手；物体脱离所有支撑；抬升至少 100 mm；保持 3 s；无辅助接触或人工帮助。抓住杯身但没有抓柄，记一般抓取成功、任务抓柄失败，两项分开报告。因碰撞检查拒绝而未动作，同样是该系统的任务失败。

主试验只允许一次物理抓取。失败后可以在另列的诊断记录中重试，最多再两次，不能覆盖原 trial，也不能将第三次成功算首次成功。恢复物体到下一轮位置不算算法辅助，但恢复动作发生在 trial 边界之外并录像。

## 11 第八步 固定实机测试矩阵

### 11.1 物体与姿态

正式测试 20 个独立物体，四组各 5 个：新杯子、带柄碗、带柄瓶、其他用途的带柄容器。最后一组可使用小茶壶、量杯、小篮、浇水壶和小柄锅，各一个实例；选择满足下面物理条件的型号，不根据模型输出择优。

筛选条件预先固定：30–300 g、刚性、不透明、空置无液体、把手可被 2F-85 的实际指尖夹持、在规定桌面区域至少存在一个可达抓法。记录所有候选与排除理由、把手开口和杆厚、主体尺寸、材料及重量。这样得到的是“具备可操作把手的限定分布”，不能宣称代表所有日常物体。

每个对象两种姿态条件，各 10 次：

- 直立：工作区中心及前后左右各偏移 50 mm 的 5 个位置，每位置两个预定 yaw（0°与180°）。
- 桌面侧放：同样 5 个位置，每位置两个 yaw；侧放姿态采用对象能自行稳定停放的一面。把手可以局部遮挡，不人工翻到模型最有利的方向。

侧放不等于均匀采样任意 SE(3)。无法稳定侧放的对象在正式清单冻结前替换，不能看到失败后再换；完整报告这个筛选限制。位置误差用桌面定位网格控制在 5 mm 内，姿态与实际摆放照片逐次保存。

### 11.2 方法与数量

主实机比较 **L-NDF 与 NDF 匹配执行预算版本**：两者共享同一示范、点云、20 个优化初始候选、500 步上限、候选可行性检查和执行器。query 在开发阶段分别经过同等预算选择。两网络架构和 checkpoint 不同，结果不能证明所有差异只来自局部性。

`20 对象 × 2 姿态 × 10 摆位 × 2 方法 = 800 个主 trial`。

对每个物体与摆位，先固定同一输入点云，分别离线得到两方法预测；实际执行采用随机 AB/BA 顺序，恢复物体后核对位置和场景。若恢复误差超过 5 mm、5°，或物体发生损坏，记录配对失效，不能强行当作同场景配对；依照事先规则补采并同时保留原记录。只在两方法都尚未执行时重建该配对块；已有方法结果的失效块保留并单列，不能只替换表现差的一侧。

按对象和姿态分层随机化方法顺序，种子固定为 20261207。正式阶段不更换示范、不调 query、不改分割阈值。若工程缺陷必须修复，以新版本重开受影响的实验块，保留旧结果，不跨版本拼成一个成功率。

几何基线与原 NDF query 版本先在仿真中完成；若需要实机三方法表，额外增加 400 trials，并在开始前登记，不从已有成功物体中抽有利子集。

### 11.3 负例与资源效率扩展

另设 6 个负例，各 5 次、每方法一组，共 60 次离线候选与规划诊断：两件无把手物体、两件把手空间不足物体、两件把手完全不可接近的摆放。单独报告错误动作建议、碰撞拒绝和是否建议转抓主体，不要求执行明知不可行的物理抓取。这 60 次不并入 800 次实机主试验。原 L-NDF 没有经过校准的“未知”判别，不能要求它输出三值状态后仍称纯复现。

可选示范效率曲线采用 `K=1,3,5,10`，在固定测试子集与固定抽样种子上比较；不要反复选择最有利的 1 个示范。该扩展不影响 10 示范主结果。

## 12 第九步 记录 分母与统计分析

每个 trial 在采集开始前创建记录。建议 CSV 字段如下；数组和点云存旁文件，由路径与摘要关联：

```text
run_id,trial_id,method,code_sha,config_sha,checkpoint_sha,object_id,object_group,
pose_condition,pose_id,seed,demo_list_sha,calibration_sha,input_cloud_sha,
planned,started,completed,attempt_count,grasp_handle_success,grasp_any_success,
lift_height_m,hold_seconds,place_success,overall_success,failure_code,
perception_ms,inference_ms,planning_ms,execution_ms,peak_gpu_mb,video_path,
human_intervention,invalid_reason,replacement_trial_id,reviewer1,reviewer2
```

固定失败分类：`PERCEPTION_FAIL`、`INFERENCE_TIMEOUT`、`NO_FEASIBLE_GRASP`、`PLANNING_FAIL`、`EXECUTION_ABORT`、`WRONG_PART`、`SLIP_OR_DROP`、`HOLD_FAIL`、`COLLISION_STOP`、`SOFTWARE_CRASH`。根因不确定可标 `UNRESOLVED`，后续诊断不能改变客观成功标签。

主要统计：

- 首次成功率 = 首次抓柄成功数 / 所有已启动且符合预登记纳入条件的 trial。感知失败、无解、超时、急停和程序崩溃均记失败；不能只除以机械臂实际出手次数。
- 同时报告计划数、启动数、完成数、取消数和无效数。外部停电、被第三方碰动等只有符合预登记无效规则才可补采；原行留在数据中，附包含它们的保守统计。
- 先计算每个物体在每姿态下的成功率，再做对象均值与类别均值，另附总 trial 成功率。重复 20 次同一杯子不等于测试 20 个新物体。
- 使用 10000 次分层对象 bootstrap：在每个物体组内有放回抽取对象，并带上该对象两方法全部配对 trial；报告差值的 95% 区间。每组仅 5 对象时区间可能很宽，必须保留这个不确定性。
- 仿真同时报告五个 seed 的分布、唯一 CAD 数量与对象级结果。不要把有放回抽取的 200 次试验当作 200 个独立 CAD 计算置信区间。
- 两名评判者依据预定成功规则审阅全部实机视频，隐藏方法标签；分歧共同复核，保留原标签及最终理由。

“高估多少”只用于可配对的协议差异：例如 `Δretry = A成功率 − B成功率`。方案预登记 10 个百分点为值得进一步解释的实际差异阈值，不是统计定律。如果差值区间全部高于 10 个百分点，可称这套测试中重试口径带来明显增益；区间跨零或很宽，应报告证据不足。

对于论文与本次的差值，只做同任务、同姿态、同指标的描述性比较，列明资产、依赖和配置差异。缺少作者逐 trial 数据与对象清单时，不把论文百分比当作无误差真值做显著性结论。Kinova 低于仿真也不能证明论文数值虚高。

## 13 工程工作量与阶段验收

| 阶段 | 预估工作量 | 必须形成的结果 | 未通过时的动作 |
| --- | --- | --- | --- |
| 资产与版本核验 | 1–2 人日 | 固定代码、权重摘要、演示与对象清单 | 恢复缺失资产，不进入数字比较 |
| 环境移植 | 2–5 人日 | GPU/扩展小测、严格加载、5 trial 冒烟、补丁 | 保留失败日志，解决依赖或换兼容对照机 |
| 仿真与协议审计 | 开发 2–4 人日＋12000 次实测批量运行时间 | 原始运行与 A/B 回放主矩阵、对象级统计 | 修记录或运行错误，不删失败 trial |
| Kinova 与双相机 | 3–5 人日 | 控制链、标定、点云、工具变换 | 工程验收不过不评价模型 |
| 实机适配和开发 | 3–5 人日 | 六个适配模块、10 示范、冻结参数 | 仅在开发物体上修复 |
| 800 次实机主测试 | 按试验实测节拍安排 | 全量 trial 与视频、版本一致 | 固定失败与中断规则 |
| 分析与复核 | 2–3 人日 | 成功率表、区间、协议差异、失败归因 | 数据不齐不作结论 |

工作量按一名能修改 Python 与 ROS 的实施者估计，不是交付工期承诺。先做 20 次开发 trial 测完整节拍；若每 trial 含摆放需 90 s，800 次仅台架操作约 20 小时，另加休息、复核与故障处理。仿真时长按第 7 节实测单次耗时计算。

如果只想先判断方向是否值得继续，最低阶段产出是：资产可用、5 次冒烟、seed 0 的 800 次仿真、Kinova 工程验收和开发集结果。它用于判断下一步投入，不能替代五 seed 主结果与 800 次正式实机评测。

## 14 可选的从头训练复现

本轮正式范围不包含从头训练。若官方权重结果稳定后继续做，必须另开训练实验：下载官方训练数据并核对几何预训练的训练/测试实例；冻结 mug、bowl、bottle 混合采样、占据损失与对比损失、分辨率和优化器；按论文 300000 iterations 比较，不用 epoch 数直接替代步数。

注意公开 `training/train.sh` 默认从 `lndf_no_se3_weights.pth` 继续训练，设置 all 类、12 epochs、batch 6、triplet loss，**不能当成从随机初始化完整复现**。源码的训练入口是 `train_conv_occupancy_net.py`；需要明确去掉恢复权重、记录初始化种子和真实更新步数，先验证梯度，再进行完整训练。[训练脚本](https://github.com/elchun/lndf_robot/blob/5418659b02839cee00d7a7703dfda8ba93b232f8/src/ndf_robot/training/train.sh)

原训练数据下载脚本注释规模约 150 GB；先检查磁盘与可获得性。16 GB 显存下 batch 6 是否可行需实测；梯度累积与改变 batch 不一定与原训练完全等价，应独立记录。完整训练超参数与历史配置不齐时，结果称“按公开描述重建训练”，不称精确复刻。

## 15 最终交付与结论格式

实验完成应交付：环境锁定文件；代码与两类补丁；模型和资产摘要；仿真与真实数据清单；相机及工具标定；10 份源示范；所有 trial 记录与视频索引；成功判定规则；分析脚本；按对象、姿态、方法划分的结果表。

报告分三张主表：公开仿真配置结果、同场景 A/B 协议差异、Kinova 首次连续抓柄结果。每个百分比都写成功数/分母、物体数量及不确定性。

结论按证据选择：

- 原条件接近论文、连续执行明显下降：说明理想化协议与实际部署之间存在差距。
- query 匹配后 NDF 明显改善：说明公开系统差异部分来自 query 或优化设置，不能全归因于局部网络。
- 仿真接近、Kinova 较低且人工目标也不可靠：先定位标定、感知或控制问题。
- 工程验收可靠，L-NDF 仍在特定局部结构上系统失败：支持对其泛化边界作更具体的研究。
- 公开资产或历史配置缺失：说明精确复现受限，不能把“缺资料”写成“已证实成功率虚高”。

执行顺序固定为：版本和资产 → GPU及模型小测 → 原仿真 → 配对统计审计 → Kinova工程验收 → 开发集适配 → 冻结方案 → 正式实机测试 → 对象级统计。实际型号与假定配置不一致时，仅调整驱动、URDF、工具和相机标定等设备层并重新验收；保留主任务、分母和数据隔离规则，避免硬件变化带来评测口径漂移。
