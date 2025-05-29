이 페이지에서는 블록이 만들어지는 과정과, 전파되는 과정에 대하여 설명합니다.

## 트랜잭션의 수집
- 각 블록체인 노드들은 [StageTransaction](https://github.com/planetarium/libplanet/blob/a1740886bc7424f7cb23088e6a65feb7968df6ba/src/Libplanet/Blockchain/BlockChain.cs#L562-L587)을 통하여 트랜잭션을 멤풀에 스테이징합니다.
- 각 블록체인 노드들은 멤풀에 스테이징된 트랜잭션들의 아이디를 [Swarm](https://github.com/planetarium/libplanet/wiki/Swarm-%EC%83%81%EC%84%B8)의 [BroadcastTxAsync](https://github.com/planetarium/libplanet/wiki/Swarm-%EC%83%81%EC%84%B8#broadcasttxasync)을 통하여 전파합니다. 이하 해당 링크의 방식으로 피어들은 필요한 트랜잭션을 요청하고, 가져갑니다.
- 이를 통하여 각 노드들에 개별 수집된 트랜잭션들이 동기화됩니다.

## 블록의 생성 및 합의

### 블록의 생성
- 합의의 높이와 라운드가 정해지면, 밸리데이터들 중 하나가 프로포저로 선정됩니다([현재는 라운드로빈 방식입니다](https://github.com/planetarium/libplanet/blob/a1740886bc7424f7cb23088e6a65feb7968df6ba/src/Libplanet.Types/Consensus/ValidatorSet.cs#L238-L256)).
- 프로포저는 선정되면, 자기가 가지고 있는 트랜잭션 및 블록 생성을 위한 정보들을 토대로 블록을 생성합니다.([ConsensusReactor 설명 페이지](https://github.com/planetarium/libplanet/wiki/ConsensusReactor-%EC%83%81%EC%84%B8)의 마지막 단에 설명이 있습니다)
- 프로포저는 생성한 블록을 밸리데이터들 사이에 브로드캐스트 합니다. [링크](https://github.com/planetarium/libplanet/blob/2f8dac93d6ff24f8d9e6d2343460ac95f9a1b8e4/src/Libplanet.Net/Consensus/Context.Mutate.cs#L34-L50)

### 블록의 합의
- [링크](https://github.com/planetarium/libplanet/wiki/ConsensusReactor-%EC%83%81%EC%84%B8)의 알고리즘을 따라 블록이 합의됩니다.
- 합의가 완료되어, EndCommit단계에 이르면, 밸리데이터는 블록을 [Append 합니다](https://github.com/planetarium/libplanet/blob/5.5-maintenance/src/Libplanet.Net/Consensus/Context.Mutate.cs#L466).
- Append된 블록은 합의가 완료된 블록이기 때문에, 확정된 블록으로 일반 노드로 전파가 가능해진 상태입니다.

## 블록의 전파
- 이제 밸리데이터들은 위에서 합의된, 일반 노드들이 가지고 있지 않은 최신 블록을 가지고 있습니다.
- 밸리데이터들은 팁이 막 변화했기 때문에, [TipChanged 이벤트 핸들러](https://github.com/planetarium/libplanet/blob/a1740886bc7424f7cb23088e6a65feb7968df6ba/src/Libplanet.Net/Swarm.cs#L342)를 통하여 [블록 헤더를 브로드캐스트](https://github.com/planetarium/libplanet/blob/a1740886bc7424f7cb23088e6a65feb7968df6ba/src/Libplanet.Net/Swarm.BlockSync.cs#L205-L211)합니다. 이후에도 새로 만들어진 블록은 [BroadcastBlockAsync](https://github.com/planetarium/libplanet/wiki/Swarm-%EC%83%81%EC%84%B8#broadcastblockasync)를 통하여 지속적으로 헤더가 전파됩니다.
- 각 블록체인 노드들은 최신 블록 헤더를 받고, 자기가 없는 블록일 경우 [FillBlocksAsync](https://github.com/planetarium/libplanet/wiki/Swarm-%EC%83%81%EC%84%B8#fillblocksasync)를 통하여 헤더가 전파됩니다. 이 때, )를 통하여 블록을 받아옵니다.
- 각 블록체인 노드들은 [ConsumeBlockCandidates](https://github.com/planetarium/libplanet/wiki/Swarm-%EC%83%81%EC%84%B8#consumeblockcandidates)를 통하여 받아온 블록을 붙입니다.
- 위 과정을 통하여 새롭게 생성된 블록이 체인의 각 노드들에 싱크되었습니다.