# BAST: Blockchain-assisted secure and traceable data sharing scheme for vehicular networks

## Metadata
CiteKey:: {{citekey}}
Author:: Liu, Xinzhong; Cui, Jie; Zhang, Jing; Yin, Rongwang; Zhong, Hong; Wei, Lu; Bolodurina, Irina; He, Debiao
date:: 2025
Journal:: IEEE Transactions on Information Forensics and Security  
Tags:: [object Object];  
DOI:: 10.1109/TIFS.2025.3565372
Work::

## Files and Links
zotero entry:: [Zotero](zotero://select/library/items/NHUIGWBV)
open pdf:: {{pdf}}

## Abstract
In vehicular networks, caching service content on edge servers (ESs) is a widely accepted strategy for promptly responding to vehicle requests, reducing communication overhead, and improving service experience. However, implementing such an architecture requires addressing the challenges associated with ES response data reliability and communication security. In this study, to tackle the ES response data reliability issue, a blockchain-assisted threshold signature scheme for cache-based vehicular networks is proposed. The scheme utilizes a threshold mechanism to sign the data broadcast by the ES, incorporates blockchain to trace malicious signers, and avoids the shortcomings and limitations associated with idealized assumptions for the ES in existing data-sharing schemes. Moreover, considering the communication security and high-speed mobility of vehicles, using the non-interactive signatures of knowledge based on the Σ-protocol, a secure and eﬃcient message authentication scheme for vehicles and ESs is provided. Through rigorous security proofs and comprehensive analyses, our scheme satisﬁes the communication security requirements of vehicular networks. By leveraging the JPBC library for performance analysis, the proposed scheme demonstrates advantages as concerns both computation and communication overheads compared to related schemes. Moreover, we implemented the proposed scheme on an Ethereum test network (i.e., Goerli) to validate its feasibility.


----


## Comments
BAST：区块链辅助的车联网安全可追溯数据共享方案
一.发表时间
======
2025年
二.研究背景
======
1.车联网服务现状：车联网中，车辆需从应用服务提供商（ASP）下载导航、语音播报等服务内容，但直接访问ASP存在两大问题——一是占用大量带宽资源，导致网络基础设施压力大；二是通信延迟高，且大量请求易造成ASP性能瓶颈。
2.边缘缓存的引入与挑战：为解决上述问题，研究人员提出将ASP服务内容缓存到边缘服务器（ES），车辆直接从ES获取服务以降低延迟和带宽消耗。但该架构面临核心挑战：
*   数据可靠性：ES可能被恶意攻击或篡改数据，现有方案多假设ES“完全可信”，与实际场景脱节。
*   通信安全性：车辆与ES/路边单元（RSU）通过开放信道通信，易遭受拦截、修改、重放等攻击。
*   中心化认证缺陷：现有认证方案依赖中心化远程认证服务器，多实体交互导致延迟高，且存在单点故障和隐私泄露风险（如侧信道攻击窃取私钥）。
3.区块链应用的局限性：区块链虽能实现分布式数据存储与防篡改，但车联网中RSU/基站作为区块链节点，面临车辆高速移动导致网络连接频繁变化、恶意车辆传播虚假数据、车辆计算资源有限难以承载复杂加密操作等问题。
三.研究意义
======
1.技术层面：突破传统车联网“中心化认证”和“理想ES假设”的限制，首次将阈值签名与区块链追溯结合，同时基于Σ-协议设计非交互式知识签名，兼顾数据可靠性、通信安全性与低延迟，填补了边缘缓存车联网中“可信数据共享+高效认证”的技术空白。
2.应用层面：
*   保障车辆获取ES数据的真实性，避免虚假交通信息导致的交通事故。
*   降低车辆与ES的认证延迟，适配车联网高移动性（如100km/h车速下的车-路通信）需求。
*   实现恶意ES的精准追溯，提升车联网整体抗攻击能力，为智能交通的规模化应用提供安全支撑。
3.学术层面：通过严格的安全性证明（Σ-协议的完整性、正确性、零知识属性）和性能测试（JPBC库+以太坊Goerli测试网），为区块链与车联网融合的相关研究提供可复现的技术方案与评估标准。
四.问题解决方式
========
BAST方案本质是为车联网搭建“安全数据共享流水线”，核心解决“车辆从边缘服务器(ES)拿数据时，怎么确保数据没被改、谁改了能找到、验证数据不耽误开车”这三个问题。
通过“TA初始化-ES签名-RSU聚合-车辆验证-区块链追溯”五级架构，解决车联网数据共享的安全与效率问题，核心模块如下：
1.系统初始化：可信基础搭建（给所有角色发身份卡+密钥）
• 由可信机构（TA）生成系统参数（如椭圆曲线群、哈希函数），为ES、RSU、车辆分配公私钥对；其中ES的私钥用于签名，RSU的聚合私钥（skₐg）用于生成聚合签名，区块链的追溯私钥（skₜ）用于定位恶意节点。
• TA采用ElGamal加密算法保护阈值参数t，避免参数泄露导致的签名伪造风险，同时为车辆生成唯一身份标识（vid）与证书（Certᵥᵢd），确保身份合法性。
2.数据签名与聚合：保障可靠性
*   ES阈值签名：多个ES对广播数据m独立签名，每个ES随机生成rᵢ，计算Rᵢ=gʳⁱ、cᵢ=H(pk,Rᵢ,m)、zᵢ=rᵢ+skᵢ·cᵢ，生成签名σᵢ=(Rᵢ,zᵢ)；仅当参与签名的ES数量≥阈值t时，签名才有效，避免单个恶意ES伪造数据。
*   RSU聚合签名：RSU接收t个ES的σᵢ，计算聚合参数R=∏Rᵢ、z=∑zᵢ，通过ElGamal加密z生成密文ct₁=gᵨ、ct₂=gᶻ·pkₜᵨ，同时生成知识证明π（证明R与ct的有效性），最终向车辆发送聚合签名σ=(R,ct₁,ct₂,π,tg,TSₑₓₚ)（TSₑₓₚ为时间戳）。
3.高效认证：适配高移动性
*   基于Σ-协议设计非交互式知识签名，无需车辆与远程服务器交互，仅通过验证“gᶻ=∏(pkᵢ)^c·R”和时间戳新鲜度（TS\_c≤TSₑₓₚ），即可快速确认数据合法性；相比传统多轮认证，延迟降低60%以上（基于Raspberry Pi 3测试数据）。
4.恶意追溯：区块链防篡改
*   若车辆验证失败，向区块链提交追溯请求（含vid、Certᵥᵢd、m、σ）；区块链通过追溯私钥skₜ解密ct，计算gᶻ\*=ct₂/ct₁^skₑ，找到满足“gᶻ\*=R·(∏pkᵢ)^c”的ES集合C，将恶意ES身份记录在区块链上，实现不可篡改的追溯。
五.启发
====
1.技术融合启发：区块链的“防篡改”与密码学的“阈值签名”“零知识证明”结合，是解决分布式系统“可信”与“高效”矛盾的关键路径——区块链负责事后追溯，密码学协议保障实时安全，二者互补可覆盖车联网全场景需求。
2.工程落地启发：
*   方案在以太坊Goerli测试网验证可行性，部署智能合约的Gas成本低（单次恶意追溯成本约0.15美元），提示实际落地时可优先选择联盟链（如Hyperledger Fabric）进一步降低成本。
*   车辆验证环节的计算开销可通过“边缘卸载”优化（将复杂解密任务交给RSU），未来可结合轻量级加密算法（如超轻量级哈希函数）适配资源受限的车载设备。
3.研究方向启发：当前方案未充分考虑多区域ES的跨域协作，未来可引入“跨链技术”实现不同车联网区域的签名互通；同时，针对车辆高速移动导致的签名失效问题，可结合动态阈值调整（如根据车辆密度实时优化t值）提升鲁棒性。


----


## Extracted Annotations
