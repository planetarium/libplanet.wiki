이 문서에서는 `BlockChain.Append` 를 통해 실제로 블록이 붙을 때 어떤 과정을 통해 붙는지에 대해 설명합니다.

### `BlockChain.Append`

[코드](https://github.com/planetarium/libplanet/blob/main/src/Libplanet/Blockchain/BlockChain.cs#L547)

기본적으로 `Swarm` 을 실행했다면 `Swarm` 안에서 블록을 붙일 때 호출되고, 블록 객체를 인자로 넣어서 직접 호출할 수도 있습니다.

위 코드를 보게 되면 크게 두 패스로 나뉘는 것을 볼 수 있는데 `AppendStateRootHashPreceded` 는 Sloth가 적용되기 전 레거시 블록들에 대해서만 호출되고, 새로 찍힌 블록들은 모두 `else` 블록을 타게 됩니다. `else` 블록에서는 아래의 `Append` 함수를 호출합니다.

```csharp
        internal void Append(
            Block block,
            BlockCommit blockCommit,
            bool render,
            bool validate = true)
        {
            if (Count == 0)
            {
                throw new ArgumentException(
                    "Cannot append a block to an empty chain.");
            }
            else if (block.Index == 0)
            {
                throw new ArgumentException(
                    $"Cannot append genesis block #{block.Index} {block.Hash} to a chain.",
                    nameof(block));
            }

            _logger.Information(
                "Trying to append block #{BlockIndex} {BlockHash}...", block.Index, block.Hash);

            if (validate)
            {
                block.ValidateTimestamp();
            }

            _rwlock.EnterUpgradeableReadLock();
            Block prevTip = Tip;
            try
            {
                if (validate)
                {
                    ValidateBlock(block);
                    ValidateBlockCommit(block, blockCommit);
                }

                var nonceDeltas = ValidateBlockNonces(
                    block.Transactions
                        .Select(tx => tx.Signer)
                        .Distinct()
                        .ToDictionary(signer => signer, signer => Store.GetTxNonce(Id, signer)),
                    block);

                if (validate)
                {
                    ValidateBlockLoadActions(block);
                }

                if (validate && Policy.ValidateNextBlock(this, block) is { } bpve)
                {
                    throw bpve;
                }

                foreach (Transaction tx in block.Transactions)
                {
                    if (validate && Policy.ValidateNextBlockTx(this, tx) is { } tpve)
                    {
                        throw new TxPolicyViolationException(
                            "According to BlockPolicy, this transaction is not valid.",
                            tx.Id,
                            tpve);
                    }
                }

                _rwlock.EnterWriteLock();
                try
                {
                    if (validate)
                    {
                        ValidateBlockStateRootHash(block);
                    }

                    // FIXME: Using evaluateActions as a proxy flag for preloading status.
                    const string TimestampFormat = "yyyy-MM-ddTHH:mm:ss.ffffffZ";
                    _logger
                        .ForContext("Tag", "Metric")
                        .ForContext("Subtag", "BlockAppendTimestamp")
                        .Information(
                            "Block #{BlockIndex} {BlockHash} with " +
                            "timestamp {BlockTimestamp} appended at {AppendTimestamp}",
                            block.Index,
                            block.Hash,
                            block.Timestamp.ToString(
                                TimestampFormat, CultureInfo.InvariantCulture),
                            DateTimeOffset.UtcNow.ToString(
                                TimestampFormat, CultureInfo.InvariantCulture));

                    _blocks[block.Hash] = block;

                    foreach (KeyValuePair<Address, long> pair in nonceDeltas)
                    {
                        Store.IncreaseTxNonce(Id, pair.Key, pair.Value);
                    }

                    foreach (var tx in block.Transactions)
                    {
                        Store.PutTxIdBlockHashIndex(tx.Id, block.Hash);
                    }

                    if (block.Index != 0 && blockCommit is { })
                    {
                        Store.PutChainBlockCommit(Id, blockCommit);
                    }

                    foreach (var ev in block.Evidence)
                    {
                        if (Store.GetPendingEvidence(ev.Id) != null)
                        {
                            Store.DeletePendingEvidence(ev.Id);
                        }

                        Store.PutCommittedEvidence(ev);
                    }

                    Store.AppendIndex(Id, block.Hash);
                    _nextStateRootHash = null;

                    foreach (var ev in GetPendingEvidence().ToArray())
                    {
                        if (IsEvidenceExpired(ev))
                        {
                            Store.DeletePendingEvidence(ev.Id);
                        }
                    }
                }
                finally
                {
                    _rwlock.ExitWriteLock();
                }

                if (IsCanonical)
                {
                    _logger.Information(
                        "Unstaging {TxCount} transactions from block #{BlockIndex} {BlockHash}...",
                        block.Transactions.Count(),
                        block.Index,
                        block.Hash);
                    foreach (Transaction tx in block.Transactions)
                    {
                        UnstageTransaction(tx);
                    }

                    _logger.Information(
                        "Unstaged {TxCount} transactions from block #{BlockIndex} {BlockHash}...",
                        block.Transactions.Count(),
                        block.Index,
                        block.Hash);
                }
                else
                {
                    _logger.Information(
                        "Skipping unstaging transactions from block #{BlockIndex} {BlockHash} " +
                        "for non-canonical chain {ChainID}",
                        block.Index,
                        block.Hash,
                        Id);
                }

                TipChanged?.Invoke(this, (prevTip, block));
                _logger.Information(
                    "Appended the block #{BlockIndex} {BlockHash}",
                    block.Index,
                    block.Hash);

                HashDigest<SHA256> nextStateRootHash =
                    DetermineNextBlockStateRootHash(block, out var actionEvaluations);
                _nextStateRootHash = nextStateRootHash;

                IEnumerable<TxExecution> txExecutions =
                    MakeTxExecutions(block, actionEvaluations);
                UpdateTxExecutions(txExecutions);

                if (render)
                {
                    _logger.Information(
                        "Invoking {RendererCount} renderers and " +
                        "{ActionRendererCount} action renderers for #{BlockIndex} {BlockHash}",
                        Renderers.Count,
                        ActionRenderers.Count,
                        block.Index,
                        block.Hash);
                    foreach (IRenderer renderer in Renderers)
                    {
                        renderer.RenderBlock(oldTip: prevTip ?? Genesis, newTip: block);
                    }

                    if (ActionRenderers.Any())
                    {
                        RenderActions(evaluations: actionEvaluations, block: block);
                        foreach (IActionRenderer renderer in ActionRenderers)
                        {
                            renderer.RenderBlockEnd(oldTip: prevTip ?? Genesis, newTip: block);
                        }
                    }

                    _logger.Information(
                        "Invoked {RendererCount} renderers and " +
                        "{ActionRendererCount} action renderers for #{BlockIndex} {BlockHash}",
                        Renderers.Count,
                        ActionRenderers.Count,
                        block.Index,
                        block.Hash);
                }
            }
            finally
            {
                _rwlock.ExitUpgradeableReadLock();
            }
        }
```

우선 인자부터 살펴보면 `block` 은 붙일 블록, `blockCommit` 은 해당 블록의 `LastCommit`, `render` 는 이 블록을 붙이면서 `renderer`를 호출할지 여부, `validate`는 이 블록을 검증할지에 대한 여부를 정합니다.

`Swarm` 에서 블록을 싱크할 때는 `render` 및 `validate` 가 `true` 이므로 해당 상황을 가정하여 설명하겠습니다.

