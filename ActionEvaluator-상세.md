이 문서에서는 액션이 어떤 과정을 통해 Evaluate 되는지에 대해 설명합니다.

`BlockChain` 에서 블록을 붙일 때, 블록 내의 트랜잭션을 붙여보고 실행합니다. 이는 [`IActionEvaluator.Evaluate()`](https://github.com/planetarium/libplanet/blob/5.5-maintenance/src/Libplanet/Blockchain/BlockChain.Evaluate.cs#L86) 함수를 호출하는 것으로부터 시작합니다.