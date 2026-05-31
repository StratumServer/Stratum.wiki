This feature puts a hard budget around packet dispatch on the main thread.

## What It Does

`StratumPacketBackPressure` drains `ClientPackets` with three constraints:

- max wall-clock time per tick
- max packets per client per tick
- max per-client backlog before optional kick

The point is fairness and tick stability, not max throughput at any cost.

## Config Surface

`StratumPacketBackPressureConfig`:

```csharp
public bool Enabled { get; set; } = true;
public int MaxMillisecondsPerTick { get; set; } = 25;
public int MaxPacketsPerClientPerTick { get; set; } = 32;
public int MaxQueueDepthPerClient { get; set; } = 2000;
public bool KickOnQueueOverflow { get; set; } = true;
public string KickMessage { get; set; } = "Disconnected by Stratum packet back-pressure";
```

## Core Drain Logic

From `StratumPacketBackPressure.DrainAndDispatch(...)`:

```csharp
long start = Stopwatch.GetTimestamp();
long budgetTicks = (long)maxMs * ticksPerMs;

while (true)
{
    if (Stopwatch.GetTimestamp() - start >= budgetTicks) break;
    if (!source.TryDequeue(out ReceivedClientPacket pkt)) break;

    servedThisTick.TryGetValue(cid, out int served);
    if (served >= perClientCap)
    {
        deferred.Add(pkt);
        backlogPerClient.TryGetValue(cid, out int backlog);
        backlog++;
        backlogPerClient[cid] = backlog;
        ...
        continue;
    }

    dispatch(pkt);
    dispatched++;
    servedThisTick[cid] = served + 1;
}
```

Deferred packets are requeued for the next tick:

```csharp
for (int i = 0; i < deferredCount; i++)
{
    source.Enqueue(deferred[i]);
}
```

## Kick Behavior

If queue overflow kicking is enabled and a client's backlog crosses the threshold, the drain loop can kick that client once per tick.

```csharp
if (bp.KickOnQueueOverflow && backlog > queueKick && pkt.client != null)
{
    kick(pkt.client, ...);
}
```

## Integration Point

`ServerMain` uses this through `StratumRuntime.PacketBackPressure.DrainAndDispatch(...)` instead of unbounded queue drain.

## Related Files

- `sources/VintagestoryLib/Vintagestory/Server/StratumPacketBackPressure.cs`
- `sources/VintagestoryLib/Vintagestory/Server/StratumConfig.cs` (`StratumPacketBackPressureConfig`)
- `patches/VintagestoryLib/Vintagestory.Server/ServerMain.cs.patch`
