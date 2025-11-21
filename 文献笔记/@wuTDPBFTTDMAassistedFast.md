# TD-PBFT: a TDMA-assisted fast and reliable PBFT consensus algorithm for VANETs

## Metadata
CiteKey:: {{citekey}}
Author:: Wu, Jingbang; Li, Bingzhao; Guo, Yihan; Zhou, Xianze; Li, Jin
date:: {{date}}
Journal:: {{publicationTitle}}  
Tags:: ;  
DOI:: {{DOI}}
Work::

## Files and Links
zotero entry:: [Zotero](zotero://select/library/items/XVR7BUPM)
open pdf:: {{pdf}}

## Abstract
Data sharing in distributed connected vehicles faces security issues such as data forgery, which endangers road safety. Although solutions have been proposed based on the consensus algorithms such as practical Byzantine fault tolerance (PBFT), they rely on infrastructures and face challenges of a highly dynamic network topology, which leads to a low success ratio and high delay. Here, we propose the Time DivisionPBFT (TD-PBFT) algorithm that utilizes a distributed TDMA algorithm to coordinate the PBFT interaction process to achieve fast and reliable consensus for distributed connected vehicles. To improve the consensus speed, we design the temporary occupation method of the time slot as well as the leader node selection method based on the information of neighboring nodes and dynamically adjust the occupancy of the time slot for the nodes involved in the consensus. To improve the success ratio, we utilize the occupancy safety of time slot for selecting consensus nodes. We conduct theoretical analysis and extensive simulations to evaluate TD-PBFT. Simulation results show that the proposed TD-PBFT increases the success ratio by 26% and reduces the consensus delay by 35% compared to the original PBFT with TDMA.


----


## Comments
1.利用SATMAC中维护的邻居信息（包括邻居节点数量及其时隙占用情况），通过对邻居数量和时隙间隔值进行加权评估来选举领导者节点。
2.通过调整领导者节点与客户端节点的时隙安排，缩短领导者节点的通信等待时间，从而降低网络延迟。
3.基于邻居节点信息和时隙安全性对节点依次筛选，最终选择时隙安全性高、网络联通性强的节点组成共识集合，以提高共识成功率。在TDMA MAC协议下，节点仅能在分配的半持久时隙（即基础时隙）内传输数据，因此在这些时隙中的长时间等待会显著影响共识延迟。为解决该问题，TD-PBFT允许节点灵活占用附近空闲时隙进行一次性数据传输，避免共识过程中的不必要等待，进一步降低延迟。


----


## Extracted Annotations
