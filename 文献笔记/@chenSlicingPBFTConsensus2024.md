# Slicing PBFT consensus algorithm based on VRF

## Metadata
CiteKey:: {{citekey}}
Author:: Chen, Pengyu; Chen, Yuling; Tan, Chaoyue; Yang, Yuxiang; Li, Bo; Huang, Jiachen
date:: 2024-08-19
Journal:: {{publicationTitle}}  
Tags:: ;  
DOI:: 10.1109/Blockchain62396.2024.00084
Work::

## Files and Links
zotero entry:: [Zotero](zotero://select/library/items/FLCHJJD4)
open pdf:: {{pdf}}

## Abstract
Blockchain technology has become a key support for optimizing Consortium Blockchain processes and improving information sharing efficiency. However, existing consortium blockchain consensus algorithms often exhibit declining efficiency and insufficient stability when facing large-scale networks and frequent membership changes, constraining their application in complex Consortium Blockchain scenarios. To address these issues, this paper proposes a Practical Byzantine Fault Tolerance based on Verifiable Random Function (VRSPBFT). VRSPBFT uses the node’s VRF proof value as the election basis, ensuring that more credible and contributive nodes are more likely to become leaders, avoiding malicious abuse. The model also designs a VRF-based instant node joining mechanism, allowing new nodes to quickly join the consensus process without waiting, effectively alleviating the consensus interruption problem caused by frequent changes and improving overall efficiency and continuity. The VRSPBFT model not only provides new technical support for building secure and reliable blockchain-based Consortium Blockchain systems, but also offers valuable references for further optimizing consortium blockchain consensus algorithms. This helps promote the application of blockchain in complex Consortium Blockchain scenarios and facilitate the transparency and efficiency of Consortium Blockchain management.


----


## Comments
基于VRF的切片PBFT共识算法（VRSPBFT）总结
### 一、研究背景与现存问题
1.  **联盟链技术需求**：区块链是优化联盟链流程、提升信息共享效率的关键支撑，可减少传输时间、增强参与者信任，但需适配复杂场景。
2.  **现有共识算法缺陷**：
    
    *   **PBFT算法**：作为典型联盟链共识算法，在**大规模节点参与**时存在性能瓶颈，主要体现在两点：
        
        *   主节点选举：公平性无法保障，易被恶意节点滥用；
        *   动态节点加入：新节点加入需中断共识，重启后效率和连续性下降。
    *   **RSPBFT算法**：虽在一定程度上提升了大规模联盟链网络的共识效率，但主节点选举公平性和动态节点加入优化仍需加强。
3.  **核心痛点**：现有算法难以满足**大规模网络**和**节点频繁变更**场景的效率与稳定性需求，限制联盟链在复杂场景的应用。
### 二、相关知识与现有算法对比
#### 1\. 改进型BFT算法对比
算法名称
核心改进点
优势
不足
tPBFT
引入基于信任的公平评分机制，动态调整共识节点
共识效率、节点扩展性优于PBFT
\-
HotStuff
星型网络拓扑+阈值签名，leader集中收集签名，并行流水线处理交易
大幅提升共识效率
leader节点通信负担重，易网络拥堵
DPNPBFT
双主节点设计
防止单一leader中心化，系统安全性好
\-
AnonymousFox
匿名leader排序算法，一对多消息通信
隐藏leader身份，降低通信开销，提升TPS和安全性
\-
#### 2\. 节点数量优化思路
*   **“委员会+PBFT”模型**：从系统中选部分节点（依据信誉、代币等）组成委员会参与共识，其他节点负责验证同步，提升效率，但委员会权力过大会违反复中心化原则。
*   **VRF随机选委员会**：如Algorand算法，用VRF（可验证随机函数）随机选择节点组成委员会，保证成员不可预测性。
*   **分片/分层架构**：
    
    *   分片：如Elastico，首个BFT分片算法，PoW选委员会并分配至不同组，各组并行处理交易；
    *   分层：如SDMAPBFA（分层代理PBFT）、多层PBFT模型，将节点分组/分层，通过局部共识实现全局共识，降低通信复杂度。
### 三、VRSPBFT模型设计
#### 1\. 框架结构（三大区域）
*   **主区域（Primary-Area）**：
    
    *   定位：模型顶层，负责协调决策；
    *   功能：主节点汇总底层区域排序信息、生成新块并上传至区块链；备用节点协调底层共识消息并传输给主节点。
*   **底层区域（Bottom-Area）**：
    
    *   定位：模型底层，负责消息收集和初始共识；
    *   功能：主节点处理区域内共识消息并上传至主区域，且兼作主区域的备用节点，实现区域间衔接。
*   **灰色区域（Gray-Area）**：
    
    *   定位：隔离潜在不稳定节点；
    *   功能：包含性能差、信誉低或拜占庭节点，通过隔离降低其对系统的负面影响，提升稳定性和包容性。
#### 2\. 核心角色定义
角色名称
所在区域
核心职责
主节点
主区域+底层区域
主区域：打包底层区域消息为区块并上链；底层区域：上传区域内共识消息
备用节点
主区域
备份原始信息，参与区域共识；检测主节点异常时触发主节点选举
灰色节点
灰色区域
低信誉、行为不稳定或拜占庭节点，不参与核心共识，被隔离
#### 3\. 关键机制
##### （1）动态节点加入机制（10步流程）
1.  新节点向主区域leader提交自身NodeInfo；
2.  主区域leader验证NodeInfo，验证通过则返回批准消息及底层区域leader的IP地址；
3.  新节点向各底层区域leader发送数据包，生成延迟表PingList，筛选延迟最小的底层区域leader；
4.  新节点向选定的底层区域leader发送'<join-req, c, mac, ip, pk>Sig'消息（c为授权证书，mac为节点MAC地址，pk为公钥）；
5.  底层区域leader在区域内广播该消息；
6.  区域内节点验证新节点的授权证书c，并记录消息至本地日志；
7.  底层区域leader广播'<pre-join, mac, ip, pk, d, n, v, sig, m>'消息（d为当前共识消息m的哈希摘要，n为消息序号，v为视图号）；
8.  区域内节点验证消息，验证通过后新节点广播'<join, d, n, v, i, j, c>Sig'消息，当收到**2f+1**个不同Join消息时，区域达成新节点加入共识（f为容忍的拜占庭节点数）；
9.  区域内节点将新节点信息写入本地NIT表，并向新节点发送'<join-reply, d, n, v, i, j>Sig'消息；
10.  新节点收到**f+1**个Join-reply消息后，正式加入底层共识区域，输出其加入的底层区域leader信息。
##### （2）改进的主节点选举机制
*   核心技术：引入**VRF（可验证随机函数）**；
*   选举依据：以节点的VRF证明值作为选举基础，确保**可信、贡献度高**的节点更易成为leader；
*   解决问题：
    
    *   避免“富者愈富”效应（防止因随机数偏差导致的中心化优势累积）；
    *   通过多高信誉节点备选，解决主节点单点攻击风险；
    *   VRF的可验证性提升联盟链参与者对共识过程的信任度。
### 四、实验结果与性能优势
通过与传统算法（如VS-PBFT）对比，VRSPBFT在关键指标上表现更优：
1.  **节点加入耗时**：当节点数量较少时，与VS-PBFT差距不大；但节点数量增多（大规模网络场景）时，VRSPBFT的节点加入耗时显著低于VS-PBFT（见图4）。
2.  **共识延迟**：因动态节点加入机制无需中断重启共识，VRSPBFT的共识延迟低于传统算法，且在交易提交率变化时保持稳定（见图5）。
3.  **每秒交易数（TPS）**：在相同交易提交率下，VRSPBFT的TPS更高，交易处理能力更强（见图5）。
### 五、结论与未来展望
1.  **核心贡献**：
    
    *   解决传统联盟链主节点选举不公平、恶意滥用问题；
    *   实现新节点即时加入，避免共识中断，提升系统效率与连续性；
    *   为构建安全可靠的联盟链系统提供技术支撑，为优化联盟链共识算法提供参考。
2.  **未来方向**：进一步优化算法性能，拓展其在更复杂联盟链场景（如大规模物联网+联盟链）的应用，推动区块链技术在联盟链管理中的透明化与高效化。
* * *
### 4\. 关键问题
### 问题1：VRSPBFT算法通过什么设计解决了传统PBFT中主节点选举的公平性问题？具体原理是什么？
**答案**：VRSPBFT通过**引入VRF（可验证随机函数）技术设计主节点选举协议**解决公平性问题，具体原理如下：
1.  选举依据：以节点的**VRF证明值**作为主节点选举的核心依据，而非固定规则或单一指标（如代币持有量），确保**可信且贡献度高**的节点有更高概率成为leader；
2.  VRF特性利用：VRF能生成“不可预测且可验证”的随机数，一方面避免恶意节点通过操控随机数影响选举结果（不可预测性），另一方面其他节点可验证选举过程的合法性（可验证性），防止选举滥用；
3.  规避风险：通过多高信誉节点参与备选，解决传统选举中“富者愈富”的中心化优势累积问题，同时避免单一主节点的单点攻击风险。
### 问题2：VRSPBFT的动态节点加入机制与传统PBFT相比，如何实现“无需等待即可快速加入”？整个流程中关键的共识确认条件是什么？
**答案**：
1.  “无需等待”的实现逻辑：传统PBFT新节点加入需中断共识、重启流程，而VRSPBFT通过**预存共识断点+区域化验证**实现快速加入——在节点加入前记录当前共识消息的唯一序号n，新节点完成认证后直接从序号n继续共识，无需重启整个流程；同时新节点仅需在选定的底层区域内完成验证，无需全网络同步，缩短等待时间。
2.  关键共识确认条件：
    
    *   区域内共识：新节点广播Join消息后，需收到**2f+1**个不同的Join消息（f为系统容忍的拜占庭节点数），表示底层区域节点达成加入共识；
    *   节点自身确认：新节点需收到**f+1**个来自区域节点的Join-reply消息，方可正式加入底层共识区域（2f+1和f+1的设计均符合BFT算法的容错逻辑，确保在存在恶意节点时仍能正确共识）。
### 问题3：在大规模联盟链场景下（节点数量多），VRSPBFT相比传统算法（如VS-PBFT）在性能上的核心优势体现在哪些指标？这些优势的技术根源是什么？
**答案**：
1.  核心性能优势指标：
    
    *   **节点加入耗时**：当节点数量增多时，VRSPBFT的节点加入耗时显著低于VS-PBFT；
    *   **共识延迟**：在相同交易提交率下，VRSPBFT的共识延迟更低；
    *   **TPS（每秒交易数）**：VRSPBFT的交易处理能力更强，TPS更高。
2.  优势的技术根源：
    
    *   节点加入耗时优势：动态节点加入机制通过“区域化验证+断点续接”，避免全网络同步和共识重启，减少大规模节点下的等待开销；
    *   共识延迟优势：主节点选举基于VRF，减少因选举争议导致的延迟；同时动态加入无需中断共识，避免流程重启带来的延迟叠加；
    *   TPS优势：底层区域负责初始共识、主区域集中打包，实现“分层并行处理”，减少大规模节点下的通信冗余；且动态节点加入不影响交易处理，保障TPS稳定性。


----


## Extracted Annotations
