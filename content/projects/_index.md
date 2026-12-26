---
title: "项目"
layout: "single"
url: "/projects/"
summary: "机器人运动控制项目合集"
---

<div class="work-list">
<article class="work-card work-card-major reveal">
<div class="work-head">
<h3 class="work-title"><a href="https://github.com/Fredie06/wheel-leg-climber" target="_blank" rel="noopener">四足-轮式复合攀爬底盘</a></h3>
<div class="work-metrics">
<span class="metric-chip">双 CAN 十电机</span>
<span class="metric-chip">120 W 功率限制</span>
<span class="metric-chip">20 + 15 cm 两级台阶</span>
</div>
</div>
<div class="work-tags">
<span class="work-tag">RT-Thread</span>
<span class="work-tag">STM32F7</span>
<span class="work-tag">Motor Control</span>
<span class="work-tag">Motion Control</span>
</div>
<div class="work-media-trio">
<figure class="work-media">
<img src="/images/wheel-leg-climber.jpg" alt="四足麦轮复合攀爬底盘实车" loading="lazy">
<span class="media-badge">整车构型（机械由队友设计）</span>
<span class="media-expand" aria-hidden="true">⤢</span>
</figure>
<figure class="work-media">
<video src="/videos/climb_up.mp4" autoplay loop muted playsinline preload="metadata"></video>
<span class="media-badge">连续攀爬两级台阶</span>
<span class="media-expand" aria-hidden="true">⤢</span>
</figure>
<figure class="work-media">
<video src="/videos/climb_down.mp4" autoplay loop muted playsinline preload="metadata"></video>
<span class="media-badge">平稳下两级台阶</span>
<span class="media-expand" aria-hidden="true">⤢</span>
</figure>
</div>
<p class="work-desc">负责四足麦轮与履带复合底盘的整车嵌入式控制开发。通过双路 CAN 总线分别驱动 6 台 M3508 推进电机与 4 台 DM4340 关节电机，实现平地全向移动、IMU 姿态平衡与下台阶防前翻保护。设计分阶段攀爬状态机，结合操作手触阶确认与关节阻抗刚度切换完成被动收腿与主动抬升。实机在 120 W 功率限制下可连续登上 20 cm + 15 cm 两级台阶。</p>
<div class="work-actions">
<a href="https://github.com/Fredie06/wheel-leg-climber" target="_blank" rel="noopener">代码仓库</a>
<a href="https://github.com/Fredie06/wheel-leg-climber/blob/master/firmware/docs/DM4340_PowerOn_Bug.md" target="_blank" rel="noopener">上电排障记录</a>
<a href="https://github.com/Fredie06/wheel-leg-climber/blob/master/firmware/docs/Step_Contact_Detection.md" target="_blank" rel="noopener">触阶方案对比</a>
</div>
</article>

<article class="work-card work-card-major reveal">
<div class="work-head">
<h3 class="work-title"><a href="https://github.com/Fredie06/gimbol-task" target="_blank" rel="noopener">双层同轴云台控制实验台</a></h3>
<div class="work-metrics">
<span class="metric-chip">500 Hz FDCAN</span>
<span class="metric-chip">误差 5.83° → 3.30° (-43.4%)</span>
</div>
</div>
<div class="work-tags">
<span class="work-tag">STM32H753</span>
<span class="work-tag">LQR</span>
<span class="work-tag">System Identification</span>
<span class="work-tag">Motor Control</span>
</div>
<div class="work-media-duo">
<figure class="work-media">
<video src="/videos/gimbal_dual_yaw.mp4" autoplay loop muted playsinline preload="metadata"></video>
<span class="media-badge">双轴同轴反扭稳定实测</span>
<span class="media-expand" aria-hidden="true">⤢</span>
</figure>
<figure class="work-media work-media-chart">
<img src="/images/gimbal-lqr-vs-pid.png" alt="双层同轴云台 LQR 与串级 PID 跟踪对比" loading="lazy">
<span class="media-badge">LQR + 前馈 vs 串级 PID 实测波形</span>
<span class="media-expand" aria-hidden="true">⤢</span>
</figure>
</div>
<p class="work-desc">搭建上下双轴同轴 M3508 云台控制实验台，对比模型驱动控制与传统串级 PID 的动态跟踪表现。完成双轴绝对角速度解耦与转动惯量实验辨识，实测验证了干摩擦低速区卡尔曼滤波的相位滞后问题。部署双状态 LQR 与速度、加速度前馈后，下层正弦跟踪均方根误差由 5.83° 降至 3.30%，动态相位滞后基本消除。</p>
<div class="work-actions">
<a href="https://github.com/Fredie06/gimbol-task" target="_blank" rel="noopener">代码仓库</a>
<a href="https://github.com/Fredie06/gimbol-task/blob/main/notes/issues.md" target="_blank" rel="noopener">实验复盘</a>
</div>
</article>

<div class="work-tier-label reveal"><span>战队子系统与专项模块</span></div>

<div class="work-minor-stack">
<article id="work-radar-gimbal" class="work-card work-card-minor work-card-minor-media reveal">
<figure class="work-media work-media-minor">
<img src="/images/radar-gimbal.jpg" alt="双并列相机雷达云台实机" loading="lazy">
<span class="media-badge">双并列四轴实机</span>
<span class="media-expand" aria-hidden="true">⤢</span>
</figure>
<div class="work-minor-body">
<div class="work-head">
<h4 class="work-title">双并列相机雷达云台</h4>
<div class="work-metrics">
<span class="metric-chip">500 Hz 在线辨识</span>
<span class="metric-chip">俯仰静差 -91%</span>
</div>
</div>
<div class="work-tags">
<span class="work-tag">STM32F407</span>
<span class="work-tag">Online SysId</span>
<span class="work-tag">GM6020 / LK-MF5015</span>
<span class="work-tag">RT-Thread</span>
</div>
<p class="work-desc">单块 STM32F407 通过双路 CAN 独立驱动左右两台二自由度相机云台（GM6020 + 瓴控 LK-MF5015），实现 1 kHz 串级控制、单台掉线隔离与 Flash 三槽预设斜坡召回。设计板载在线参数辨识模块，支持多频正弦与 Chirp 激励及 500 Hz RAM 采样，实测标定双侧俯仰余弦重力前馈后稳态静差由约 1.8° 压至 0.16° 以内，并抽离沉淀为战队公共控制库通用辨识模块。</p>
</div>
</article>

<article id="work-friction-sysid" class="work-card work-card-minor reveal">
<div class="work-head">
<h4 class="work-title">三摩擦轮发射机构辨识与滤波</h4>
<div class="work-metrics">
<span class="metric-chip">1 kHz 辨识</span>
<span class="metric-chip">空载波动 -64%</span>
</div>
</div>
<div class="work-tags">
<span class="work-tag">STM32F4</span>
<span class="work-tag">SysId</span>
<span class="work-tag">Kalman Filter</span>
<span class="work-tag">Motor Control</span>
</div>
<p class="work-desc">负责三摩擦轮发射机构测速闭环与供弹联锁调试。采集 1 kHz 电流阶跃与自由滑行数据，通过积分最小二乘辨识各轮转动惯量与测量噪声方差；部署一维卡尔曼滤波并整定闭环参数后，10000 rpm 空载转速波动下降超 64%，连续实弹射速更加稳定。</p>
</article>
</div>
</div>
