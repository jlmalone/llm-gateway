# Reviewing storage and transfers

On the local dashboard open **Fleet → Storage and transfers**. Choose one drive
observation and one transfer status file, one at a time. Opening a new observation
replaces its own column. Clear both to discard them. Dashboard Refresh updates
the ordinary fleet view. It cannot reread a file on your computer.

Only use sanitized data on a trusted installation. The panel reads up to 64 KiB
per file locally, keeps the display in memory and does not submit content.
No drive commands, model calls, database changes or service restarts are involved.
The remote surface does not enable the panel. This UI distinction is not an access
control boundary. Do not put confidential data on an untrusted LAN dashboard.

## Supported input

A schema 1 Linux observer record uses integer counters and Unix seconds.
An MMC observation can omit queue depth and I/O errors. The observer can also
return an unknown state without a timestamp. Example with synthetic counters:

```json
{"schema":1,"observedAt":1700000000,"device":"sda","state":"running","reads":230,"writes":0,"inFlight":0,"ioErrors":2,"queueDepth":1,"readOnly":1}
```

A transfer snapshot is one UTC status line from a copy runner. For example:

```text
2023-11-14T22:13:20Z copy 1,024,000 12% 8.00MB/s 0:00:10 (xfr#4, ir-chk=10/40)
```

Both examples should appear stale. The age check uses the viewing device's clock.
A running kernel device may be asleep or unreadable. A cumulative error total
does not identify a fresh incident. Never group observations across boots by
kernel device name alone. Enumeration can change percentages, and resumed passes
can overlap. A transfer status cannot authorize cleanup.

## Upgrade and rollback checklist

1. Fetch the upstream main branch and review changes against the common ancestor.
   Compare the dashboard asset list, shell, version digest, LAN wrapper, remote
   permissions and service layout. Preserve the upstream license.
2. Inventory each target independently. Record the actual unit, runtime root,
   architecture, source hashes, wrapper and previous release privately. A packaged
   root filesystem and a source checkout require separate update paths. Never
   copy the development tree over a live installation.
3. Stage the complete reviewed version in isolation. Confirm old and new shells
   resolve matching assets. Check both themes and narrow screens, with and without
   a primary rig. Try valid, stale, unknown, interrupted, oversized and malformed
   inputs. Verify no upload or persistent storage and no remote panel exposure.
4. Once validated, schedule a single canary outside active transfers. Preserve
   accounts, history, configuration and ingress policy. Switch only the component
   that owns the dashboard. Confirm local Fleet, Coding and remote denial checks.
   On failure restore the prior version and repeat those checks before continuing.
5. Record the verified release and rollback reference before updating another node.

A future live feed needs its own authorization, bounded payload, stable device and
boot identity, explicit timestamps and a separate failure path. Keep it outside
the shared Fleet response until access controls and denial cases are proven.
