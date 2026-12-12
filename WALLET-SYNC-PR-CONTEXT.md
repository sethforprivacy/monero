# Monero Wallet-Sync Serving Upstream PR Context & Handoff

> **Purpose:** Self-contained context for picking up maintainer feedback on PRs **#11851**, **#11852**, and **#11853** (and comments on **#11051** and **#11143**) in any future session or on any machine.
>
> **Where this file lives:**
> - Locally at `/Users/seth/repos/work/monero/WALLET-SYNC-PR-CONTEXT.md` (listed in `.git/info/exclude` so it never dirties PR branches).
> - Remotely on GitHub in `sethforprivacy/monero` on branch `notes/wallet-sync-prs` (`git show origin/notes/wallet-sync-prs:WALLET-SYNC-PR-CONTEXT.md`).

---

## 1. Quick Reference: Upstream PRs & Branches

All three PRs were opened on **2026-12-09** against `monero-project/monero` `master` (base commit `41d83c889`, *"Merge pull request #11756"*), from fork `sethforprivacy/monero`:

| PR | Branch (`origin` / local) | Commit | Diff | Status / Notes |
|---|---|---|---|---|
| **[#11851](https://github.com/monero-project/monero/pull/11851)** | `epee-binary-rpc-in-place` | `b0a1f70e0` | 5 files, `+140/-7` | **CLOSED in favor of #8867** (see §1b below: `#8867` won −24.8% warm CPU / −22.1% warm wall on glibc while `#11851` was a wash on glibc due to `mremap()`). |
| **[#11852](https://github.com/monero-project/monero/pull/11852)** | `rpc-getblocks-inline-output-indices` | `f5747d5c3` | 9 files, `+106/-31` | **OPEN — APPROVED (`jpk68` ACKed `f5747d5c3` on 2026-12-11).** Fetches `/getblocks.bin` output indices directly inside `BlockchainLMDB::get_blocks_from()` in the same LMDB read txn. |
| **[#11853](https://github.com/monero-project/monero/pull/11853)** | `blockchain-parallel-block-reads` | `c4eecb7bd` | 9 files, `+558/-20` | **OPEN (18/18 CI green on `8f35c1f03`).** Parallel deep block-range reads via `Blockchain`-owned `tools::threadpool`; updated in `066836d3a` (shared `block_read_budget`), `fd7f228d0` (prefix merge before rethrow + `threadpool::create()` cleanup), `8f35c1f03` (2-part suffix-error test), and `c4eecb7bd` (`threadpool::submit()` rollback on throw + CV handshake in suffix-error test). |

### Related Existing PRs (Commented With Benchmarks)

| PR | Author | Overlap / Context | Our Comment |
|---|---|---|---|
| **[#8867](https://github.com/monero-project/monero/pull/8867)** | `vtnerd` | DOMless `replace_serialization` (supersedes `#11851`) | [Benchmark comment](https://github.com/monero-project/monero/pull/8867#issuecomment-7565434219) — glibc `/getblocks.bin` benchmark: −22.1% warm wall (12.00 → 9.35 s), −24.8% warm CPU (10.60 → 7.97 s), −12.2% total CPU; noted `MAP_URI_AUTO_BIN2` follow-up. |
| **[#11051](https://github.com/monero-project/monero/pull/11051)** | `jpk68` | `--rpc-threads` (overlapped our `patches/0002`) | [Benchmark comment](https://github.com/monero-project/monero/pull/11051#issuecomment-7555614285) — documents the 2-wallet 43 MB/s plateau vs ~380 MB/s aggregate at 8 wallets. |
| **[#11143](https://github.com/monero-project/monero/pull/11143)** | `jpk68` | Read-write `m_blockchain_lock` (overlapped our `patches/0001`) | [Benchmark + safety comment](https://github.com/monero-project/monero/pull/11143#issuecomment-7555614804) — documents 8-wallet cold 113.5 s → 58.4 s and warns that `get_tx_outputs_gindexs()` needs a `db_rtxn_guard` across `tx_exists()` + `get_tx_amount_output_indices()` under a shared lock. |

### Companion Repository

- **Repo:** `sethforprivacy/simple-monerod-docker` (local: `/Users/seth/repos/personal/simple-monerod-docker`, `main` at `5efbd20`, pinned Monero `v0.18.5.5` commit `618450bc6b3c9fc87f82156c9b6153f6af00b814`)
- **Benchmark write-up & dead ends:** `docs/wallet-sync-serving-performance.md`
- **Adversarial harness:** `tests/adversarial.py` (`edge`, `reorg`, `reorgtx`, `livewriter`, `hostile`, `slow`)
- **Standalone jemalloc PR:** `sethforprivacy/simple-monerod-docker#289` (`perf/jemalloc-preload`)

---

## 2. Deep Design Notes & Invariants per PR

Use these notes when responding to maintainer review feedback so critical invariants are never accidentally regressed.

### PR #11851 — `epee-binary-rpc-in-place`
**Files touched:**
- `contrib/epee/include/storages/portable_storage.h`
- `contrib/epee/src/portable_storage.cpp`
- `contrib/epee/include/storages/portable_storage_template_helper.h`
- `contrib/epee/include/net/http_server_handlers_map2.h`
- `tests/unit_tests/epee_serialization.cpp`

**Key design decisions:**
1. **Header hygiene:** `write_binary` is declared as a `private` template member function in `portable_storage.h` and defined **only** in `contrib/epee/src/portable_storage.cpp`. This avoids `#include "portable_storage_to_bin.h"` in `portable_storage.h` while still having access to private `storage_block_header` and `m_root`.
2. **Single writer:** `store_to_binary(byte_stream&)`, `size_of_binary()`, and `store_to_binary(std::string&)` all call `write_binary()`. Output bytes are guaranteed identical to `store_to_binary(byte_slice&)`.
3. **`store_to_binary(byte_slice&)` left untouched:** Levin/P2P packets are typically well under the 8 KiB initial buffer size, so avoiding a two-pass count there keeps small-message behavior unchanged. (If a maintainer asks to also pre-size `byte_slice` using `size_of_binary()`, that's trivial — just `ss.reserve(size_of_binary())` — though worth noting the trade-off on tiny packets.)
4. **Unit test:** `epee_binary.store_to_string_matches_byte_slice` verifies `size_of_binary() == slice.size()`, byte-for-byte equality across scalars/strings/empty strings/arrays/nested objects, clearing of pre-existing string contents, and round-trip `load_t_from_binary`.
5. **Known dropped companion idea (do NOT re-propose as-is):** Splitting HTTP header + body into two `do_send()` writes in `http_protocol_handler.inl` was measured (+8% warm CPU win) and **dropped** because `monerod` runs with Nagle enabled (`tcp::no_delay{false}` → 40–200 ms delayed-ACK hit on every small RPC) and a completed head write re-arms the connection timer with `get_default_timeout()`, weakening slow-client write timeouts. Only a true vectored write (single queue entry carrying both buffers) would be safe.

---

### PR #11852 — `rpc-getblocks-inline-output-indices`
**Files touched:**
- `src/blockchain_db/blockchain_db.h`
- `src/blockchain_db/lmdb/db_lmdb.h`
- `src/blockchain_db/lmdb/db_lmdb.cpp`
- `src/blockchain_db/testdb.h`
- `src/cryptonote_core/blockchain.h`
- `src/cryptonote_core/blockchain.cpp`
- `src/cryptonote_core/cryptonote_core.h`
- `src/cryptonote_core/cryptonote_core.cpp`
- `src/rpc/core_rpc_server.cpp`

**Key design decisions:**
1. **Why inline inside `get_blocks_from()` instead of a separate `get_tx_output_indices_range()`:**
   - `get_blocks_from()` already holds a single `TXN_PREFIX_RDONLY()` and walks every `tx_id` sequentially via `m_cur_txs_pruned`.
   - Reading `m_cur_tx_outputs` inside the same read transaction means **0 extra read transactions**, **0 `tx_indices` hash probes**, **0 `m_blockchain_lock` re-acquisitions**, **0 magic reorg margins**, and **100% snapshot atomicity all the way to the chain tip** (fixing an existing upstream race where a tip reorg between `find_blockchain_supplement()` and `get_tx_outputs_gindexs()` returns HTTP 500).
   - `core_rpc_server.cpp` passes `get_miner_tx_hash = false` (skipping 399 redundant coinbase Keccak hashes per 400-block response; `h == start_height` still hashes `b.miner_tx` once to locate the initial `tx_id`).
2. **LMDB alignment safety:** Keys and values are extracted via `memcpy` (LMDB leaf records only guarantee 2-byte alignment). Empty `tx_outputs` values (`num_outputs == 0`) guard `if (num_outputs) memcpy(...)` to avoid UB on null/zero copy. Key size (`sizeof(uint64_t)`) and value size (`% sizeof(uint64_t) == 0`) are validated.
3. **`no_miner_tx == true` (`include_miner_tx_output_indices == false`) cursor fast path:**
   - Every block still gets an empty `std::vector<uint64_t>{}` placeholder at index `0` (matching upstream `res.output_indices[b].indices[0]`).
   - Between blocks that both have non-coinbase txs, the gap between consecutive lookups is `1` (the skipped coinbase). Checking `expected_tx_id > next_output_tx_id && expected_tx_id - next_output_tx_id == 1` advances past the coinbase with one `MDB_NEXT` and reads the next tx with a second `MDB_NEXT`, avoiding B-tree seeks. Across empty blocks (`gap > 1`), it falls back to `MDB_SET`.
4. **Empty response edge case (`qblock_ids_exclusive == true && start_height == total_height`):** `blockchain.cpp` clears both `blocks` and `*output_indices` before returning `true`.
5. **ZMQ (`src/rpc/daemon_handler.cpp`):** Untouched because the new parameters are defaulted (`output_indices = nullptr`, `include_miner_tx_output_indices = true`). If a maintainer asks to wire up `DaemonHandler::handle(GetBlocksFast)` too, it's straightforward and removes the per-tx `get_tx_outputs_gindexs()` loop there as well.
6. **Interaction with PR #11853:** If #11852 merges before #11853, updating #11853 to pass `output_indices ? &part_output_indices[i] : nullptr` into each worker's `get_blocks_from()` call is ~10 lines and parallelizes cold `tx_outputs` page faults too!

---

### PR #11853 — `blockchain-parallel-block-reads`
**Files touched (commits `e02792593` + `066836d3a` + `fd7f228d0`):**
- `src/common/threadpool.h`
- `src/common/threadpool.cpp`
- `src/blockchain_db/blockchain_db.h`
- `src/blockchain_db/lmdb/db_lmdb.h`
- `src/blockchain_db/lmdb/db_lmdb.cpp`
- `src/blockchain_db/testdb.h`
- `src/cryptonote_core/blockchain.h`
- `src/cryptonote_core/blockchain.cpp`
- `tests/unit_tests/blockchain_db.cpp`

**Updates from `@Ap4sh` reviews (`066836d3a` + `fd7f228d0`):**
- `066836d3a` ([reply](https://github.com/monero-project/monero/pull/11853#discussion_r4863443440)): Added `BlockchainDB::block_read_budget` + gap-safe serial finish (bounds aggregate speculative memory to ~1× cap instead of `nthreads × cap`).
- `fd7f228d0` ([reply 1](https://github.com/monero-project/monero/pull/11853#discussion_r4878344833), [reply 2](https://github.com/monero-project/monero/pull/11853#discussion_r4878345181)):
  - Build each block locally in `BlockchainLMDB::get_blocks_from()` before `blocks.push_back(std::move(current_block))` so a mid-block exception never leaves a partial entry in `parts[p]`.
  - Merge `parts[p]`'s valid prefix up to the byte/tx/block caps before checking `part_failed[p]`, suppressing speculative suffix errors inside a reached partition once caps are met.
  - Reserve `threads` upfront in `tools::threadpool::create()` and wrap worker spawning in `try` (with `lock` scoped inside) / `catch (...) { destroy(); throw; }` so partial startup joins all created workers cleanly before unwinding.
  - Added 5th GTest `parallel_block_reads.speculative_error_in_suffix_of_reached_part`; verified 16/16 (`5/5 parallel_block_reads.*` + `11/11 threadpool.*`) passing on Ubuntu 24.04 x86_64 glibc.
- `8f35c1f03` ([reply](https://github.com/monero-project/monero/pull/11853#discussion_r4878560265)): Tightened `speculative_error_in_suffix_of_reached_part` to a deterministic 2-part setup (`max_block_count=191` → 96 + 95 blocks, `max_tx_count=990`, errors at heights 109 / 108) asserting `budgeted_throws == 1` and `unbudgeted_calls == 0` so part 0 cannot fall back to the serial tail.
- `c4eecb7bd` ([reply 1](https://github.com/monero-project/monero/pull/11853#discussion_r4887296124), [reply 2](https://github.com/monero-project/monero/pull/11853#discussion_r4887296423)): Made `threadpool::submit()` move `f` inside `try`/`catch (...)` and call `obj->dec()` on enqueue failure; replaced the 15 ms sleep in `speculative_error_in_suffix_of_reached_part` with an explicit `std::condition_variable` handshake (`sync_mutex`/`sync_cv`). Verified 10/10 passes (~1 ms/run) + 11/11 `threadpool.*` on Ubuntu 24.04 x86_64 glibc.
- Note: if `#11852` merges first, rebasing `#11853` onto `#11852` is a trivial signature merge on `get_blocks_from()` (and allows parallelizing `output_indices` reads too).

**Critical invariants (do NOT break during review revisions!):**
1. **Why `Blockchain` owns `m_block_read_pool` instead of using `tools::threadpool::getInstanceForIO()`:**
   - `getInstanceForIO()` is a function-local `static` whose destructor runs at `atexit`, **after** `BlockchainLMDB::close()` calls `mdb_env_close(m_env)`.
   - Every thread that runs an LMDB read txn stores an `mdb_threadinfo` in `boost::thread_specific_ptr<mdb_threadinfo> m_tinfo`. `BlockchainLMDB::close()` only calls `m_tinfo.reset()` on the calling thread; if worker threads outlive `mdb_env_close()`, their TLS destructors call `mdb_txn_abort()` on a freed `MDB_env` (use-after-free at shutdown).
   - Resetting `m_block_read_pool` in `Blockchain::deinit()` **before** `m_db->close()` joins all worker threads cleanly so their `m_tinfo` destructors run while `m_env` is still open.
   - `Blockchain::~Blockchain()` is out-of-line in `blockchain.cpp`, so forward-declaring `class threadpool;` in `blockchain.h` avoids header bloat.
2. **NO caller `db_rtxn_guard` across `waiter.wait()`:**
   - During an LMDB map resize (`do_resize`, every +1 GiB), LMDB blocks new read transactions while waiting for active readers to drain.
   - Once `#11143` converts `m_blockchain_lock` to a read-write lock, a caller holding a read transaction while waiting for worker threads to open read transactions would **permanently deadlock** against a resizing writer.
   - Keeping the caller transaction-free across `waiter.wait()` completely prevents this (verified by the `livewriter` adversarial test: 6,154 parallel requests across 6 forced LMDB map resizes, 0 errors).
3. **`BLOCK_SERVE_REORG_MARGIN = 60`:**
   - Each worker opens its own LMDB read snapshot. Ranges within 60 blocks of the tip fall back to the upstream single-snapshot serial path so a concurrent reorg cannot splice blocks from two forks into one response.
4. **Exact `master` stopping rules in the merge loop:**
   - `master` differs from `v0.18.5.5`! On `master`, `db_lmdb.cpp` counts `num_txes += b.tx_hashes.size() + 1` (coinbase included) and `blocks` stores `std::tuple<hash, hash, blobdata>` (so tx blob size is `std::get<2>(tx).size()`).
   - The merge loop MUST check `if (done || blocks.size() >= max_block_count || !(size < FIND_BLOCKCHAIN_SUPPLEMENT_MAX_SIZE || blocks.size() < min_block_count)) break;` **before** checking `if (part_failed[p])` so a speculative failure in part `p` is never surfaced if parts `0..p-1` already filled the response cap.
   - Each worker receives `min_block_count = (i == 0 ? 3 : 0)`, `max_tx_count`, and `FIND_BLOCKCHAIN_SUPPLEMENT_MAX_SIZE` to bound speculative memory without altering the merged result.
5. **Honoring `--max-concurrency`:** `reader_threads = std::min(BLOCK_SERVE_READER_THREADS, (size_t)tools::get_max_concurrency())`. Passing `--max-concurrency 1` stays on the serial path cleanly.
6. **LMDB `maxreaders`:** Sized to `threads * 2 + 32` when `> 126` (handles both RPC servers + up to 7 persistent pool workers + P2P + txpool + external tools).

---

## 3. Benchmark & Verification Reference

**Hardware / Workload:**
- Host: 8-core Intel i7-6700T, 15 GB RAM, Samsung 970 EVO NVMe
- DB: Real pruned mainnet LMDB database
- Workload: 300 `/getblocks.bin` responses × 400 blocks = 120,000 blocks (2.54 GB of pruned block data), replaying exact `wallet2` epee-binary requests; OS page cache evicted between cold runs
- Baseline: unmodified `monerod` `v0.18.5.5` (`618450bc`)

**Isolated measurements (on `v0.18.5.5`):**
- Lock removal (`#11143` equivalent): 8 concurrent cold wallets **113.5 s → 58.4 s**
- RPC threads > 2 (`#11051` equivalent): removes 2-wallet 43 MB/s plateau (1 wallet 21 MB/s, 2 wallets 43 MB/s, 4/8/16 wallets flat at 43 MB/s on stock)
- Parallel block reads (`#11853`): single-wallet cold **109 s → 50 s** (>2× faster)
- Epee in-place serialization (`#11851`): warm **14.5 s → 13.5 s**, CPU **−7%**
- Batched output indices (`#11852` predecessor): single-wallet cold **46.3 s → 29.8 s (−36%)**, p50 **153 ms → 97 ms**, 8 concurrent cold **7.5 s → 6.0 s (−18%)**
- Full stack combined (with C-only jemalloc preload on Alpine musl):
  - Warm: **28.43 s → 13.58 s (−52%)**
  - Cold single-wallet: **117.67 s → 32.20 s (−73%)**
  - 8 concurrent wallets cold: **113.24 s → 6.65 s (−94%, 22 → 382 MB/s)**
  - 16 concurrent wallets cold: **113.66 s → 6.88 s (−94%)**
  - Daemon CPU: **147.6 s → 77.4 s (−48%)**

**Adversarial harness results (on `simple-monerod-docker` `5efbd20` with `tools::threadpool`):**
- `edge`: 218 `/getblocks.bin` shapes byte-identical to stock (16 parallel-reader, 66 batched-indices)
- `reorg`: 24-block reorg under load — 4,293 near-tip + 2,901 deep responses, 0 errors, 0 spliced, byte-identical
- `reorgtx`: real wallet tx-carrying reorg — 19,237 responses, 0 errors, popped tx returned to mempool, byte-identical
- `livewriter`: 2,000 blocks ingested with forced LMDB map resizes (`small-map.patch`) — 6,154 parallel requests across 6 resizes, 0 errors
- `hostile` & `slow`: all checks passed

---

## 4. How to Pick Up Feedback in a Future Session

### Check PR status & maintainer comments
```bash
for pr in 11851 11852 11853 11051 11143; do
  echo "=== PR #$pr ==="
  gh pr view $pr --repo monero-project/monero --json state,mergeable,reviewDecision,comments,reviews \
    --jq '{state, mergeable, reviewDecision, reviews: [.reviews[] | {author: .author.login, state, body}], comments: [.comments[-3:][] | {author: .author.login, body}]}'
done
```

### Rebase a PR branch onto latest `upstream/master`
```bash
cd /Users/seth/repos/work/monero
git fetch upstream master
git checkout <branch-name>
git rebase upstream/master
# After making & testing edits:
git push --force-with-lease origin <branch-name>
```

### On a brand-new machine
```bash
git clone --recursive https://github.com/sethforprivacy/monero.git monero
cd monero
git remote add upstream https://github.com/monero-project/monero.git
git fetch upstream master
git show origin/notes/wallet-sync-prs:WALLET-SYNC-PR-CONTEXT.md > WALLET-SYNC-PR-CONTEXT.md
echo "WALLET-SYNC-PR-CONTEXT.md" >> .git/info/exclude
```

### Fast local compile-check & unit test (via Docker Alpine builder or native toolchain)
- **Note on `master` + Alpine/musl:** `master` now compiles `src/fcmp_pp/fcmp_pp_rust` via Cargo targeting `*-unknown-linux-gnu` by default, so on a musl container build the C++ object targets directly (`epee`, `obj_common`, `obj_blockchain_db`, `obj_cryptonote_core`, `obj_rpc`, `obj_daemon_rpc_server`) and link `tests/unit_tests/epee_serialization.cpp` against `libepee.a` + `libgtest.a` (or use a glibc Linux / macOS toolchain with Rust installed for a full `daemon` + `unit_tests` link).
- On this Mac, a cached Docker build volume `monero-master-build` and image `monero-builder:local` already exist for fast incremental C++ checks.

---

## 5. Final Disposition (2026-12-12)

- **#11851:** Closed in favor of `#8867` after glibc benchmarking showed `#8867` achieved −24.8% warm CPU / −22.1% warm wall while `#11851` was a wash on glibc (`mremap()`).
- **#11852:** Approved by `jpk68` (`ACK f5747d5c3`), closed by Seth; clean standalone diff preserved on branch `rpc-getblocks-inline-output-indices` if anyone picks it up later.
- **#11853:** Approved by `Ap4sh` (`c4eecb7bd`), closed by Seth after `jpk68` noted that sharing an aggregate cap across `n` workers causes cap-hitting dense ranges (>20 tx/block on 1000-block requests) to fall back to the serial tail for `(n-1)/n` of the work (would need a metadata pre-pass to find the exact cut point before fanning out).
- **`simple-monerod-docker#289` (`perf/jemalloc-preload`):** Merged and shipped (subsequently bumped to jemalloc 5.4.0 in #290).
