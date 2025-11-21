# Improved PBFT algorithm for high-frequency trading scenarios of alliance blockchain

## Metadata
CiteKey:: {{citekey}}
Author:: Tang, Song
date:: {{date}}
Journal:: Scientific Reports 2022,12(1):4426  
Tags:: [object Object];  
DOI:: https://doi.org/10.1038/s41598-022-08587-1
Work::

## Files and Links
zotero entry:: [Zotero](zotero://select/library/items/YX9BFSSD)
open pdf:: {{pdf}}

## Abstract
With the continuous development of blockchain technology and the emergence of application scenarios, consensus algorithms are still the bottleneck restricting the number of network nodes and data writing e ciency that blockchain can support. How to improve the performance of alliance blockchains safely and e ciently has become an urgent problem to be solved at present. For the practical Byzantine fault tolerance algorithm (PBFT) commonly used in alliance blockchains, there are some problems, such as large communication overhead, simple selection of master nodes, and inability to expand and exit nodes dynamically in the network. This paper proposes an improved algorithm tPBFT (trust-based practical Byzantine algorithm), which is suitable for the high-frequency transaction scenario of alliance chains and introduces a trust interest scoring mechanism between network nodes to adjust the list of consensus nodes dynamically, simplify the PBFT consensus process and reduce the interaction overhead between network nodes. Theoretical analysis and experiments show that the improved tPBFT algorithm can effectively reduce the amount of information interaction between nodes, improve consensus e ciency and support more network nodes.


----


## Comments
3联盟区块链高频交易场景下的改进PBFT算法
1.发表时间
======
2022年1月
2.研究背景
======
1.区块链技术应用与瓶颈：区块链因去中心化、数据安全且不可篡改的特性，已应用于金融、政府监管、供应链等多领域，但当前系统存在资源消耗过大、交易延迟高的问题，共识算法是制约区块链支持节点数量与数据写入效率的核心瓶颈。
2.现有共识算法缺陷：公共链常用的工作量证明（POW）存在算力消耗与资源浪费，权益证明（POS）有中心化倾向且共识效率低；联盟链广泛使用的实用拜占庭容错（PBFT）算法，存在通信开销大、主节点选择简单、无法动态扩退节点的问题。
3.联盟链高频交易需求：联盟链在高频交易等场景中，对共识效率、节点扩展性要求更高，现有PBFT算法难以满足，需设计适配的高效共识机制。
3.研究意义
======
1.性能提升：通过优化PBFT算法，降低节点间信息交互量，提升共识效率，支持更多网络节点参与，解决联盟链在高频交易场景下的性能短板。
2.扩展性增强：实现节点动态扩退，打破传统PBFT算法节点数量固定的限制，扩大联盟链应用范围，使其可适配更多领域（如碳交易、智能巡检）。
3.安全性保障：引入信任权益评分机制，减少恶意节点被选为共识节点的风险，同时通过合理配置共识节点数量，平衡系统安全性与交易处理效率。
4.问题解决方法
========
1.提出tPBFT算法：基于信任权益评分优化PBFT，将节点分为参与共识的“共识节点”与负责存储验证的“普通节点”，仅共识节点参与共识流程，简化通信链路。
2.设计信任权益评分机制
*   多维度评分指标：结合节点响应延迟、处理延迟、丢包率、历史可用性与可靠性等指标，区分“高质量指标”（如历史可用性，值越高越好）与“低质量指标”（如响应延迟，值越低越好），通过归一化公式统一计算。
*   动态节点调整：固定交易轮次后，将低信任分共识节点降级为普通节点，高信任分普通节点升级为共识节点，同时重置共识节点历史信任分，确保共识节点质量。
3.优化共识流程与节点选举
*   简化共识阶段：将传统PBFT的5个阶段（请求、预准备、准备、提交、回复）简化为3个阶段（准备、提交、回复），且提交与回复阶段仅传输交易哈希列表，减少数据传输量。
*   共识节点配置：共识节点数量可配置（建议≥4），根据场景调整：信任节点组成的联盟链可减少数量提升效率，低可靠性场景可增加数量提升容错性；通过公式“C≥3fc+1”（C为共识节点数，fc为恶意节点数）确保 honest节点主导共识。
*   主节点（Leader）选举：共识节点通过可验证随机函数（VRF）生成随机数，匹配系统随机数的节点当选主节点，避免随机选择的盲目性。
4.降低通信开销：传统PBFT通信次数为“2N²-1”（N为总节点数），时间复杂度O(N²)；tPBFT通信次数为“N+2C²-3C+1”（C为共识节点数），时间复杂度O(C²)，因C≤N，通信压力显著降低。
5.启发
====
1.分层设计提升效率：在分布式系统中，通过“功能分层”（共识节点层与普通节点层）可有效简化核心流程，减少非必要节点参与，降低资源消耗。
2.动态机制适配变化：引入动态调整策略（如节点信任分更新、角色切换），能让系统适应网络环境变化，平衡性能与安全性，避免“一刀切”的设计缺陷。
3.指标量化与平衡思维：解决技术问题时，需将模糊需求（如“节点可靠性”）转化为可量化指标，同时在多目标（如效率、安全、扩展性）间寻找最优解。
前置笔记联盟区块链高频交易场景下的改进PBFT算法
1.区块链资源消耗过大、交易延迟高的问题
====================
算力消耗：以 PoW 为代表的共识机制固有缺陷。
通信消耗：传统 PBFT 协议的低效交互逻辑。
存储消耗：全量数据同步与冗余数据包。
2.联盟链在高频交易等场景中，对共识效率、节点扩展性要求更高
==============================
节点扩展性要求指联盟链需支持大量节点动态接入与退出，同时保持共识性能稳定 —— 高频交易场景中，联盟成员可能包括多家金融机构、交易所，节点数量可能从数十扩展至数百，且部分节点可能因维护、网络故障临时离线，需共识机制在节点规模变化与动态拓扑下仍能高效运行。
3.归一化公式
=======
归一化公式是节点信任权益评分机制的核心组成部分，用于将不同维度、不同量纲的节点性能指标（如响应延迟、历史可靠性等）转换为统一取值范围的标准化数据，为后续计算节点信任值提供基础。该研究针对指标特性差异，设计了两类归一化公式，分别对应 “高优指标” 和 “低优指标”。
4.提交与回复阶段
=========
传统 PBFT 的提交阶段传输包含提案哈希值、视图编号、序列号、消息认证信息的提交消息；回复阶段传输包含视图编号、时间戳、客户端标识、节点编号、操作结果及签名的回复消息。这些消息在保障共识准确性、完整性和客户端获取结果方面意义重大。
5.传统PBFT通信次数
============
1.  **预准备阶段**：主节点（1个）需将客户端请求打包后的预准备消息，广播给其余所有副本节点（共(N-1)个），因此本阶段通信次数为(N-1)次。该阶段的消息仅由主节点单向发送至副本节点，无需副本节点回传，属于“一对多”的广播通信。
2.  **准备阶段**：所有节点（含主节点与副本节点）需将自身收到的预准备消息验证通过后，向全网其他所有节点广播准备消息，形成“两两交互”的通信模式。每个节点需向(N-1)个其他节点发送消息，全网共(N)个节点，因此本阶段通信次数为(N \* (N-1))次。例如(N=4)时，4个节点各向3个节点发消息，总通信次数为(4×3=12)次。
3.  **提交阶段**：通信逻辑与准备阶段一致，所有节点需将确认通过的提交消息向全网其他所有节点广播，同样为“两两交互”模式。因此本阶段通信次数与准备阶段相同，为(N \* (N-1))次。
4.  **回复阶段**：所有节点需将共识后的交易执行结果，单独发送给发起请求的客户端，每个节点向客户端发送1次回复消息，全网共(N)个节点，因此本阶段通信次数为(N)次。
6.TPBFT通信次数
===========
tPBFT算法将网络中的节点划分为共识节点和普通节点。仅共识节点参与共识过程，普通节点则在共识完成后进行消息同步与验证。假设网络中的节点总数为(N)(N >= 4)，共识节点数量为(C)（满足(N >= C)且(C >= 4)），那么普通节点数量为(N - C)。与此同时，该算法将共识过程的核心阶段简化为“准备（Prepare）—提交（Commit）—回复（Reply）”三个阶段。
在准备阶段，主节点（main node）会将打包好的消息广播至其他共识节点，此阶段的通信次数为(C - 1)次。在提交阶段，除主节点（leader node）外，剩余(C - 1)个共识节点需进行消息交互确认，该阶段的通信次数为((C - 1) \* (C - 1))次。在回复阶段，每个节点需以两两交互的方式广播回复消息，此阶段的通信次数为(C \* (C - 1))次。最后，共识过程还需将已确认的交易消息发送至客户端，并同步给(N - C)个普通节点以进行消息验证，这部分的通信次数为(N - C + 1)次。
综上，tPBFT算法执行一次共识过程的总通信次数为(N + 2C^2 - 3C + 1)次。


----


## Extracted Annotations
