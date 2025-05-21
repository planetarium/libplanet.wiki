이 페이지에서는 실제 `Swarm` 의 동작 과정에 대해 설명합니다.

[`Swarm.StartAsync()`]((https://github.com/planetarium/libplanet/blob/main/src/Libplanet.Net/Swarm.cs#L344-L364)) 가 호출 되면 다음의 태스크들이 실행됩니다. 각 항목을 클릭시 각 태스크의 설명으로 이동합니다.

- [`Transport.StartAsync`](#transportstartasync)
- [`BroadcastBlockAsync`](#broadcastblockasync)
- [`BroadcastTxAsync`](#broadcasttxasync)
- [`FillBlocksAsync`](#fillblocksasync)
- [`PollBlocksAsync`](#pollblocksasync)
- [`ConsumeBlockCandidates`](#consumeblockcandidates)
- [`RefreshTableAsync`](#refreshtableasync)
- [`RebuildConnectionAsync`](#rebuildconnectionasync)
- [`BroadcastEvidenceAsync`](#broadcastevidenceasync)
- [`_consensusReactor.StartAsync`](#consensusreactorstaryasync)
- [`MaintainStaticPeersAsync`](#maintainstaticpeersasync)


### `Transport.StartAsync`

`ITransport` 객체가 다른 노드들로부터 메세지를 받을 수 있는 상태가 되도록 합니다. 이 때 `ITransport` 가 받아온 메세지들은 [`Swarm.MessageHandlers`](https://github.com/planetarium/libplanet/blob/main/src/Libplanet.Net/Swarm.MessageHandlers.cs#L18) 함수를 통해 처리합니다.

메세지 처리의 상세 방법에 대해서는 [`NetMQTransport`](링크) 문서에서 보다 상세히 기술합니다.


### `BroadcastBlockAsync`

주기적으로 팁 블록을 전파합니다. 이 주기는 옵션을 통해 설정할 수 있고, 기본적으로는 15초의 간격으로 실행됩니다.

전체 블록을 전파하는 것이 아닌, 블록의 헤더만을 우선 `BlockHeaderMsg` 형태로 `ITransport.BroadcastMessage` 메서드를 통해 전파하고 이 헤더 정보를 받은 다른 노드가 해당 블록이 필요하다고 판단했을 때 다시 `GetBlocksMsg` 를 통해 이 블록을 요청하면 그 때서야 블록의 내용물과 해당 블록의 이전 블록에 대한 투표 정보를 담은 `BlockCommit` 을 [`TransferBlocksAsync`](https://github.com/planetarium/libplanet/blob/main/src/Libplanet.Net/Swarm.MessageHandlers.cs#L255) 메서드를 통해 전달합니다.

`Swarm`에는 이렇게 팁 블록을 주기적으로 전파하는 것 외에도 블록의 팁이 업데이트 되었을 때 전파하는 기능이 포함되어있습니다. 그 때 역시 위 로직과 동일하게 동작합니다.


### `BroadcastTxAsync`

주기적으로 멤풀 안의 트랜잭션들을 전파합니다. 이 주기는 옵션을 통해 설정할 수 있고, 기본적으로는 5초의 간격으로 실행됩니다.

블록과 마찬가지로 전체 트랜잭션을 전파하는 것이 아닌 `TxId` 만을 `TxIdsMsg` 형태로 전파하고, 이 정보를 받은 다른 노드가 특정 트랜잭션들이 필요하다고 판단했을 때 다시 `GetTxsMsg` 를 통해 트랜잭션들을 요청하면 그 때서야 트랜잭션의 정보를 [`TransferTxsAsync`](https://github.com/planetarium/libplanet/blob/main/src/Libplanet.Net/Swarm.MessageHandlers.cs#L195) 메서드를 통해 전달합니다.


### `FillBlocksAsync`

다른 노드로부터 `BlockHeaderMsg` 를 받았을 때 `Swarm` 에서는 해당 블록이 필요한지를 [`ProcessBlockHeader`](https://github.com/planetarium/libplanet/blob/main/src/Libplanet.Net/Swarm.MessageHandlers.cs#L113) 함수를 통해 판단하고, 필요하다고 판단하면 `BlockDemandTable` 에 추가합니다.

`FillBlocksAsync` 함수에서는 이 때 추가한 `BlockDemandTable`에서 내용물을 꺼내어 실제로 블록을 `GetBlocksMsg`를 통해 요청합니다. 100 밀리초 간격으로 실행됩니다.


### `PollBlocksAsync`

`Swarm`에서 관리하는 `BlockChain`의 팁이 장기간 업데이트되지 않는다면 주변 노드들로부터 블록을 받아옵니다. 이 시간은 설정 가능하며 기본적으로는 팁이 60초동안 업데이트 되지 않았을 때 실행됩니다.



### `ConsumeBlockCandidates`
### `RefreshTableAsync`
### `RebuildConnectionAsync`
### `BroadcastEvidenceAsync`
### `_consensusReactor.StartAsync`
### `MaintainStaticPeersAsync`