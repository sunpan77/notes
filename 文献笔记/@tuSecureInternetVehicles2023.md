# Secure internet of vehicles (IoV) with decentralized consensus blockchain mechanism

## Metadata
CiteKey:: {{citekey}}
Author:: Tu, Shanshan; Yu, Haoyu; Badshah, Akhtar; Waqas, Muhammad; Halim, Zahid; Ahmad, Iftekhar
date:: 2023-09
Journal:: IEEE Transactions on Vehicular Technology  
Tags:: [object Object];  
DOI:: 10.1109/TVT.2023.3268135
Work::

## Files and Links
zotero entry:: [Zotero](zotero://select/library/items/MIJYUVBA)
open pdf:: {{pdf}}

## Abstract
The Internet of vehicles (IoV) is increasingly being used to realize the vision of intelligent transportation systems with the rapid development of computation and communication technologies. However, numerous IoV applications rely on a central unit for storing and processing information and mediators for wireless transmission. This can lead to the leakage of sensitive data and high costs and delays. To address these issues and improve the efﬁciency of data storage, processing, and sharing in the IoV, we propose a vehicle-based secure blockchain consensus (VBSBC) algorithm. Our VBSBC algorithm overcomes the limitations and drawbacks of state-of-the-art approaches by leveraging blockchain technology and a consensus algorithm to ensure secure communication between vehicles. In addition, the algorithm includes an authentication process and a key distributing and request process, illustrated during vehicles’ movement between different zones. In simulation results, our proposed VBSBC algorithm demonstrated high performance compared to existing approaches in terms of authentication delay, key processing time, attack detection rate, throughput, and packet loss rate.


----


## Comments
基于去中心化共识区块链机制的安全车联网
1.发表时间
======
2023-09
2.研究背景与问题
=========
大量车联网应用依赖中心化单元进行信息存储处理，并借助中介设备完成无线传输，这不仅可能导致敏感数据泄漏，还会产生高昂成本与延迟。为应对这些问题并提升车联网数据存储、处理和共享效率，本文提出一种基于车辆的区块链安全共识（VBSBC）算法。
3.核心方法与创新点
==========
*   融合区块链技术与共识算法研究车联网的安全性，解决数据泄露，确保海量数据处理的有效性。
*   提出基于车辆的安全区块链共识（VBSBC）算法以改进现有技术的局限性，明确车辆跨区域移动时的认证流程、密钥分发与请求处理机制。
*   仿真实验表明VBSBC算法在认证延迟、密钥处理时长、攻击检测率、吞吐量及丢包率等指标上均优于现有方案。
4.系统结构与关键机制
===========
系统架构：
区域划分：车辆被划分到不同区域，每个区域由唯一控制器（路边单元 RSU，无能耗和算力限制）管理，车辆存在能耗和算力约束。
通信模式：支持控制器间（R-to-R）、RSU 与车辆间（R-to-V）、车辆间（V-to-V）、RSU 与区块链间（R-to-B）通信，区域通过区块链赋能的 P2P 网络安全通信。
层级结构：采用层级结构提升认证可扩展性，控制器联网通信并与公共区块链交互；某区域控制器故障时，由网络中备用控制器接管，架构可适应区域、控制器和车辆数量变化。
区块链控制器：
核心组件：包含账本（存储车辆信息）、认证单元（处理认证请求）和控制单元（生成车辆特征、发送密钥信息）。
密钥机制：车辆注册时由控制器生成公钥（Kpub，车辆与控制器知晓）和私钥（Kpri，用于车辆间交易签名），二者为数学关联的成对密钥，加密数据仅能由对应密钥解密。
VBSBC 算法：基于低延迟工作量证明协议，在各区域验证并认可交易，限制认证过程仅在对应区域进行以优化处理时间，需区域内车辆认可，但存在 51%算力攻击风险（需足够区域和车辆数量规避）。
安全认证流程：
车辆向目标区域控制器请求加入，控制器认证单元确认后，控制单元发送密钥的加密信息。
控制器将车辆加密信息同步至区块链和其他控制器，车辆获取密钥后完成认证；对发送大量请求的恶意车辆，控制器封锁其 ID 和 MAC 地址，并将信息上传区块链，供其他区域控制器拒绝其请求。
密钥分发与请求流程：
认证单元识别车辆特征，控制单元生成特征并确保数据在去中心化账本中的安全性，车辆信息注册后上传区块链，供其他控制器查询。
车辆通过控制器生成的密钥，可与其他区域的车辆或控制器安全通信，跨区域通信无需重新认证。
迁移与认证流程：
车辆向目标区域发送迁移请求，目标区域控制器查询区块链验证车辆合法性（区块链存储所有已认证车辆信息，无需重新认证）。
控制器确定车辆下一区域，通知对应控制器核查控制单元和共享账本，确保车辆处于正确区域；交易为原子操作，任一环节失败需回滚已执行操作。
5.研究局限
======
51%攻击风险：基于工作量证明机制，若区域数量不足，攻击成本降低，需确保足够区域和车辆数量，未来需进一步优化防御。
车辆速度影响：仿真假设车辆速度 10m/s，实际高速移动可能影响无线通信稳定性和验证、迁移流程，需优化高速场景适配性。
攻击类型覆盖：仅研究 DoS 攻击，未来需扩展攻击检测与防御范围，应对更多样化的 IoV 攻击类型。
车辆分布影响：车辆分布不均（某区域车辆过少）可能降低共识机制准确性，需在后续研究中解决。


----


## Extracted Annotations
