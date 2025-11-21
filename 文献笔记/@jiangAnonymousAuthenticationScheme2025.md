# An anonymous authentication scheme for internet of vehicles based on TRUG-PBFT main–secondary chains and zero-knowledge proof

## Metadata
CiteKey:: {{citekey}}
Author:: Jiang, Wenxian; Guo, Zhenping
date:: 2025-04-01
Journal:: IEEE Internet of Things Journal  
Tags:: [object Object];  
DOI:: 10.1109/JIOT.2024.3429342
Work::

## Files and Links
zotero entry:: [Zotero](zotero://select/library/items/VESQ8MZG)
open pdf:: {{pdf}}

## Abstract
The application of Internet of Vehicles (IoV) technology has greatly improved users’ driving experience, but it also faces some challenges: 1) the central server is not powerful enough to support the rapid growth of IoV identity authentication requests and 2) there is a privacy leakage issue during vehicle authentication. To address these issues, we propose an anonymous authentication scheme based on trustworthy roadside unit group (TRUG)-PBFT main secondary chains and zero-knowledge proof (ZKP). First, to enhance authentication efﬁciency, we propose the TRUG-PBFT consensus algorithm. It improves the traditional PBFT by optimizing the PBFT consensus process, reducing the number of consensus nodes using fractional grouping, and selecting main node using veriﬁable random functions (VRFs). Second, we use a lattice-based ZKP scheme to achieve anonymous authentication of vehicles, and important data in the vehicle authentication process is stored by the main chain maintained by the base station group and the secondary chain maintained by the roadside unit group. Finally, experimental results demonstrate that compared to PBFT consensus, TRUG-PBFT in terms of consensus efﬁciency is improved by approximately 33%, and the authentication scheme’s computational cost is only 7.08 ms, superior to existing authentication schemes.


----


## Comments
基于TRUG-PBFT主从链与零知识证明的车联网匿名认证方案
一、研究背景与核心问题
===========
现存关键问题
------
### 1.中心服务器瓶颈与单点故障问题
• 传统车联网认证依赖中心服务器，面对激增的认证请求时不堪重负，且服务器被攻击会导致整个系统瘫痪。
• 解决方案：采用主从链区块链架构，主链存储全局隐私信息，从链处理区域内认证数据，分布式结构分散服务器压力；TRUG-PBFT共识算法通过分组机制减少共识节点数量，提升处理能力，彻底摆脱对中心服务器的依赖。
### 2.车辆认证隐私泄露问题
• 传统认证中，车辆身份、位置等敏感信息易被攻击者窃取，伪名机制无法保证不可链接性，长期使用易暴露真实身份。
• 解决方案：采用基于格的零知识证明（ZKP） ，车辆无需泄露真实身份信息，仅通过生成随机独立的证明值完成认证，攻击者无法通过证明值关联车辆身份或位置，确保隐私安全。
### 3.共识算法效率低、可扩展性差问题
• 传统PBFT共识算法共识时间长（2-5s）、节点通信开销大，难以适配车联网高实时性需求；Paxos算法易陷入死锁。
• 解决方案：提出TRUG-PBFT共识算法，通过评分分组筛选可信节点、VRF动态选择主节点、优化共识流程，使共识效率较传统PBFT提升约33%，且可根据节点状态动态调整共识组，增强可扩展性。
二、核心方案设计
========
（一）系统架构
-------
### 1.网络模型：
（1）主链：全局“总数据库+信任中枢”
• 谁来管：政府、汽车厂商、正规服务提供商这些绝对可信的机构。
• 存什么：车辆的核心隐私信息（比如车辆标识Tag、底盘号等，相当于车辆的“身份证原件”）。
• 用什么共识：经典PBFT算法（因为主链节点少、可信度高，不用频繁调整，稳定优先）。
• 核心作用：跨区域认证的“通行证”——比如车辆从A区域开到B区域，B区域的基站可以直接查主链，不用重新做全套认证，保证服务连续性。
（2）从链：区域“分数据库+认证处理中心”
• 谁来管：私人企业、电信运营商部署的路侧单元（RSU），这些RSU是“半可信”的（毕竟路边设备可能被攻击）。
• 存什么：本区域内车辆的认证记录（比如“某车10:00在本区域通过认证”）、ZKP的公开参数（相当于认证用的“通用模板”）。
• 用什么共识：TRUG-PBFT算法（专门优化过，适合RSU多、动态变化的场景，效率更高）。
• 核心作用：处理本地日常认证——车辆在本区域内要获取服务（比如实时路况），直接和从链的RSU交互，不用麻烦主链，减少延迟。
### 2.主从链交互
从链的主节点会把本区域认证数据的“哈希值”（相当于数据的“指纹”，能验证数据没被篡改）打包发给主链存着。如果需要跨区域或验证数据真伪，查主链的“指纹”就行，既安全又高效。
### 3.三个实体
（1）车辆：“办事的用户”
• 手里有“身份证原件”（Tag，存在主链）和“密钥”（sk，自己藏着），没有区块链，也不参与共识。
• 要办事（比如要路况）时，用ZKP生成“匿名证明”（相当于拿着“指纹复印件”去办事，不用出示原件），发给RSU等结果。
（2）路侧单元（RSU）：“区域办事员”
• 分布在路边，组成从链，分“共识组（TRUG）”和“候选组”——共识组是“资深办事员”，负责处理认证计算；候选组是“替补”，随时待命。
• 收到车辆的“匿名证明”后，先计算验证，再把结果发给基站，最后参与共识，把认证记录存到从链。
（3）基站（BS）：“区域主管”
• 一个区域配一个，维护主链的本地节点，相当于主链在该区域的“代理人”。
• 收到RSU的验证结果后，汇总判断车辆是否合法，再把结果反馈给RSU；同时管着RSU的评分和分组（比如把不称职的“办事员”调到候选组）。
（二）TRUG-PBFT共识算法
----------------
专为RSU设计的优化版共识算法，核心解决传统PBFT效率低、节点多了扛不住的问题，核心目标是让分散在路边的RSU们，快速达成一致意见（比如这辆车能通过认证），同时排除不靠谱的RSU，保证结果可信。
1.  分组机制：RSU按综合评分分为共识组（TRUG）和候选组（所有RSU初始分数100分，随机分进核心组或候选组，核心组人数要满足N/3>=3f+1），每100次请求重组两组，将低评分节点移入候选组，高评分候选节点移入共识组，确保共识节点可靠性。
2.  节点评分机制：
◦ 信用评分：其中Si为共识成功次数，Fi为失败次数，初始值100分。
◦ 综合评分：取历史分数和当前分数的平均值，分数低的被踢去候选组，分数高的替补升核心反映节点可信度。
3.  主节点选择：传统PBFT是轮流，采用VRF（可验证随机函数）机制，以区块链高度为种子，共识组节点生成哈希值（判断是否有资格当主节点）与证明值（让其他节点验证哈希值的合法性），满足的节点成为主节点（谁的哈希值满足预设条件，谁就当主节点，不满足就重新选，直到选出为止），每20次请求轮换，防止权力集中。所有RSU都能验证结果是否合法，杜绝作弊。
    
    杜绝针对性攻击；主节点更可信，减少故障/恶意节点影响；TRUG-PBFT支持主节点动态调整：每处理20个请求自动轮换，且若主节点故障，可立即重新执行VRF选主流程，同时结合节点评分动态更新共识组，更适配车联网RSU节点多、状态多变的场景。
    
