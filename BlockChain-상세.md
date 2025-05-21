이 문서에서는 `BlockChain.Append` 를 통해 실제로 블록이 붙을 때 어떤 과정을 통해 붙는지에 대해 설명합니다.

### `BlockChain.Append`

[코드](https://github.com/planetarium/libplanet/blob/main/src/Libplanet/Blockchain/BlockChain.cs#L547)

기본적으로 `Swarm` 을 실행했다면 `Swarm` 안에서 블록을 붙일 때 호출되고, 블록 객체를 인자로 넣어서 직접 호출할 수도 있습니다.

위 코드를 보게 되면 크게 두 패스로 나뉘는 것을 볼 수 있는데 `AppendStateRootHashPreceded` 는 Sloth가 적용되기 전 레거시 블록들에 대해서만 호출되고, 새로 찍힌 블록들은 모두 `else` 블록을 타게 됩니다.