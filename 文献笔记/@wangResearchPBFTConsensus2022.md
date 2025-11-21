# Research on PBFT consensus algorithm for grouping based on feature trust

## Metadata
CiteKey:: {{citekey}}
Author:: Wang, Yong; Zhong, Meiling; Cheng, Tong
date:: 2022-07-22
Journal:: Scientific Reports  
Tags:: [object Object];  
DOI:: 10.1038/s41598-022-15282-8
Work::

## Files and Links
zotero entry:: [Zotero](zotero://select/library/items/WM3BDJHU)
open pdf:: {{pdf}}

## Abstract
Abstract
            The consensus mechanism is the core of the blockchain system, which plays an important role in the performance and security of the blockchain system . The Practical Byzantine Fault Tolerance (PBFT) algorithm is a widely used consensus algorithm, but the PBFT algorithm also suffers from high consensus latency, low throughput and performance. In this paper, we propose a grouped PBFT consensus algorithm (GPBFT) based on feature trust. First, the algorithm evaluates the trust degree of nodes in the transaction process through the EigenTrust trust model, and uses the trust degree of nodes as the basis for electing master nodes and proxy nodes. Then, the algorithm divides the nodes in the blockchain system into multiple groups, and the consensus within each independent group does not affect the other groups, which greatly reduces the communication overhead of the consensus process when the number of nodes in the system is large. Finally, we demonstrate through theoretical and experimental analysis that the GPBFT algorithm has a significant improvement in security and performance.


----


## Comments



----


## Extracted Annotations




1.发表时间


2022年7月22日




2.研究背景




区块链共识机制的发展与需求：自2008年中本聪提出比特币以来，区块链技术得到广泛关注，共识机制作为其核心，直接影响系统性能与安全性。现有经典共识算法包括工作量证明（PoW）、权益证明（PoS）、委托权益证明（DPoS）、实用拜占庭容错（PBFT）及Raft等，但各有缺陷：PoW能耗高、吞吐量低；PoS易分叉、存在安全漏洞；DPoS依赖节点投票，仍有中心化风险；而PBFT虽在延迟、资源需求和节点扩展性上表现较好，却面临节点规模扩大时通信开销剧增、节点共识效率低的关键问题，难以适配大规模区块链系统。


传统PBFT算法的核心缺陷：一是通信开销过大，PBFT在预准备、准备、确认阶段需全节点广播消息，节点数量增加时，通信次数呈多项式级增长，消耗大量带宽；二是节点共识效率低，缺乏统一高效的节点协作机制，且主节点选择不合理，未考虑恶意节点影响——传统PBFT仅容忍节点故障，未防范主节点作恶，一旦主节点恶意，将严重威胁系统稳定性；三是现有PBFT改进算法的不足，如部分分组改进算法（如Zhang等提出的分组PBFT）虽提升通信效率，却忽视安全性；Feng等的分层PBFT增加代理节点负担且未解决安全问题；Gao等的T-PBFT虽引入EigenTrust模型，仍未充分保障算法安全性，无法同时兼顾通信效率、共识安全与节点扩展性。


信任模型与分组技术的应用潜力：EigenTrust信任模型可通过直接信任值、间接信任值和全局信任值综合评估节点可靠性，为筛选可信节点提供依据；分组技术则能将全节点共识拆分为局部共识，减少节点间交互范围，二者结合有望解决PBFT的核心缺陷，为共识算法优化提供新路径。




3.研究意义




降低通信复杂度，提升系统扩展性：通过将全节点共识拆分为分组内共识与组间代理节点共识，大幅减少节点通信次数，使算法在节点数量增加时仍能保持较低通信开销，突破传统PBFT在大规模节点场景下的应用瓶颈，提升区块链系统的可扩展性。


增强共识安全性，防范恶意节点：引入EigenTrust信任模型评估节点信任值，并以此作为主节点与代理节点的选举依据，降低恶意节点成为核心节点的概率；同时明确故障容错边界（如组内副本节点故障不超过1/3、代理节点故障不超过1/3时系统正常运行），提升算法对恶意节点的容错能力，保障系统稳定性。


优化共识效率，提升系统性能：分组共识模式缩短局部共识周期，结合信任值选举的高效核心节点，减少共识过程中的无效交互；实验证明，GPBFT在节点数量增加时，共识延迟增长缓慢、吞吐量下降幅度小，显著优于传统PBFT，为高并发区块链场景（如联盟链交易处理）提供高效解决方案。


技术融合创新，提供参考范式：将EigenTrust信任模型与分组共识机制结合，形成“信任评估-分组共识-视图优化”的完整框架，为后续共识算法优化提供可借鉴的技术范式，推动拜占庭容错算法向“高效、安全、可扩展”三位一体方向发展。




4.问题解决方式


研究提出基于特征信任的分组PBFT共识算法（GPBFT），通过“信任评估-分组共识-视图优化”三步方案，针对性解决传统PBFT的核心问题，具体如下：




基于EigenTrust模型的节点信任评估：引入EigenTrust模型计算节点全局信任值，作为核心节点选举与共识参与的依据，解决节点可信度筛选问题：




直接信任值计算：通过节点间历史交互记录，统计满意交互次数（sat(i,j)）与不满意交互次数（unsat(i,j)），计算初始信任值(S_{ij}=sat(i,j)-unsat(i,j))，并标准化为(C_{ij}=\frac{max(S_{ij},0)}{\sum_{j}max(S_{ij})})，避免恶意节点篡改局部信任值。


间接信任值计算：若两节点无直接交互，通过第三方节点k的推荐计算信任值(C_{ij}=\sum_{k}C_{ik}C_{kj})，弥补直接信任值的局限性。


全局信任值计算：初始时所有节点全局信任值相同（(T^{(0)}=1/n)，n为总节点数），通过迭代公式(T_{j}^{(k+1)}=\sum_{i=1}^{n}C_{ij}T_{j}^{(k)})更新，最终以全局信任值作为主节点、代理节点选举的核心标准，确保核心节点可信度。




分组共识架构设计：将全节点划分为s个分组（每组k个节点，(s=n/k)），构建“分组内共识+组间代理节点共识”的双层架构，降低通信复杂度：




分组内共识：每组内节点全连接，采用类PBFT机制完成局部共识，流程为：代理节点接收主节点PROPOSE消息→验证通过后向组内节点广播PREPARE消息→组内从节点验证并广播CONFIRM消息→从节点收到≥2fₖ+1（fₖ为组内容错节点数）个CONFIRM消息后，向代理节点发送COMMIT消息→代理节点收到≥2fₖ+1个COMMIT消息，确认组内共识完成。


组间共识：各组代理节点全连接，代理节点将组内共识结果发送给主节点→主节点收到超过一半代理节点的ACCEPT消息后，向客户端发送REPLY消息，完成全局共识。


通信复杂度优化：传统PBFT总通信次数为(W=2n(n-1))，而GPBFT为(W=2(s-1)+2sk(k-1))（s为分组数，k为每组节点数）。当节点数量增加时，GPBFT仅增加主节点与代理节点的通信次数，组内通信次数固定，大幅降低整体通信开销。




优化的视图切换协议：解决主节点或代理节点恶意/故障时的系统恢复问题，确保共识连续性：




视图切换触发：当副本节点检测到主节点恶意或故障时，广播VIEW-CHANGE消息（格式：(&lt;VIEW-CHANGE, V_{old}+1&gt;)，(V_{old})为旧视图号）。


消息验证与确认：组内其他副本节点验证VIEW-CHANGE消息，同意则广播VIEW-CHANGE-CONFIRM消息（格式：(&lt;VIEW-CHANGE-CONFIRM, V_{new}, i&gt;)，(V_{new})为新视图号，i为节点号）。


核心节点重选：组内收到≥2fₖ-1个确认消息后，重新选举信任值最高的节点为代理节点；各代理节点投票选举信任值最高的节点为新主节点。


视图同步：新代理节点向其他代理节点广播视图同步消息，各代理节点向组内节点广播视图更新消息，完成视图切换，重启未完成的共识流程。






5.启发




信任机制是共识安全的核心保障：节点可信度直接影响共识结果的安全性，未来共识算法优化可进一步探索动态信任评估（如结合实时节点行为调整信任值）、多维度信任指标（如节点响应速度、历史共识贡献），提升信任评估的准确性与时效性，从源头降低恶意节点风险。


“分层/分组”是解决大规模节点问题的有效路径：GPBFT的分组架构证明，通过缩小共识参与范围可显著降低通信复杂度。后续可结合区块链分片技术（如网络分片、交易分片），进一步优化分组粒度动态调整机制（如根据节点数量、交易负载自动调整分组大小），平衡通信效率与共识安全性。


视图切换需兼顾效率与容错：GPBFT的视图切换需在组内与代理节点间两次交互，仍存在一定延迟。未来可探索简化切换流程（如预选举备用核心节点）、引入异步通信机制，在保障容错能力的同时，降低视图切换的时间与资源成本。


实验验证需覆盖更多实际场景：该研究基于固定配置（如每组4/6/8个节点）验证算法性能，后续可结合不同行业区块链场景（如金融联盟链、供应链区块链），测试节点地理分布、网络延迟、交易频率等因素对算法性能的影响，提升算法的实际适配能力。


多算法融合是性能突破的关键：GPBFT融合EigenTrust与PBFT的优势，为算法优化提供思路。未来可尝试结合Raft的高效日志复制、Hot-stuff的线性视图切换等技术，进一步提升共识效率；同时探索与隐私保护技术（如零知识证明）的结合，在保障信任与效率的同时，保护节点数据隐私。


