# TD-PBFT: A TDMA-assisted fast and reliable PBFT consensus algorithm for VANETs

## Metadata
CiteKey:: {{citekey}}
Author:: Guo, Yihan; Wu, Jingbang; Zhou, Xianze; Li, Bingzhao; Zhou, Shufen; Wang, Hongyuan
date:: {{date}}
Journal:: {{publicationTitle}}  
Tags:: ;  
DOI:: {{DOI}}
Work::

## Files and Links
zotero entry:: [Zotero](zotero://select/library/items/2BLIZPXF)
open pdf:: {{pdf}}

## Abstract
Data sharing in distributed connected vehicles faces security issue such as data forgery, which endangers road safety. Although solutions have been proposed based on consensus algorithms, they require collaboration of fixed facilities. On the other hand, traditional consensus algorithms such as Practical Byzantine Fault Tolerance (PBFT) in distributed connected vehicles face the challenge of highly dynamic network topology, which leads to low success ratio and high delay. Here we propose the TD-PBFT (Time Division-PBFT) algorithm that utilizes a distributed TDMA algorithm to coordinate the PBFT interaction process to achieve fast and reliable consensus for distributed connected vehicles. To improve the consensus speed, we design a leader node selection method based on the information of neighbor nodes and dynamically adjust the time slot occupancy for the nodes which are involved in the consensus. To improve the success ratio, we utilize the occupancy safety of time slot for selecting consensus nodes. Simulation results show that, compared to the PBFT algorithm in IEEE 802.11p and TDMA configurations, the proposed algorithm significantly reduces the number of unreceived consensus requests from nodes by 67%, effectively improves the stability of the consensus process, and reduces the consensus delay by 18%.


----


## Comments
TD-PBFT：面向车联网的TDMA辅助快速可靠PBFT共识算法
一、研究背景与问题
=========
1.应用场景与需求：车联网（VANETs）中，车辆通过数据共享获取交通、地理信息以支持自动驾驶等关键应用，但恶意车辆可能伪造数据威胁道路安全，需基于共识算法保障数据可靠性。
2.现有方案缺陷：
传统实用拜占庭容错（PBFT）算法在VANETs高动态拓扑下，因多轮广播导致共识成功率低、延迟高。
现有车联网PBFT优化方案需依赖路边单元（RSU）等固定设施，降低了算法通用性，在高动态场景中易失效。
车联网标准MAC协议（如IEEE 802.11p）采用CSMA/CA机制，无RTS/CTS或ACK确认，隐藏终端问题突出，信道冲突进一步降低PBFT性能。
二、核心方案：TD-PBFT算法设计
==================
TD-PBFT算法通过分布式TDMA协议协调PBFT交互过程，结合邻居节点信息与时隙占用安全，优化领导者选择、时隙分配与共识节点集，实现快速可靠共识，无需依赖固定设施。
（一）基础机制：PBFT与TDMA的适配
• PBFT核心角色：客户端节点（发起共识请求）、领导者节点（协调共识，分发信息）、备份节点（参与验证，达成共识），需多轮广播交互，容忍少于1/3节点故障。
• TDMA适配优势：TDMA通过时分复用分配时隙，节点仅在指定时隙传输，避免信道冲突；其“有序时隙”特性与PBFT多轮交互流程匹配，可通过时隙调度降低共识延迟。
（二）三大关键优化设计
1.  领导者节点选择：低延迟+高连通性
• 候选集限制：仅从客户端节点的一跳邻居中选择，确保直接通信，减少多跳转发导致的共识中断。
• 权重计算：综合“时隙间隔”与“邻居数量”两个指标（权重系数α+β=1），公式如下：  其中，|s\_i-s\_c|为节点与客户端的时隙差（ε避免分母为0），d\_i为节点一跳邻居数（归一化处理）。
• 选择规则：选取权重最高的节点作为领导者，确保领导者能快速接收客户端请求（时隙间隔小），且通过高连通性减少拓扑变化导致的共识失败。
2.  时隙占用调整：缩短通信等待时间
• 调整场景：当领导者与客户端的时隙间隔超过帧长的1/2（或领导者时隙在客户端之前且间隔过小）时，触发调整。
• 调整策略：将领导者时隙迁移至客户端时隙后的空闲时隙（优先紧邻空闲时隙），使领导者接收请求后无需长时间等待即可广播，减少共识预准备阶段延迟。
• 效果示例：调整前领导者需等待5个时隙、2帧完成准备阶段；调整后1帧内即可完成，显著降低延迟。
3.  共识集选择：高安全+高容错
• 目标：筛选高时隙安全性、高连通性的节点，避免因节点动态进出导致共识中断。
• 四步筛选流程：
1.  初始筛选：领导者将自身一跳邻居纳入初始候选集（确保低延迟）。
2.  连通性筛选：按一跳邻居数降序排序，选取前2N个节点（N为预设共识集大小，保留冗余以容错），不足则跳过。
3.  安全性筛选：按三跳邻居时隙冲突数（C3H）降序排序，选取前N-1个节点；若数量不足，迭代放宽C3H阈值（最大不超过0.9×最大C3H）。
4.  最终集形成：结合领导者与筛选后的备份节点，组成最终共识集
三、仿真实验与结果
=========
（一）实验设置
• 环境：基于NS3+SUMO，仿真区域为2000m×1400m北京真实路网，车辆节点数200-1000，仿真时长300秒，每0.5秒发起一次共识（共600轮）。
• 对比组：PBFT（IEEE 802.11p）、原始PBFT（TDMA）、TD-PBFT；共识集大小设为5（容忍1个故障节点）和7（容忍2个故障节点）。
• 评价指标：共识成功率、共识延迟、领导者请求接收失败数。
（二）关键结果
1.  共识成功率显著提升：
◦ 与PBFT（IEEE 802.11p）相比，TD-PBFT在5节点集、7节点集分别提升85%、66%（原始PBFT-TDMA分别提升78%、58%）。
◦ 与原始PBFT（TDMA）相比，TD-PBFT平均提升7.4%，因共识集筛选降低了时隙冲突与拓扑变化影响。
2.  共识延迟有效降低：
◦ 与原始PBFT（TDMA）相比，TD-PBFT在5节点集、7节点集分别降低19%、17%，延迟累积分布曲线更靠左。
3.  领导者可靠性更高：
◦ TD-PBFT领导者请求接收失败数显著减少，5节点集平均降低60%（1000节点时仍降低21%），7节点集平均降低74%，验证领导者选择策略有效性。
四、结论与价值
=======
1.  核心结论：TD-PBFT无需依赖固定设施，通过TDMA适配与三大优化，解决了VANETs中PBFT“成功率低、延迟高”的问题。
2.  关键价值：
◦ 通用性：不依赖RSU，适用于高动态车联网场景。
◦ 性能：共识成功率提升85%（vs IEEE 802.11p PBFT），延迟降低19%（vs 原始TDMA PBFT），请求失败数减少74%。
3.  应用场景：适用于需高可靠数据共享的车联网场景（如自动驾驶、协同感知）。


----


## Extracted Annotations
