# A parallel consensus mechanism using PBFT based on DAG-lattice structure in the internet of vehicles

## Metadata
CiteKey:: {{citekey}}
Author:: Zhang, Xiaodong; Li, Ru; Zhao, Hui
date:: 2023-03-15
Journal:: IEEE Internet of Things Journal  
Tags:: [object Object];  
DOI:: 10.1109/JIOT.2022.3222217
Work::

## Files and Links
zotero entry:: [Zotero](zotero://select/library/items/8WREV549)
open pdf:: {{pdf}}

## Abstract
The blockchain technology in the Internet of Vehicles (IoV) can be applied to solve security problems. Due to the high dynamics and resource constraints of the IoV, the traditional single-chain blockchain system is not suitable for the practical scenarios. In our previous work, we proposed a lightweight blockchain architecture based on the directed acyclic graph lattice (DAG-lattice) structure for the IoV. However, the current consensus algorithms are not suitable for the previous architecture mentioned above. Therefore, this article proposes a parallel consensus mechanism based on the DAG-lattice structure in the IoV using practical Byzantine fault tolerance (PBFT) as consensus algorithm. This mechanism solves the problem of low efﬁciency of PBFT caused by too many consensus nodes and the mobility of nodes by adopting the method of network sharding, and meanwhile to ensure that transactions can be reached on consensus parallelly. To avoid the selection of primary nodes from being predicted in advance, this article proposes a primary node selection method based on veriﬁable random function (VRF). Moreover, a method is proposed of selecting transactions based on weighted round robin (WRR) scheduling to motivate nodes for the purpose of maintaining a high reputation score. Finally, the performance of the proposed scheme is veriﬁed by experiments whose results show that the proposed consensus mechanism shows better performance than other comparable schemes in terms of the time added to the blockchain, transaction per second (TPS), consensus success rate, and the time of obtaining transaction. And the proposed mechanism is less dependent on roadside unit (RSU).


----


## Comments
基于DAG-Lattice结构的PBFT并行共识机制
一、研究背景与问题
=========
• 核心场景：车联网（IoV）中基于区块链的安全交易共识，适配之前提出的轻量级DAG-Lattice架构（V-Lattice），支持车辆与路侧单元（RSU）作为节点。
• 现存痛点：传统单链区块链不适应IoV高动态性与资源约束；PBFT共识算法节点过多时通信复杂度高（O(n²)）、效率低；节点移动易导致共识中断；主节点选择易被预测；依赖RSU导致无覆盖区域共识失效。
1.  传统单链区块链不适应IoV高动态性，交易并行处理能力差，无法匹配多节点同时发起事务的需求。——>适配DAG-Lattice结构
2.  传统PBFT共识通信复杂度高（O(n²)），节点过多时效率极低，且流程冗余（多轮广播）不适配车载资源约束。——>动态网络分片+简化PBFT流程
3.  主节点选择易被预测，恶意节点可提前布局攻击，影响共识安全性。——>VRF主节点选择机制
4.  IoV节点（车辆）移动性强，共识过程中易断连，且对RSU依赖度高，无RSU区域共识易失效。——>分片节点筛选+多跳通信+RSU转发
5.  共识节点质量参差不齐，恶意节点（拜占庭节点）可能破坏共识，且缺乏激励节点良性参与的机制。——>声誉机制+WRR调度+拜占庭容错
二、核心方案：基于DAG-Lattice的PBFT并行共识机制
===============================
1.整体架构
------
• 基础结构：DAG-Lattice架构，每个节点（车辆/RSU）拥有独立账户链，支持多交易并行共识。
• 核心逻辑：通过网络分片筛选共识节点，结合VRF选主、WRR事务调度，实现无需RSU参与的高效PBFT共识，RSU仅负责消息转发与节点声誉更新。
2.关键技术
------
### （1）动态网络分片
按交易需求，从车联网节点中筛选部分节点组成专属共识子集（分片），仅该子集参与对应交易的共识验证，而非全网络节点参与。
• 筛选逻辑：选取交易生成节点M跳内（范围过滤）、移动稳定（速度/方向与生成节点接近）（稳定性过滤）、声誉值超阈值ΔR（声誉过滤）的节点组成共识集S\_Final。
• 动态调整：通过BFS算法获取M跳节点，自适应调整M值，确保共识节点数在Num\_min^cons（共识节点数的最小值）与Num\_max^cons之间，若节点数＜Num\_min^cons，增大M值以扩大搜索范围；若节点数＞Num\_max^cons，随机选取Num\_max^cons个节点；若在区间内，直接确定为最终共识集S\_Final。避免拜占庭节点占比超1/3。
### （2）事务选择机制
事务选择机制是车联网共识系统中，决定“哪些节点的哪些事务优先进行共识验证”的规则，核心是兼顾效率与公平性，同时激励节点良性行为。
• 队列设计：为每个节点账户建立消息类（如路况分享、充电请求等）、声誉类（如声誉更新、恶意行为记录等）两个事务队列，两个队列独立运行，支持并行调度，避免不同类型事务相互阻塞，提升整体处理效率。
• WRR调度（加权轮询调度）
权重分配：以节点的声誉值为依据，计算每个节点的选择权重（单个节点权重=自身声誉值÷所有参与节点声誉值总和）。
调度逻辑：按权重比例分配事务共识机会，权重越高的节点，其队列中的事务被选中进行共识的概率越高，实现高声誉节点事务优先处理。
核心目的：通过“高声誉→高优先级”的关联，激励节点遵守规则、维持高声誉，减少恶意行为，保障共识系统的可靠性。
### （3）VRF主节点选择
• 随机性保障：以交易生成节点最新区块哈希为种子，结合节点私钥生成可验证随机数（随机数用于判定是否当选，验证证明用于让其他节点核实合法性），避免主节点被提前预测。
• 冲突处理：若多个节点符合条件，选择系统时间戳最早的节点；时间戳相同时，优先选择高声誉节点。
### （4）简化PBFT共识流程
• 阶段优化：合并主节点选择与预准备阶段，省去请求阶段（主节点本身就是事务发起相关的候选节点，来自共识集S\_Final，同时承担客户端角色），包含预准备、准备、提交、回复四阶段。
传统流程：先选主节点（所有候选节点发验证信息→确定主节点）→ 主节点单独发预准备消息；
论文优化：候选节点在发送VRF验证消息时，直接将“预准备消息的核心内容（事务标识、视图号、序列号）”附加在验证消息中一起广播——相当于“竞选主节点的同时，就把预准备消息发出去了”。
单条消息量确实增加，但“轮次减少”的收益更关键：
• 单条消息的增量：VRF验证消息（随机数+证明）本身是轻量级密码学数据（字节数少），附加的预准备核心内容（事务标识、视图号、序列号）也只是简单的哈希值和编号（无冗余数据），单条消息的增量可忽略。
• 轮次减少的收益：传统流程是“候选节点发VRF验证消息（第1轮）→ 确定主节点→ 主节点单独发预准备消息（第2轮）”，需2轮全分片广播；论文优化后是“1轮广播=VRF验证消息+预准备核心内容”，直接减少1轮全分片通信。
• 容错能力：支持最多1/3拜占庭节点，共识节点通过多跳通信与RSU转发保障消息可达性。
三、核心优势与实验结果
===========
1.  性能提升
• 共识效率：较PoD-Sc方案，共识时间（T\_cons）更短，区块链上链时间（T\_add）受节点数量变化影响小。
• 吞吐量：TPS随节点数量增加逐步提升，显著优于单链结构与传统PBFT方案。
• 共识成功率：分片方案在任意节点数量下成功率接近100%，远高于分布式节点选择方案。
• 事务获取时间：无论获取节点是否靠近交易生成节点，T\_obtain均更短，传输延迟可忽略。
2.  低RSU依赖
• 无RSU部署时仍能维持高共识成功率，仅在节点密度极低时需RSU辅助转发，部署成本更低。
四、未来工作
======
1.  支持多事务打包共识，进一步提升共识效率。
2.  研究根据交通环境动态适配网络分片的阈值参数。
五、一些问题
======
1.DAG-Lattice
-------------
V-Lattice 就是：为汽车量身做的“多车道记账本”，每个车有自己的记账通道，交易能并行处理（不堵车），而且计算简单、不费电（适合汽车），还能适应汽车跑着走的动态场景，专门解决车联网里数据/交易处理的效率和资源问题。
DAG-Lattice 是“多车道+互通桥”结构：
• 每个节点（汽车/RSU）都有自己的“专属车道”（叫“账户链”）：比如你的车发的所有交易（传路况、付充电费），都记在你自己的“车道”上，不用跟别人挤；
• 车道之间有“互通桥”：如果两辆车有交易（比如你给充电桩付电费），就通过“桥”把两条车道的交易关联起来，大家都能验证，不用全堆在一条道上；
• 没有“先后顺序强制要求”：多辆车的交易能同时处理（并行共识），就像多车道同时通车，效率直接翻倍。
2.RSU中继转发（补充保障）
---------------
• 逻辑：RSU（路侧单元）仅作为“消息中转站”，不参与共识决策（不验证消息、不投票），仅接收共识节点的消息并转发给覆盖范围内的其他节点。
• 作用：当多跳通信链路不畅（如节点密度低、中间节点断连）时，RSU可弥补链路缺口，确保消息能覆盖到共识集中的所有节点。
RSU的角色：仅为“辅助转发”，而非“必需组件”，其作用是进一步降低断连风险，而非决定消息是否可达，因此无RSU时仍能维持高共识成功率。
六、学习
====
1.我们目前的共识集仅考虑连通性（1跳邻居数）+时隙安全性（C3H值），未考虑节点移动稳定性。
◦ 新增“移动稳定性筛选”：计算候选节点与客户端节点的速度差、方向一致性，仅选择移动状态接近的节点（避免共识过程中节点快速脱离网络）；
◦ 叠加“声誉值筛选”：引入节点历史共识成功率、是否发送虚假消息的声誉评估（参考DAG-PBFT的声誉机制），进一步排除潜在恶意节点。
2.动态调整分片范围：借鉴DAG-PBFT的“M值自适应”，TD-PBFT可根据节点密度动态调整共识集的1跳/2跳范围（节点疏时扩大范围，节点密时缩小范围），确保共识集规模稳定在“Num\_min^cons~Num\_max^cons”，避免因节点过少导致共识失败。
3.是否也可以合并主节点选举与预准备阶段？TD-PBFT的主节点在当选后，直接将“预准备消息”附加在选举结果中广播，减少一轮全分片广播，降低通信开销。


----


## Extracted Annotations
