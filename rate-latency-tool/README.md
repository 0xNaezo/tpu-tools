## Leader tracking experiment (this branch)

This branch builds the tool against the Agave branch
[`tpu-client-next-leader-tracking-experiment`](https://github.com/0xNaezo/agave/tree/tpu-client-next-leader-tracking-experiment),
to measure on mainnet whether the new leader tracking in `solana-tpu-client-next` (anza-xyz/agave#17111)
lands transactions better than the current one.

The Agave branch is the PR branch
[`tpu-client-next-leader-tracking`](https://github.com/0xNaezo/agave/tree/tpu-client-next-leader-tracking)
plus one commit with runtime switches:
- The current slot is tracked from slot events with a plausibility guard instead of the median of
  recent events.
- The end of the current leader window is estimated from slot timing.
- When a transaction sent now would reach the current leader after its window ends
  (`window_end - now <= rtt / 2 + margin`), it is sent to the following leaders instead. This tool
  has its own send loop, so the same rule is applied there through
  `connection_workers_scheduler::skip_current_leader`.

### Build

```sh
cargo build --release -p solana-rate-latency-tool
```

Cargo fetches the Agave fork from git. `Cargo.lock` is seeded from Agave's lock because Agave needs
the yanked `pretty-hex 0.4.3`, so do not run `cargo update`.

### Modes

| Variable | Values |
|---|---|
| `TPU_CLIENT_NEXT_LEADER_TRACKING` | `legacy`: slot estimate as on master, the current leader is never skipped (baseline).<br>`new-no-skip`: new slot tracking, the current leader is never skipped.<br>`new` (default): new slot tracking, and the current leader is skipped near the end of its window. |
| `TPU_CLIENT_NEXT_SEND_MARGIN_MS` | Margin of the skip rule, default `100`. |

An invalid value makes the tool panic, so a run never records data in an unintended mode. With
`RUST_LOG=solana_tpu_client_next=info` the chosen values are logged on first use.

The CSV has an extra last column, `skipped_current_leader`: whether the current leader was skipped
for that transaction (`true`/`false`; empty for transactions not sent by this tool).

### Suggested runs

- Use `yellowstone-leader-tracker` or `custom-leader-tracker` for slot updates. The public
  `api.mainnet-beta.solana.com` websocket delivers slot updates 1–7 s late, so no mode can track
  leader windows from it (`ws-leader-tracker` misses in both modes).
- Compare `legacy` and `new` with `--send-fanout 1`, where skipping matters most, and with
  `--send-fanout 2`. `new-no-skip` separates the effect of slot tracking from the effect of skipping.
- Run the modes at the same time from the same host, each with its own accounts file and output
  file, so they see the same network conditions. Processes that share one staked identity share its
  QUIC stream quota; at this tool's rates that should not matter, but alternating runs avoid it.

```sh
TPU_CLIENT_NEXT_LEADER_TRACKING=legacy $TOOL ... read-accounts-run --accounts-file accounts-legacy.json \
  --send-fanout 1 --output-csv-file legacy.csv yellowstone-leader-tracker "$GRPC_URL" "$GRPC_TOKEN"
TPU_CLIENT_NEXT_LEADER_TRACKING=new $TOOL ... read-accounts-run --accounts-file accounts-new.json \
  --send-fanout 1 --output-csv-file new.csv yellowstone-leader-tracker "$GRPC_URL" "$GRPC_TOKEN"
```

Compare the share of landed transactions (rows with `received_slot`), `received_slot - sent_slot`
and `received_timestamp - sent_timestamp`, also split by `skipped_current_leader`.

## Rate latency tool

Tool sends memo transactions avery `--send-interval` ms for the duration `--duration`.
Each memo has the following info: `transaction_id, generation_timestamp, target_slot`.
Optionally, tx fee might be specified.

What data we can collect from this

* `slot_latency = landed_slot - target_slot` where `landed_slot` we can get from network,
* Number of transactions being lost vs time
* `time_latency = received_timestamp - sent_timestamp` which, offcourse, includes many latencies.
* Measure txs reordering.

### Run without saving created payers (only on private cluster)

In this case tool creates accounts instantly and they are dropped after the run.
This is useful for tests on private cluster.

```rust
solana-rate-latency-tool -ul --authority config/faucet.json --validate-accounts run --duration 60 --num-payers 128 --payer-account-balance 10 --send-fanout 2 --send-interval 100 --staked-identity-file config/bootstrap-validator/identity.json
```

### Run with saving created payers (on testnet, mainnet)

For mainnet and even testnet it is desirable to save created payer accounts.
This is achieved by the tool by first creating accounts and saving it to file `accounts.json`:

```rust
solana-rate-latency-tool -ut --authority "funder.json" --validate-accounts write-accounts --accounts-file accounts.json --num-payers 8 --payer-account-balance 1
```

And later sending transactions using generated accounts:

```rust
TOOL="/solana-rate-latency-tool"
FUNDER="funder.json"
IDENTITY="validator_identity.json" # for staked connection
DURATION=600

$TOOL -ut --authority $FUNDER --validate-accounts read-accounts-run  --accounts-file accounts.json --staked-identity-file $IDENTITY --send-interval 50 --duration $DURATION --compute-unit-price 10 --yellowstone-url "http://api.testnet.solana.com" --send-fanout $FANOUT  --output-csv-file out.csv yellowstone-leader-tracker "http://api.testnet.solana.com"  2> err.txt
```

### How to analyze the results

The result of the execution is file specified by `--output-csv-file`. This file has csv format and might be analyzed elsewhere.

### How to setup local validator with geyser plugin (yellostone)

For geyser plugin to work with validator it is important that versions of rust match.
To build yellostone with agave from master, I use this branch https://github.com/KirillLykov/yellowstone-grpc/tree/klykov/update-to-agave-master.

When running validator, you need to add one additional cla: ` --geyser-plugin-config yellowstone-grpc/yellowstone-grpc-geyser/config.json`.
The config file contains path to the `libyellowstone_grpc_geyser.so` file, check that it is correct.
Beside of that, change the option `"replay_stored_slots"` because by default it is 0.


