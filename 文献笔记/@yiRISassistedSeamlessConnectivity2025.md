# RIS-assisted seamless connectivity in wireless multi-hop relay networks

## Metadata
CiteKey:: {{citekey}}
Author:: Yi, Peini; Cheng, Wenchi; Wang, Jingqing; Zhang, Wei
date:: 2025-09
Journal:: IEEE Transactions on Mobile Computing  
Tags:: ;  
DOI:: 10.1109/TMC.2025.3557676
Work::

## Files and Links
zotero entry:: [Zotero](zotero://select/library/items/NTF7F7BZ)
open pdf:: {{pdf}}

## Abstract
In recent years, reconﬁgurable intelligent surfaces (RIS) have garnered signiﬁcant attention for their ability to control the phase shifts in reﬂected signals. By intelligently adjusting these phases, RIS can establish seamless direct paths between communication devices obstructed by obstacles, eliminating the need for forwarding and signiﬁcantly reducing system overhead associated with relaying. This capability is crucial in multi-hop ad hoc networks requiring multiple relay steps. Consequently, the concept of incorporating multi-hop RIS into wireless multi-hop relay networks has emerged. In this paper, we propose a novel network model where each UAV communication node is equipped with a RIS, facilitating seamless connections in multi-hop relay wireless networks. We analyze the performance of this model by integrating RIS-assisted physical layer modeling into the seamless connection network framework and conducting a detailed comparative analysis of RIS-assisted and conventional connections. At the medium access layer, we introduce a RIS-DCF MAC protocol based on the IEEE 802.11 distributed coordination function (DCF), modeling the medium access process as a two-hop access scenario. Our results demonstrate that the seamless connections and diversity gain provided by RIS signiﬁcantly enhance the performance of multi-hop relay wireless networks.


----


## Comments
RIS辅助无线多跳中继网络无缝连接研究总结
这篇论文针对无人机移动自组织网络，提出“每个无人机节点配备RIS”的网络模型，设计RIS-DCF协议解决RIS信道管理与冲突问题，通过信道模型与仿真验证：RIS辅助能提升网络无缝连接能力与吞吐量，更适用于节点稀疏场景，且需平衡RIS元素数量与无人机机动性。
一、研究背景与创新点
==========
1.  核心背景：可重构智能表面（RIS）能通过调整反射信号相位建立无缝通信路径，相比传统中继大幅降低系统开销，但当前研究多聚焦于RIS与地面设备通信，在无人机（UAV）蜂群等移动自组织网络（MANET）中的应用存在空白。
2.  关键创新：提出每个UAV节点配备RIS的网络模型，将RIS与节点通信系统集成；设计基于IEEE 802.11 DCF的RIS-DCF协议，解决分布式环境下RIS信道预留与隐藏终端问题；建立物理层信道模型与MAC层性能分析模型，量化RIS的分集增益与吞吐量提升。
二、系统模型设计
========
1.网络模型
*   网络由配备独立RIS控制器的UAV节点组成，节点可作为源节点、中继节点或目的节点，支持传统信道（视距链路）与RIS辅助信道（双跳非视距链路）两种通信方式。
*   RIS激活时，多跳路由分解为“双跳RIS链路+单跳传统链路”，避免级联RIS导致的性能下降；RIS未激活时，节点通过传统多跳中继通信。
2.信道模型
*   传统信道：视距链路，接收信号公式为，其中H\_{D E}为信道系数，w(t)为高斯白噪声。
    
*   RIS辅助信道：通过中继节点RIS实现双跳通信，接收信号公式为，\\Theta\_{B}为RIS相位偏移矩阵，H\_{A B}、H\_{B C}分别为源-中继、中继-目的信道系数。
*   RIS效率指标：表示RIS辅助信道与传统信道的传输速率比，\\gamma\_{R}、\\gamma\_{C}分别为两类信道的信噪比（SNR）。
*   
三、RIS-DCF MAC协议
===============
（一）协议设计核心
1.  帧结构扩展：在传统RTS/CTS帧头中增加“目的节点地址”字段，形成RIS-RTS（R-RTS）与RIS-CTS（R-CTS）帧，支持节点自主协商RIS使用。
2.  双场景适配：当接收节点为目的节点时，采用单跳LOS通信；当中继节点无法提供RIS辅助时，切换为传统信道通信；RIS辅助时，中继节点仅调整相位、不转发数据，通过“RIS\_Link\_Timer”控制信道建立时长。
3.  冲突与退避：采用两次p-持续CSMA机制，针对RIS辅助的双跳场景设计两级冲突处理（第一跳R-RTS冲突、第二跳R-RTS冲突），结合指数退避机制避免网络拥塞。
    
    RIS辅助通信是“双跳”（S→R→D），容易出现两级冲突，就像两人在两个房间同时喊话，协议用“两次p-持续CSMA”+“指数退避”解决：
    
    • 第一级冲突：多个源节点（比如S1、S2）同时给同一个中继R发R-RTS→ 协议让它们随机等一会儿（退避），再重新发，避免挤在一起。
    
    • 第二级冲突：中继R转发R-RTS后，多个中继（比如R1、R2）同时给目的节点D发→ 同样触发退避机制，等的时间随冲突次数翻倍（指数退避），防止网络堵死。
    
（二）协议流程
1.  传统链路流程：源节点S发送R-RTS给中继R→R回复R-CTS→S发送数据给R→R转发数据给目的节点D→D回复ACK。
2.  RIS辅助链路流程：源节点S发送R-RTS给中继R→R调整RIS相位并转发R-RTS给D→D回复R-CTS→S通过RIS直接向D发送数据→D回复ACK→R的RIS\_Link\_Timer到期后释放信道。
四、性能分析与仿真结果
===========
（一）分析模型（核心是量化RIS辅助通信的性能到底好不好）
1.  双跳接入模型：考虑源节点（L个）、中继节点（K个）、目的节点三类节点，推导RIS辅助与传统链路的饱和吞吐量公式，定义吞吐量增益k=S\_R/S\_C（S\_R为RIS辅助吞吐量，S\_C为传统链路吞吐量）。
2.  多跳扩展（跳数增加时，RIS辅助还能不能保持优势）：将双跳模型扩展至m跳场景，偶数跳全用RIS辅助，奇数跳至少1个传统信道（因为论文发现级联RIS太多会让性能下降），推导m跳吞吐量公式： 
（二）关键仿真结论
1.  RIS元素与信号强度SNR影响：RIS元素数量N越多，吞吐量增益越大（N=64时增益显著高于N=4），但N不能太大，因为uav载重有限；SNR=信号强度/噪声强度，需达到一定阈值（约10dBm以上），RIS辅助链路性能才优于传统链路，低SNR下路径损耗抵消分集增益（就像镜子反射的光太弱根本找不到对面的人）。
2.  节点数量敏感性：当竞争节点（源节点L、中继节点K）较少时，RIS辅助链路吞吐量显著高于传统链路；但节点数量增加后，RIS链路的碰撞开销增长更快，吞吐量会低于传统链路。
3.  参数适配性：长数据包场景下RIS优势更明显（因为RIS有固定开销比如调整相位、建立连接的时间）；最优退避窗口（冲突后等待的时间范围）大小为32，过大（堵车时车距太远道路空着没人用）或过小（就像堵车时车距太近刚动一下就追尾）均会降低吞吐量；传输概率（节点想发信号时，实际发出去的概率）需适中，过高（大家都抢着说话，谁也听不清）会导致冲突增加，过低（大家都不说话，会议室没人用）则浪费信道资源。
4.  多跳性能：跳数增加时，两类链路吞吐量均下降，但RIS辅助链路（N≥8）因分集增益，性能始终优于传统链路，且N越大，跳数增加导致的吞吐量衰减越慢。
五、结论与未来方向
=========
1.  研究结论：RIS辅助MANET通过无缝连接与分集增益提升吞吐量，RIS-DCF协议有效解决隐藏终端问题；RIS链路更适用于节点稀疏、竞争少的网络，RIS元素数量需结合设备机动性优化。
2.  未来方向：研究移动环境下RIS-DCF的动态性能；探索实时信道估计与切换策略；优化复杂场景下多用户接入方案。
六、一些问题
======
1.可重构智能表面RIS. [http://www.81.cn/yw\_208727/16364831.html](http://www.81.cn/yw_208727/16364831.html)
---------------------------------------------------------------------------------------------------
![28d023429614e4ea198cf6c919bded22.jpg](http://www.81.cn/yw_208727/_attachment/2025/01/17/16364831_a20ae47f2c431af81a0f132e19cfe628_wm3eb6.jpg)
![5d35419c7d774e2205e9f45fdbd9bff3.jpg](http://www.81.cn/yw_208727/_attachment/2025/01/17/16364831_66aa2abcdcb48801f05cf0b84be324dd_wmf5e8.jpg)
可重构智能超表面之所以受到广泛关注，是因为它拥有许多传统无线通信技术不具备的优势。
智能化、高性能。我们知道，通信系统的三要素是信源、信道和信宿。传统无线通信主要通过控制发射机（信源）和接收机（信宿）的功率大小和调制方式调控电磁波，人们通常认为信道是随机、不可控的。而可重构智能超表面通过智能调整每个电磁单元的电磁性质来控制入射信号的传播、重新配置无线传播环境，从而实现对信道的智能重构，有效提高无线通信系统的性能。
低成本、低功耗。可重构智能超表面由大量便宜的无源或近无源电磁器件组成，不包含移相器、功率放大器等高功耗的射频器件，同时也简化了电源、信号分配网络和散热结构。与传统无线通信设备相比，它具有低成本、低功耗、低实现复杂度等优势。目前，可重构智能超表面已被确定为6G通信的关键候选技术之一。
轻量化、易部署。可重构智能超表面是物理上较为轻薄的二维平面结构器件，可以以低轮廓、轻重量和共形几何形状制作，并且供电要求低，这使得它很容易安装在室内墙壁、建筑物外立面、室外广告牌等设施上。此外，可重构智能超表面作为一种补充设备，可随时添加到现有的无线网络中，与现有无线系统集成，体现出高度灵活性和优越兼容性。
2.分布式环境下RIS信道预留与隐藏终端问题
----------------------
RIS信道预留需求：在分布式网络（如Ad Hoc、UAV蜂群）中，RIS无集中控制单元，需通过节点自主协商完成信道占用预约，避免多节点同时使用RIS反射链路导致的冲突；同时需匹配RIS“被动反射”特性——无需主动转发信号，但需预留相位调整与反射链路占用时间。
隐藏终端问题本质：源于无线信号传播的空间局限性，节点间无法相互监听却可能同时向同一接收节点（或RIS）传输，导致信号冲突。例如UAV节点A与C均能通过RIS节点B反射通信，但A、C彼此无信号覆盖，同时触发RIS反射会造成接收端冲突。
3.视距链路与双跳非视距链路
--------------
视距链路（Line-of-Sight Link，简称LOS链路）是指通信双方（如两个基站、无人机、终端设备）之间无遮挡物，电磁波可沿直线传播的无线通信链路，是无线通信中最基础的链路类型之一，核心特征是“信号传播路径无物理阻隔”。
双跳非视距链路（Two-Hop Non-Line-of-Sight Link，Two-Hop NLOS Link）是指通信的源节点与目的节点之间无直接视距路径（存在遮挡），需通过1个中间节点（如中继、RIS节点）分“两跳”完成信号传输的无线链路，核心是用“间接转发/反射”突破非视距遮挡，实现源-目的节点的通信连接。其本质是将“源→目的”的单条NLOS长链路，拆分为“源→中间节点”和“中间节点→目的”两条子链路（子链路可为视距或非视距，但至少一条因遮挡为NLOS），通过中间节点的信号处理（转发或反射）完成数据传递，


----


## Extracted Annotations
