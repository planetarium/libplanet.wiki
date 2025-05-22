이 문서에서는 Libplanet에서 PoS 합의가 진행되는 방식에 대해 설명합니다.

[`ConsensusReactor`](https://github.com/planetarium/libplanet/blob/5.5-maintenance/src/Libplanet.Net/Consensus/ConsensusReactor.cs) 객체는 `Swarm` 내부에서 처리되지만 `Swarm` 과 별도의 `ITransport` 를 갖고 다른 노드와 통신하는 개체입니다.