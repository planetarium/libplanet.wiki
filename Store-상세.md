이 문서에서는 Libplanet에서 제공하는 `IStore`와 `IStateStore` 인터페이스의 구현체에 대해서 설명합니다.

## IStore

### 인터페이스

`IStore` 인터페이스를 구현하는 구현체들은 반드시 다음의 함수들을 구현합니다. [코드](https://github.com/planetarium/libplanet/blob/5.5-maintenance/src/Libplanet.Store/IStore.cs)

- `ListChainIds`: 스토어에 저장된 체인 ID들을 반환합니다.
- `DeleteChainId`: 스토어에서 체인 ID를 제거합니다.
- `GetCanonicalChainId`: Canonical 체인의 ID를 반환합니다.
- `SetCanonicalChainId`: 특정 체인 ID를 Canonical 체인으로 설정합니다.
- `CountIndex`: 인자로 전달한 체인 ID의 체인에 몇 개의 블록이 있는지 세어 반환합니다.
- `IterateIndexes`: 인자로 전달한 체인 ID의 체인의 offset 인덱스의 블록부터 limit 개수의 블록 해시들을 반환합니다. 인덱스가 작은 것 부터 높은 것 순으로 정렬되어 있습니다.
- `IndexBlockHash`: 인자로 전달한 체인 ID의 체인의 index 블록의 해시를 반환합니다.
- `AppendIndex`: 인자로 전달한 블록해시를 체인 ID의 체인에 붙이고 그 인덱스를 반환합니다.
- `ForkBlockIndexes`: 체인을 포크합니다. 사용하지 않는 것을 권장합니다.
- `GetTransaction`: TxId에 대응하는 트랜잭션을 스토어에서 찾아 반환합니다.
- `PutTransaction`: 트랜잭션을 스토어에 저장합니다.
- `IterateBlockHashes`: 체인에 포함 여부와 관계없이 모든 블록들의 해시를 반환합니다.
- `GetBlock`: 블록해시에 대응하는 블록을 스토어에서 찾아 반환합니다.
- `GetBlockIndex`: 블록해시에 대응하는 블록 인덱스를 스토어에서 찾아 반환합니다.
- `GetBlockDigest`: 블록해시에 대응하는 [블록 다이제스트](https://github.com/planetarium/libplanet/blob/5.5-maintenance/src/Libplanet.Store/BlockDigest.cs)를 스토어에서 찾아 반환합니다. 블록 다이제스트는 블록에서 트랜잭션의 내용물을 제거한, 스토리지 저장을 위한 자료 구조입니다.
- `PutBlock`: 블록을 스토어에 저장합니다. 내부적으로 블록의 트랜잭션들 역시 스토어에 저장합니다.


### RocksDBStore

Libplanet은 `IStore` 의 구현체를 몇 가지 제공하지만, 그 중 권장하는 것은 `RocksDBStore` 입니다. RocksDB는 고성능의 NoSQL Key-Value 스토리지이고, libplanet에서는 최적화를 위해 자주 사용하는 값들에 대한 캐싱을 진행 사용하고 있습니다.

상세 구현은 해당 [소스 코드](https://github.com/planetarium/libplanet/blob/5.5-maintenance/src/Libplanet.RocksDBStore/RocksDBStore.cs)를 참고해주세요.


## IStateStore

### 인터페이스

`IStateStore` 인터페이스를 구현하는 구현체들은 반드시 다음의 함수들을 구현합니다. [코드](https://github.com/planetarium/libplanet/blob/5.5-maintenance/src/Libplanet.Store/IStateStore.cs)

### TrieStateStore

Libplanet은 `IStateStore` 의 구현체로서 Merkle-Patricia trie (이하 MPT) 베이스의 `TrieStateStore` 를 제공하고 있습니다. 내부적으로는 역시 RocksDB 베이스의 `RocksDBKeyValueStore` 를 사용하며, 자세한 구현은 MPT의 이해가 필요합니다.

MPT는 이더리움에서 상태를 저장하기 위한 자료 구조로서 일부만 변화했을 때 전체가 크게 바뀌지 않는 특징을 가지고 있고, 변화를 추적하기 용이합니다. 보다 자세한 설명은 [이더리움 공식 문서](https://ethereum.org/en/developers/docs/data-structures-and-encoding/patricia-merkle-trie/) 를 참고해주세요.

