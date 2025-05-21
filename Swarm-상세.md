이 페이지에서는 실제 `Swarm` 의 동작 과정에 대해 설명합니다.

[`Swarm.StartAsync()`]((https://github.com/planetarium/libplanet/blob/main/src/Libplanet.Net/Swarm.cs#L344-L364)) 가 호출 되면 다음의 태스크들이 실행됩니다. 클릭시 각 태스크의 설명으로 이동합니다.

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

### `BroadcastTxAsync`

주기적으로 멤풀 안의 트랜잭션들을 전파합니다. 이 주기는 옵션을 통해 설정할 수 있고, 기본적으로는 5초의 간격으로 실행됩니다.

블록과 마찬가지로 전체 트랜잭션을 전파하는 것이 아닌 `TxId` 만을 `TxIdsMsg` 형태로 전파하고, 이 정보를 받은 다른 노드가 특정 트랜잭션들이 필요하다고 판단해씅ㄹ 때 다시 `GetTxsMsg` 를 통해 트랜잭션들을 요청하면 그 때서야 트랜잭션의 정보를 [`TransferTxsAsync`](https://github.com/planetarium/libplanet/blob/main/src/Libplanet.Net/Swarm.MessageHandlers.cs#L195) 메서드를 통해 전달합니다.

### `FillBlocksAsync`
### `PollBlocksAsync`
### `ConsumeBlockCandidates`
### `RefreshTableAsync`
### `RebuildConnectionAsync`
### `BroadcastEvidenceAsync`
### `_consensusReactor.StartAsync`
### `MaintainStaticPeersAsync`