# Incident: peak check-in latency on 3F

- **Date / time:** 2026-06-15 18:10–18:55 JST
- **Reported by:** front desk (multiple guests reporting slow Wi-Fi)
- **Symptom (observed):** pages load slowly / video buffering on 3F during evening check-in; resolves later in the evening

## Impact  (= Situation)
~12–15 guests on 3F affected during the 18:00–19:00 check-in peak. Recurs most
weekday evenings. Front desk fielding repeated complaints.

## Investigation  (= Task / Action)
Pulled `monitoring/latency_log.csv` for 18:00–19:00 across the week and correlated
spikes with AP client counts and check-in volume.

| Test | Result |
|------|--------|
| ping gateway | 2–4 ms, stable |
| ping DNS (1.1.1.1) | normal |
| ping external IP (8.8.8.8) | 110–140 ms during peak, ~20 ms off-peak |
| DNS name resolution | OK |
| throughput | drops to ~15 Mbps/client at peak vs ~90 Mbps off-peak |

Internal (gateway) latency was fine → not a WAN/ISP outage. Degradation tracked
client count on **AP-3F-01** specifically.

## Hypotheses & verification  (= Action)
- WAN saturation? → off-peak external latency normal, gateway healthy → ruled out.
- Single-AP overload? → AP-3F-01 hit 40+ clients at peak while AP-3F-02 sat near-idle → likely.
- Channel interference? → analyzer showed AP-3F-01 and a neighbor on overlapping 2.4GHz channel → contributing.
- DHCP starvation? → pool utilization ~95% at peak; lease time set to 24h → IPs not recycling fast enough → contributing.

## Root cause
Combination: client concentration on one AP (poor load distribution) + 2.4GHz
channel overlap + over-long DHCP lease causing near-pool-exhaustion at peak.

## Action taken
- Re-planned channels (non-overlapping) and enabled band steering to push capable
  clients to 5GHz.
- Adjusted AP power/placement balance so 3F clients split across both APs.
- Shortened DHCP lease to 4h to recycle addresses faster.

## Result  (= Result — QUANTIFY)
Peak external latency 110–140 ms → 20–30 ms. Per-client peak throughput ~15 → ~70 Mbps.
DHCP peak utilization 95% → ~60%. Front-desk Wi-Fi complaints ~6/week → 1/week.
See `assets/3f-latency-before-after.png`.

## Prevention
Added a monitor threshold alert when any AP exceeds 30 clients or DHCP pool > 80%.
Documented the channel plan in `baseline/`.

## What I learned
"Slow at 18:00" was a symptom of three stacked causes; only the time-series data
exposed all three. Maps to **Dive Deep** (data over guesswork) and **Ownership**
(set up monitoring and drove it end to end without being asked).
