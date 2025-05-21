이 페이지는 Libplanet의 기존 작동 방식과 Sloth업데이트 이후의 작동방식의 차이에 대하여 설명합니다.

## 요약

### 기존 방식

- `BlockChain.ProposeBlock(i)`이 실행될 때
  - `Block_{i}`에 포함하려 하는 `Tx`들을 `Block_{i-1}.StateRootHash`로부터 실행(`ActionEvaluation`)시켜 새로운 `StateRootHash`를 얻은 뒤, 이 새로운 값을 `Block_{i}.StateRootHash`로 기입합니다.

- `BlockChain.Append(Block_{i})`가 실행될 때
  - `Block_{i}`에 포함된 `Tx`들을 `Block_{i-1}.StateRootHash`로부터 실행(`ActionEvaluation`)시켜 새로운 `StateRootHash`를 얻은 뒤, 이 새로운 값이 `Block_{i}.StateRootHash`와 동일한지 여부를 확인합니다.

### Sloth 업데이트 이후의 방식

- `BlockChain.ProposeBlock(i)`이 실행될 때
  - 스토어에 저장되어있는 `NextStateRootHash`값을 읽어와, `Block_{i}.StateRootHash`에 기입합니다.

- `BlockChain.Append(Block_{i})`가 실행될 때
  - 스토어에 저장되어있는 `NextStateRootHash`값을 읽어와, `Block_{i}.StateRootHash`의 값과 동일한지 여부를 확인합니다.
  - `Block_{i}`에 포함된 `Tx`들을 `Block_{i}.StateRootHash`로부터 실행(`ActionEvaluation`)시켜 새로운 `StateRootHash`를 얻은 뒤, 이 새로운 값을 스토어에 `NextStateRootHash`로 저장합니다.


## 기존 방식


## Sloth 업데이트 이후의 방식

```mermaid
sequenceDiagram

participant BlockChain
participant IStore
rect rgb(230, 230, 255)
Note right of BlockChain: Received block
BlockChain->>BlockChain: ValidateBlock(i)
BlockChain->>IStore: BlockChain.Store.GetNextStateRootHash(i-1)
Note right of IStore: IStore have: NextStateRootHash(i-1) = StateRootHash(i)
IStore->>BlockChain: StateRootHash(i)
BlockChain->>BlockChain: ValidateStateRootHash(i)
Note right of BlockChain: Tip changed, Broadcast block
end
rect rgb(255, 230, 230)
BlockChain->>BlockChain: DetermineNextStateRootHash(i)
BlockChain->>IStore: PutNextStateRootHash(i)
Note right of IStore: IStore now have: NextStateRootHash(i) = StateRootHash(i+1)
BlockChain->>BlockChain: UpdateTxExecution(i)
BlockChain->>BlockChain: Render renderers(i)
end
```