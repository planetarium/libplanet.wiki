이 페이지에서는 실제 `Swarm` 의 동작 과정에 대해 설명합니다.

## 프리로딩

`Swarm.PreloadAsync()` 가 호출되면 우선 라우팅 테이블 내의 팁 정보를 `GetPeersWithExcerpts` 함수를 통해 받아옵니다.

이를 바탕으로 `PullBlocksAsync` 함수를 통해 필요한 블록해시 및 블록들을 가져옵니다. 이때 가져오는 블록들은 바로 붙이지 않고 `BlockCandidateTable` 객체에 저장하여 메모리에 올려둡니다.

다음으로는 `ConsumeBlockCandidates` 함수를 통해 메모리에 올려둔 블록을 실제로 붙입니다. 이 함수는 프리로딩이 종료된 후 `Swarm` 이 실행된 후에 한 번 더 실행됩니다.

이러한 특성상 프리로딩할 블록이 많다면 메모리를 굉장히 많이 소모하기 때문에 스냅샷을 사용하고 있습니다.


## 시작

[`Swarm.StartAsync()`]((https://github.com/planetarium/libplanet/blob/main/src/Libplanet.Net/Swarm.cs#L344-L364)) 가 호출 되면 다음의 태스크들이 실행됩니다. `Swarm` 이 라우팅 테이블을 관리하고 블록과 트랜잭션을 동기화하며 합의를 진행하는 처리는 모두 아래 함수들에서 이루어지고 있습니다.

각 항목을 클릭시 각 태스크의 설명으로 이동합니다.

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

메세지 처리의 상세 방법에 대해서는 [`NetMQTransport`](NetMQTransport-상세) 문서에서 기술합니다.


### `BroadcastBlockAsync`

주기적으로 팁 블록을 전파합니다. 이 주기는 옵션을 통해 설정할 수 있고, 기본적으로는 15초의 간격으로 실행됩니다.

전체 블록을 전파하는 것이 아닌, 블록의 헤더만을 우선 `BlockHeaderMsg` 형태로 `ITransport.BroadcastMessage` 메서드를 통해 전파하고 이 헤더 정보를 받은 다른 노드가 해당 블록이 필요하다고 판단했을 때 다시 `GetBlocksMsg` 를 통해 이 블록을 요청하면 그 때서야 블록의 내용물과 해당 블록의 이전 블록에 대한 투표 정보를 담은 `BlockCommit` 을 [`TransferBlocksAsync`](https://github.com/planetarium/libplanet/blob/main/src/Libplanet.Net/Swarm.MessageHandlers.cs#L255) 메서드를 통해 전달합니다.

`Swarm`에는 이렇게 팁 블록을 주기적으로 전파하는 것 외에도 블록의 팁이 업데이트 되었을 때 전파하는 기능이 포함되어있습니다. 그 때 역시 위 로직과 동일하게 동작합니다.


### `BroadcastTxAsync`

주기적으로 멤풀 안의 트랜잭션들을 전파합니다. 이 주기는 옵션을 통해 설정할 수 있고, 기본적으로는 5초의 간격으로 실행됩니다.

블록과 마찬가지로 전체 트랜잭션을 전파하는 것이 아닌 `TxId` 만을 `TxIdsMsg` 형태로 전파하고, 이 정보를 받은 다른 노드가 특정 트랜잭션들이 필요하다고 판단했을 때 다시 `GetTxsMsg` 를 통해 트랜잭션들을 요청하면 그 때서야 트랜잭션의 정보를 [`TransferTxsAsync`](https://github.com/planetarium/libplanet/blob/main/src/Libplanet.Net/Swarm.MessageHandlers.cs#L195) 메서드를 통해 전달합니다.


### `FillBlocksAsync`

다른 노드로부터 `BlockHeaderMsg` 를 받았을 때 `Swarm` 에서는 해당 블록이 필요한지를 [`ProcessBlockHeader`](https://github.com/planetarium/libplanet/blob/main/src/Libplanet.Net/Swarm.MessageHandlers.cs#L113) 함수를 통해 판단하고, 필요하다고 판단하면 `BlockDemandTable` 에 추가합니다.

`FillBlocksAsync` 함수에서는 이 때 추가한 `BlockDemandTable`에서 내용물을 꺼내어 실제로 블록을 `GetBlocksMsg`를 통해 요청하여 `BlockCandidateTable`에 담아둡니다. 100 밀리초 간격으로 실행됩니다.


### `PollBlocksAsync`

`Swarm`에서 관리하는 `BlockChain`의 팁이 장기간 업데이트되지 않는다면 주변 노드들로부터 블록을 받아옵니다. 이 시간은 설정 가능하며 기본적으로는 팁이 60초동안 업데이트 되지 않았을 때 실행됩니다.


### `ConsumeBlockCandidates`

앞서 프리로딩에서 간단히 설명한 함수입니다. `FillBlocksAsync` 함수를 통해 `BlockCandidateTable` 에 채워진 블록들을 실제로 체인에 붙이는 작업을 진행합니다. 이 함수를 통해 실제로 `BlockChain.Append` 가 호출됩니다.


### `RefreshTableAsync`

`PeerDiscovery` 를 통해 라우팅 테이블에서 오래된 피어들을 제거합니다. 자세한 구현은 [`KademliaProtocol`](https://github.com/planetarium/libplanet/blob/main/src/Libplanet.Net/Protocols/KademliaProtocol.cs) 을 참고해주세요.


### `RebuildConnectionAsync`

라우팅 테이블에 존재하는 피어들로부터 연결된 새로운 피어 정보들을 가져와 테이블을 보강합니다. 자세한 구현은 [`KademliaProtocol`](https://github.com/planetarium/libplanet/blob/main/src/Libplanet.Net/Protocols/KademliaProtocol.cs) 을 참고해주세요.
 

### `BroadcastEvidenceAsync`

특정 노드가 PoS 합의 과정에서 부정 행각을 저질렀을 때의 증거들을 전파합니다. 위의 블록과 트랜잭션을 전파하는 과정과 동일하게 동작합니다.


### `_consensusReactor.StartAsync`

PoS 합의를 관리하는 [`ConsensusReactor`](https://github.com/planetarium/libplanet/blob/main/src/Libplanet.Net/Consensus/ConsensusReactor.cs) 객체를 실행합니다. 만약 `Swarm` 객체를 생성할 때 `consensusTransport` 인자를 비워두었다면 실행되지 않습니다. 설정한 인자에 따라서 주기적으로 합의를 진행하여 블록을 생성합니다.

합의에 관련된 자세한 내용은 [`ConsensusReactor`](ConsensusReactor-상세) 문서에서 기술합니다.


### `MaintainStaticPeersAsync`

불록체인 네트워크를 구성하면서 몇몇 노드들은 반드시 계속해서 라우팅 테이블에 유지될 필요가 있습니다. 해당 피어들의 정보를 저장하고 해당 피어들과의 통신을 계속해서 유지해주는 역할을 합니다.