4.  共识流程：
◦ 初始化：节点初始分为共识组与候选组，共识组需满足N / 3 ≥3 f+1（f为拜占庭节点数）。
◦ 预准备-准备-响应-回复：主节点广播预准备消息，共识节点验证后广播准备消息，收集2f+1条准备消息后进入响应阶段，最终主节点广播共识结果并更新节点评分。
（三）基于格的ZKP认证机制
--------------
基于格：指这个证明过程的数学基础是格上的困难问题，就算面对量子计算机也很难破解，安全性更高。
1.  初始化：车辆存专属秘密（Tag/sk），公开验证参数存区块链。
2.  车辆生成：用秘密+随机数，算出不含真实信息的“证明值”。
3.  RSU计算：用公开参数算证明值，得“中间结果”发基站。
4.  基站确认：汇总结果，满足预设关系则认证通过，反之拒绝。
优势：匿名、抗量子攻击、计算快（7.08ms），适配车联网。
车辆匿名证明合法身份，验证者只认证明有效，不获任何真实信息，靠格密码保安全。
（四）TRUG动态 reselection机制
-----------------------
核心：定期重新挑选“靠谱的RSU组成共识组（TRUG）”，淘汰差的、补上优的，保证共识组始终高效可信。
1.  触发条件：每处理Z次车辆认证请求（Z初始为100，可随不可信RSU数量动态调整）。
2.  筛选规则：按RSU的综合评分（共识成功率等指标），把评分高的候选组RSU选进TRUG，把评分低的TRUG成员降到候选组。
3.  核心作用：避免长期用同一批RSU导致的安全风险，适配车联网RSU状态多变的场景，维持共识效率和安全性。
三、性能分析
======
1.  共识算法性能：基于NS3仿真，TRUG-PBFT共识节点数量为总节点数的1/3，在不同RSU数量下，吞吐量高于PBFT和SG-PBFT，共识延迟与通信量低于两者。
2.  认证性能：
◦ 计算开销：矩阵-向量乘法为主要耗时操作，总开销约7.2574ms，100次执行平均耗时708.6ms。
◦ 对比优势：注册与认证时间成本低于现有ZKP方案，传输延迟受车辆数量影响，丢包率在车辆数超100时稳步上升，适配车联网场景。
3.  响应时间：单用户与多用户场景下认证响应时间均为毫秒级，优于传统PBFT方案。
四、研究贡献
======
1.  提出TRUG-PBFT共识算法，优化分组与主节点选择，提升共识效率与可扩展性。
2.  设计基于格的ZKP分布式认证算法，结合主从链架构，保障隐私安全与跨区域认证连续性。
3.  通过实验验证方案在共识效率、认证开销、安全性方面的优势，适用于车联网实际部署。
五、结论
====
该方案通过TRUG-PBFT共识算法与ZKP认证机制的结合，有效解决了车联网认证效率与隐私保护的矛盾，提升了系统安全性与可扩展性，为车联网身份认证提供了可靠解决方案。
六、感悟
====
1.现有已通过邻居数量+时隙安全性（C3H值）筛选共识集，保障稳定性，但缺乏节点长期行为的动态评估。——>对共识节点进行长期行为评估，淘汰多次共识失败、时隙占用率高的节点，提升共识集可信度；设置候选共识节点池，每处理固定轮次共识后，根据节点评分更新共识集，避免长期使用同一批节点导致的安全风险。
2.主节点选择目前基于“与客户端时隙间隔+邻居数量”加权选主，但权重设置可能被攻击者利用，选主逻辑可预测——>融合VRF、主节点轮换


----


## Extracted Annotations
