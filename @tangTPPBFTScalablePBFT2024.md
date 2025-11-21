# TP-PBFT: A scalable PBFT based on threshold proxy signature for IoT-blockchain applications

## Metadata
CiteKey:: {{citekey}}
Author:: Tang, Fei; Xu, Tingxian; Peng, Jinlan; Gan, Ning
date:: 2024-5-1
Journal:: IEEE Internet of Things Journal  
Tags:: [object Object];  
DOI:: 10.1109/JIOT.2023.3347232
Work::

## Files and Links
zotero entry:: [Zotero](zotero://select/library/items/PYE26PIP)
open pdf:: {{pdf}}

## Abstract
Consensus protocol is one of the core technologies of Internet of Things (IoT)-blockchain applications, which is used to ensure the consistency of data between terminal devices that do not trust each other. Practical Byzantine fault tolerance (PBFT) is a typical consensus algorithm. Due to its advantages of low computational power and complexity, PBFT is deemed more suitable for IoT-blockchain applications. PBFT can tolerate 1/3 faulty nodes in a blockchain network, which can be malicious or unresponsive. In this work, if a node does not respond to messages from other nodes, it can be regarded as an ofﬂine node. Therefore, when more than a third of the nodes go ofﬂine, the blockchain network breaks down. However, in IoT applications, this situation is likely to occur and greatly limits the security and stability of IoT-blockchain networks. In order to solve the above problem, we propose a novel threshold proxy signature-based PBFT (TP-PBFT) consensus for IoT-blockchain applications. We construct a new threshold proxy signature scheme that enables the proxy signers to sign messages on behalf of the ofﬂine nodes. In addition, we design a “two-step clustering” method to construct a double-layer architecture that improves the scalability of PBFT. Meanwhile, a reputation mechanism is introduced to evaluate the quality of the nodes. The experimental results show that our TP-PBFT consensus protocol can reach consensus when the number of ofﬂine nodes more than 1/3.


----


## Comments
基于阈值代理签名的可扩展PBFT（TP-PBFT）总结
一、研究背景与核心挑战
===========
**传统PBFT的三大核心挑战**：
*   **扩展性差**：依赖全节点间通信，通信复杂度为**O(n²)**（n为节点数），仅支持≤100节点，与IoT中“海量终端设备”需求冲突。
*   **离线容忍性低**：仅能容忍**1/3以下节点离线**，IoT中设备故障、网络波动易导致超1/3节点离线，引发系统瘫痪。
*   **灵活性不足：**适配静态网络拓扑，节点动态加入/退出需停止整个系统，不符合IoT节点“频繁上下线”特性。
二、TP-PBFT算法设计
=============
#### 1\. 双层架构：两步聚类构建——解决“设备太多、效率低”——把设备分小组 全局大讨论=局部小讨论+代表汇总
通过“K-Medoids初始聚类（按距离分组）+CURE多代表点优化”，将IoT终端节点划分为**顶层集群**和**底层集群**，步骤如下：
1.  选**信誉值top n₁**的节点作为初始聚类中心（n₁为顶层集群节点数）。
2.  用K-Medoids完成初始聚类，非中心节点加入“距离最近的聚类中心”所在集群，每个底层集群节点数为n₂（n₂可不同）。
3.  二次聚类：以“聚类中心间距离”为相似度，合并最接近的集群，直至每个集群拥有**λ个代表点（RP）**（λ=20，实验验证λ>10时聚类效果最优）。
    
    *   顶层集群：由所有RP组成，负责全局共识，节点数需满足n₁≥3f₁+1（f₁为顶层容忍故障数）。
    *   底层集群：由各集群内非RP节点组成，负责局部数据收集与初始共识，节点数需满足n₂≥3f₂+1（f₂为底层容忍故障数）。
#### 2\. 阈值代理签名方案（TP-SM2）——解决“设备离线多、系统瘫痪”——**让靠谱的 “底层设备” 替 “离线的顶层设备” 签字投票**
*   **核心目标**：当顶层集群超1/3节点离线时，由底层集群节点代离线RP投票，保障共识继续。
*   **参与角色**：原始签名者（顶层RP）、代理签名者（底层集群节点）、验证者（任意顶层节点）。
*   **关键流程**：
    
    1.  **代理授权**：原始签名者A生成随机数K\_A，代理组B生成随机数K\_B，交互生成授权信息（G\_A, G\_AB, s\_A,i）。G\_A 是 K\_A 对应的公开信息，G\_AB 是 K\_A 和 K\_B 结合的公开信息，s\_A,i 是给每个代理者的 “个人委托码”。
    2.  **授权验证**：代理组（底层节点）会用原始签名者的 “公钥 P\_A”（验证授权信息 —— 核心是检查 “s\_A G\_A = r\_AB' P\_A”（用公开信息验证委托码合法性），验证通过后，每个代理者会把 “个人委托码 s\_A,i” 和自己的 “随机数 k\_i'” 结合，生成 “代理密钥 d\_B,i”—— 这一步是 “代理者确认委托有效”，防止收到假的委托信息。
    3.  **阈值签名生成**：t个代理者（必须满足 t = 系统能容忍的拜占庭节点数 f+1，比如 f=2 个捣蛋代理者，t=3，确保就算 2 个代理者乱签，3 个诚实代理者也能生成正确签名）协作生成签名片段s\_i，通过插值公式重构完整签名s = (d\_B⁻¹(τ + r) - r) mod q（τ为随机数，r为哈希相关值）（拼拼图）。这一步是 “保证替签的真实性”，避免单个代理者伪造签名。
    4.  **签名验证**：验证者用A的公钥P\_A验证R = r（R = (e' + x₃) mod q，e'为消息哈希），确保签名合法。
#### 3\. 双模式共识流程
TP-PBFT根据“离线节点比例”分为两种模式（代表到齐和代表请假多），底层集群始终执行标准PBFT，顶层集群根据情况切换：
共识模式
触发条件
核心流程
关键规则
正常模式
离线节点≤1/3
沿用 PBFT 经典三阶段，流程简单高效
顶层节点数n₁≥3f₁+1，需收到2f₁个prepare、2f₁+1个commit
特殊模式
离线节点>1/3
在正常模式基础上增加2个阶段：1. Complain：未收足消息的节点广播投诉，记录离线节点ID2. Threshold Proxy Signing（阈值代理签名）：底层代理者代离线RP签名，需t=f₁+1个代理者协作
需收到2f₁ - 已收消息数 个重构签名，方可进入下一阶段
#### 4\. reputation驱动的节点管理——解决“设备加退麻烦、系统乱”——给设备“打分”
初始分数0.5
*   **打分维度（4 个）**：
    
    ① 不完整率：设备没完成 “商量” 的次数（比如经常不回复消息）；
    
    ② 恶意率：设备发错误 / 伪造数据的次数；
    
    ③ 活跃度：设备在线时间、响应速度；
    
    ④ 交易规模因子：设备处理过多少数据（类似 “干活多少”）。
    
*   **实时更新**：每轮共识后，根据节点表现更新reputation值valᵢ。
*   **节点清退**：若valᵢ<0.5，底层集群直接清退该节点并补充高val节点；顶层集群则打散该节点所在集群并重新聚类。如果是组长分数低，就重新分组选新组长。
*   **信誉增长率**：新节点初始增长率为50%，后续通过公式R(t) = \[(valᵢ/valᵢ,t)^(1/(t-1)) - 1\]×100%计算，用于筛选共识节点。
三、实验验证与性能优势
===========
实验环境：Intel AMD Ryzen 5 PRO 3500 CPU（2.10GHz）、Ubuntu 20.04.2LTS、Go 1.17.1，模拟1000个IoT节点（10个底层集群，每集群100节点+20个RP）。
#### 1\. 关键性能指标对比
对比维度
TP-PBFT
传统PBFT
K-PBFT（同架构对照组）
签名耗时
平均0.110s（TP-SM2）
\-
\-
通信开销
双层通信：Y=2×(Nλ/k)(Nλ/k -1) + 2k(k-1)（k为集群数）
单层通信：X=2N(N-1)
通信量与TP-PBFT接近，但无离线容错能力
共识延迟
略高于K-PBFT（因增加代理签名），但在700ms内（可容忍）
随节点数增加呈指数上升
低于TP-PBFT，但超60个节点离线时失效
离线容忍性
超1/3节点离线（如200个顶层节点中70个离线）仍能共识
超66个节点离线即瘫痪
超60个节点离线即瘫痪
#### 2\. 核心结论
*   **签名效率**：TP-SM2与原始SM2签名耗时接近（0.110s vs 0.106s），引入阈值代理未显著降低效率。
*   **扩展性**：当节点数N=4000时，TP-PBFT通信量仅为传统PBFT的1/10以上，适配海量IoT节点。
*   **离线容忍性**：突破“1/3离线上限”，是首个在IoT场景中“超1/3节点离线仍能达成共识”的PBFT变体。
四、研究价值与创新点
==========
1.  **架构创新**：“两步聚类”构建双层架构，每个集群含多个RP，缓解传统分层方案的“单点故障”问题（如某RP离线，同集群其他RP可替代）。
2.  **技术突破**：TP-SM2阈值代理签名方案，首次实现“超1/3节点离线时的代理投票”，保障共识连续性。
3.  **系统净化**：reputation机制从4维度动态评估节点，逐步清退恶意/低活性节点，提升系统鲁棒性。
* * *
五. 关键问题
=======
### 问题1：TP-PBFT的“两步聚类”与传统K-Medoids聚类相比，在架构安全性上有何优势？如何解决“单一聚类中心离线”的问题？
**答案**：
1.  传统K-Medoids聚类的缺陷：每个集群仅1个聚类中心（即顶层节点），若该中心离线，整个集群的共识数据无法上传至全局，导致“集群级故障”。
2.  TP-PBFT“两步聚类”的优势：
    
    *   引入**多代表点（RP）**：每个集群通过二次聚类生成λ个RP（实验中λ=20），所有RP共同组成顶层集群，避免“单一中心依赖”。
    *   相互监督机制：同集群内的RP会交叉验证彼此提交的共识数据（如顶层主节点RP需经同集群其他RP验证数据有效性），降低单一RP恶意篡改风险。
    *   故障冗余：即使某集群内部分RP离线，剩余RP仍可代表集群参与顶层共识，只要顶层集群整体离线节点≤1/3（或超1/3时触发代理签名），即可维持共识。
### 问题2：TP-PBFT的“特殊模式”（超1/3节点离线）与正常模式相比，在共识延迟上增加的主要原因是什么？该延迟是否会影响IoT场景的实时性需求？
**答案**：
1.  延迟增加的主要原因：
    
    *   **Complain阶段耗时**：节点需等待“当前阶段超时”（如prepare阶段超时100ms）后广播投诉消息，再等待其他节点反馈，增加约100-200ms。
    *   **阈值代理签名阶段耗时**：需完成“代理者收集签名片段→插值重构完整签名→广播至顶层集群”流程，涉及t个代理者的交互（t=f+1，实验中f=66时t=67），增加约100-150ms。
    *   综上，特殊模式比正常模式多耗时约200-350ms，主要来自“超时等待”和“代理签名交互”。
2.  对IoT实时性的影响：
    
    *   **可容忍性**：实验中特殊模式的总共识延迟约为600-700ms，而IoT典型场景（如智能电网交易、车联网数据同步）的实时性要求为“≤1s”，该延迟在可接受范围内。
    *   **优化空间**：可通过“动态调整超时时间”（如根据历史离线率缩短/延长超时）、“预分配代理者”（提前指定每个RP的代理节点组）进一步降低延迟，未来可适配更高实时性需求的场景（如工业控制）。
### 问题3:两步聚类
### 步骤 1：选 “靠谱的组长”—— 初始聚类中心（对应 “信誉值 top n₁”）
*   学校选组长的逻辑：不随便选，要挑 “平时表现好、责任心强” 的学生（比如作业全交、不迟到）；
*   TP-PBFT 的逻辑：从所有 IoT 设备里，选**信誉值最高的 n₁个设备**当 “初始组长”（聚类中心）。这里的 “信誉值” 就是之前说的 “val”，由设备的 “不偷懒（不完整率）、不撒谎（恶意率）、常在线（活跃度）、干活多（交易规模因子）” 决定 —— 只有靠谱的设备，才能当组长统筹局部共识。
### 步骤 2：学生按 “座位近” 分组 ——K-Medoids 初始聚类
*   学校分组逻辑：让学生 “选离自己座位最近的组长”，比如 1 班组长在教学楼 1 楼，2 班组长在 2 楼，学生就近加入，最后每个班大概 100 人；
*   TP-PBFT 的逻辑：用 “K-Medoids 算法”（不用记名字，核心是 “按物理距离分组”），让所有非组长设备（比如工厂里的传感器）“加入离自己物理位置最近的初始组长所在的组”，形成一个个 “底层集群”。每个底层集群的设备数 n₂可以不一样（比如 1 楼传感器多，n₂=120；2 楼少，n₂=80），但要保证 “每个组能自己商量事”（后面会说 n₂≥3f₂+1 的原因）。
### 步骤 3：给每个班加 “备用组长”——CURE 多代表点优化（二次聚类）
*   学校的问题：如果某个班的组长请假了，这个班就没法提交讨论结果了 —— 所以得给每个班加几个 “备用组长”，比如每个班 20 个，就算 1 个请假，其他 19 个还能代表班级；
*   TP-PBFT 的逻辑：第一次聚类后，每个组只有 1 个组长（初始聚类中心），万一这个组长离线，整个组的共识就断了。所以要做 “二次聚类”：
    
    1.  把 “距离近的初始组长” 对应的组合并（比如 1 班和 2 班组长离得近，就合并成一个大组）；
    2.  合并后，给每个大组配**λ 个代表点（RP）**（实验里 λ=20，相当于 20 个备用组长），这些 RP 共同组成 “顶层集群”，负责最终的全局共识；
    3.  原来组里的非组长设备，还是留在 “底层集群”，负责收集自己周边的数据（比如传感器采集温度），先在组内商量出统一结果，再交给自己组的 RP。


----


## Extracted Annotations
