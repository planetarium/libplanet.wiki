이 문서에서는 Libplanet에서 PoS 합의가 진행되는 방식에 대해 설명합니다.

[`ConsensusReactor`](https://github.com/planetarium/libplanet/blob/5.5-maintenance/src/Libplanet.Net/Consensus/ConsensusReactor.cs) 객체는 `Swarm` 내부에서 처리되지만 `Swarm` 과 별도의 `ITransport` 를 가지고 다른 노드와 통신하는 객체로, `Swarm`이 처리하는 수많은 기능들 중에서, PBFT로 `Validator`들이 합의하기 위해 필요한 기능들만이 모여있는 객체입니다.
- `Validator`가 아닌 일반 노드(블록 및 트랜잭션의 싱크 및 전파 수행)의 경우, `Swarm`만 켜져있다면, `ConsensusReactor`은 꺼져있어도 정상적으로 작동합니다.
- `Validator`로서 합의에 참여하려면, 반드시 `ConsensusReactor`가 켜져있어야 합니다.

