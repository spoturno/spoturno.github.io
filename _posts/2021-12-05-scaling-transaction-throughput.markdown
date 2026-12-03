---
layout: post
title: Scaling transaction throughput in blockchains
date:   2021-12-05 21:06:44 -0300
permalink: /2021/12/06/scaling-transaction-throughput/
excerpt: "Exploring blockchain scalability solutions across Parallel PoW Blockchains, PoS Protocols, and Layer 2 Protocols. Parallel PoW enhances throughput via multiple blockchains, PoS focuses on stake-based incentives with security concerns, and Layer 2 solutions offer scalability with unique trust models. These methods reflect ongoing efforts to improve blockchain transaction capacity."
---

There have been many proposals for scaling transaction throughput in blockchains. In this article we will talk about several types of approaches, and compare them with BlockReduce [3], a Proof-of-Work protocol that scales throughput by partitioning the network into multiple chains.

## A. Parallel PoW Blockchains

Many protocols aim to achieve high transaction throughput by operating several blockchains in parallel, in a manner conceptually similar to BlockReduce. The PoW version of Parallel Chains [0] involves mining a metablock containing candidate blocks for a number of parallel chains, which operate on non-overlapping state partitions. In particular, Parallel Chains does not support cross-blockchain transactions. Chainweb [1] is another protocol operating many parallel chains, where each block header references the headers of other chains in order to braid the chains together. Chainweb allows cross-blockchain state transitions and also features a mechanism by which chains inherit work from one another, but it can achieve only a linear increase in transaction throughput with the number of parallel chains, whereas BlockReduce is able to achieve superlinear scaling.

## B. Proof-of-Stake Protocols

Proof-of-Stake (PoS) consensus protocols are one of the most promising technologies to replace PoW while preserving similar properties: while PoW provides robustness assuming that a (qualified) majority of the computing power is honest, PoS instead relies on the assumption that a majority of the wealth in the system is controlled by honest participants. Users who have significant stakes in the system have an economic incentive to keep the system running according to the protocol specification.

Many PoS protocols have been proposed and implemented, including Ethereum's planned move to Proof-of-Stake, with the goal of achieving high transaction throughput and low settlement time. However, PoS protocols currently do not afford the same security guarantees as PoW and suffer from shortcomings such as the well-known "nothing at stake" problem. This problem can occur any time there is a fork in the blockchain, either because of a malicious action or accidentally, when two honest validators propose a block simultaneously. This could potentially make [double-spend attacks](https://en.wikipedia.org/wiki/Double-spending) more feasible.

> **Update:** Ethereum completed its move to Proof-of-Stake in September 2022 with [The Merge](https://ethereum.org/en/roadmap/merge/). Modern PoS protocols like Ethereum's mitigate the "nothing at stake" problem with *slashing*: validators who sign conflicting blocks lose part of their stake.

## C. Layer 2 Protocols

A Layer 2 is a separate network that runs on top of a base blockchain (the Layer 1), such as Ethereum or Bitcoin. On Ethereum, Layer 2 solutions are built on top of the base layer through smart contracts. They interact with the main network and do not rely on modifications to its base protocol.

There are multiple Layer 2 protocols that have been developed to facilitate high transaction throughput [2]. These include StarkWare and Polygon on Ethereum, and the Lightning Network on Bitcoin, among many others. Layer 2 solutions inevitably require trust models that differ from the core blockchain protocol, which may not be suited for all use cases. BlockReduce scales as a Layer 1 protocol and does not require an alternate trust model or any additional assumptions to achieve scalability.

### References

- [0] M. Fitzi, P. Gaži, A. Kiayias, and A. Russell, "Parallel Chains: Improving Throughput and Latency of Blockchain Protocols via Parallel Composition," IACR Cryptology ePrint Archive, vol. 2018, p. 1119, 2018.
- [1] W. Martino, M. Quaintance, and S. Popejoy, "Chainweb: A proof-of-work parallel-chain architecture for massive throughput," Chainweb Whitepaper, vol. 19, 2018.
- [2] C. Sguanci, R. Spatafora, and A. M. Vergani, "Layer 2 blockchain scaling: a survey," arXiv preprint arXiv:2107.10881, 2021.
- [3] K. J. Kreder III, "BlockReduce: Scaling Blockchain to Human Commerce," arXiv preprint [arXiv:1811.00125](https://arxiv.org/abs/1811.00125), 2018.
