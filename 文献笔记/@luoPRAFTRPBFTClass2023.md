# PRAFT and RPBFT: a class of blockchain consensus algorithm and their applications in electric vehicles charging scenarios for V2G networks

## Metadata
CiteKey:: {{citekey}}
Author:: Luo, Haoxiang; Yu, Hongfang; Luo, Jian
date:: 2023
Journal:: Internet of Things and Cyber-Physical Systems  
Tags:: [object Object];  
DOI:: 10.1016/j.iotcps.2023.02.003
Work::

## Files and Links
zotero entry:: [Zotero](zotero://select/library/items/2HA3TL6Z)
open pdf:: {{pdf}}

## Abstract
With the improvement of people's awareness of environmental protection, electric vehicles (EVs) are becoming more and more popular, and the issue of vehicle to grid (V2G) energy trading is also put on the agenda. To protect the security and privacy of EVs when they trade energy with the grid, many scholars have introduced the emerging blockchain technology. However, there are few studies on the blockchain consensus algorithm for the EVs charging scenario, while the consensus is exactly the core technology in blockchain for reaching agreement in distributed systems, which to some extent determines the efﬁciency of V2G. Therefore, aiming at the above scenario, this paper proposes two low-complexity consensus algorithms, namely (PBFT-enabled RAFT) PRAFT and (RAFT-enable PBFT) RPBFT, which are combined the typical blockchain consensus PBFT and RAFT, and can be respectively applied to two EVs charging scenarios. In our V2G model, charging piles (CPs) and charging stations (CSs) will participate in the blockchain consensus as nodes. Through theoretical analysis and simulation, and compared with other methods, these two consensus algorithms have high scalability, low communication complexity, low storage overhead, high throughput, and low latency. Meanwhile they can also avoid the risk of Byzantine leader in RAFT. Finally, we demonstrate the two consensus algorithms in a real charging scenario, which show their transaction latency and energy consumption can well adapt to the EVs charging scenario in V2G networks.


----


## Comments
PRAFT和RPBFT：区块链共识算法及其在V2G网络电动汽车充电场景中的应用
1.发表时间
======
2023年
2.研究背景与问题
=========
*   电动汽车普及推动V2G能源交易发展，但传统集中式能源交易依赖第三方，使电动汽车面临位置信息泄露导致非法追踪等安全隐私威胁。
*   现有研究多聚焦区块链对充电数据的安全保护，极少关注V2G电动汽车充电场景下的区块链共识算法。
*   公共区块链常用的PoW、PoS，私有或联盟链常用的PBFT、RAFT，难以满足V2G网络中大量电动汽车、充电桩（CPs）、充电站（CSs）对高效性和可扩展性的需求，且需针对电动汽车充电（CPs到EVs信息）和放电（EVs到CPs信息）两种场景设计特定共识算法。
为此，本文针对上述场景，结合典型区块链共识协议PBFT与RAFT，分别适用于充电站-充电桩（CSs-CPs）和充电桩-充电站（CPs-Cs）双向信息流的V2G网络共识算法PRAFT与RPBFT。在我们的V2G模型中，充电桩（CPs）与充电站（CSs）将以节点形式参与区块链共识。
3.核心方法与创新点
==========
由于RAFT算法的共识结果主要由Leader节点决定，为避免RAFT的Leader篡改消息，在PRAFT与RPBFT中我们都优先进行PBFT共识。
PRAFT：以PBFT为框架，将PBFT中达成共识的节点作为后续RAFT阶段的领导者，网络中主节点参与PBFT共识，从节点参与RAFT共识。
1.客户端通知主节点中的Replica 0启动PBFT共识，主节点按PBFT流程完成所有步骤。
2.客户端接收各主节点共识消息后依次哈希，并将哈希值上传至云端存档，防止主节点在RAFT中作为领导者时传播虚假消息。
3.进入RAFT共识阶段，此前的主节点作为RAFT中的领导者，与组内从节点（网络中的从节点）进行RAFT共识。
4.各领导者向其从节点发布PBFT阶段的共识结果，从节点哈希接收的消息并与云端哈希值对比，一致则进行组内RAFT共识，信任并存储领导者消息，最终完成PRAFT共识。
RPBFT：网络中的节点按特定规则分组，组内进行PBFT共识并选举组内主节点，再通过各小组选举出的主节点进行RAFT共识。
1.网络节点先分组，组内进行PBFT共识，共识完成后客户端将各组共识结果哈希并发送至云端存储。
2.各组按特定规则（由具体应用环境决定）选举组内主节点，再从这些主节点中按规则选举出领导者，其余主节点作为追随者，领导者向追随者传递共识消息。
3.追随者哈希接收的消息并与云端哈希值对比，一致则进行RAFT共识，信任并存储领导者消息，最终完成RPBFT共识。
电动汽车身份具有动态变化特性，需区块链系统实时执行注册与身份撤销操作，这将降低系统运行效率，因此不将其纳入共识节点。
4.结果与分析
=======
这两种算法结合PBFT和RAFT协议设计而成，我们对其通信复杂度、可扩展性、共识安全性和存储开销进行了系统分析，能有效规避RAFT协议的领导者拜占庭问题。
通过仿真实验发现，PRAFT和RPBFT在通信复杂度、可扩展性、存储开销及吞吐量等指标上具有显著优势。最后在真实充电场景中验证了两种算法的交易延迟与能耗表现。这些优异的仿真与实验性能表明，本成果对V2G网络下的电动汽车充电场景具有重要应用价值。


----


## Extracted Annotations
