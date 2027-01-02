
## GBT

Green Bank Telescope clock correction file

This file records the difference between UTC(GBT) and UTC(GPS).

The observatory distributes this file on the Web, updated about daily.

A discrepancy arose between the observatory-distributed file and the
file in this repository (which had been identical to the 
observatory-distributed one up to that point). Around 
2023-03-20 (MJD 60023), the first ~11 entries in the 
observatory-distributed file were changed to zero.
Ryan Lynch expressed surprise that this had occurred, but no
resolution had arisen as of 2024-02-14. Since this resulted in
the new file failing validation and the file in this repository
not updating, at that point I (Anne Archibald) decided to
switch those entries to match the observatory values. The old values
are available from the version of the file in git tag 
"gbt-mystery-values".

In May 2024, the values were changed back in the source file.
This resulted in the file failing validation and refusing to update,
again. As of February 2025, this should be fully resolved and the
original values restored, on both ends.

If questions arise, contact Ryan S. Lynch <rlynch@nrao.edu>.

|     |     |
|:--- |:--- |
| File | `tempo/clock/time_gbt.dat` |
| Authority | observatory |
| URL in repository | <https://raw.githubusercontent.com/ipta/pulsar-clock-corrections/main/tempo/clock/time_gbt.dat> |
| Original download URL | <https://www.gb.nrao.edu/~fghigo/timer/time_gbt.dat> |
| Format | tempo |
| Bogus last correction | False |
| Clock file start | 2000-12-31 MJD 51909.5 |
| Clock file end | 2026-12-20 MJD 61394.5 |
| Update interval (days) | 1 |
| Last update attempt | 2027-01-02 |
| Last update result | Validation failed |

Log entries from the last few update attempts:
```
2026-12-22 02:18:08.359 - Updated
2026-12-24 00:35:31.729 - Failed to download: <urlopen error timed out>
2026-12-25 00:28:12.466 - Failed to download: <urlopen error timed out>
2026-12-26 00:22:10.235 - Failed to download: <urlopen error timed out>
2026-12-26 23:52:36.387 - Failed to download: <urlopen error timed out>
2026-12-28 00:07:21.040 - Failed to download: <urlopen error timed out>
2026-12-29 03:08:40.949 - Failed to download: <urlopen error timed out>
2026-12-31 01:13:23.995 - Failed to download: <urlopen error timed out>
2027-01-01 01:32:21.210 - Validation failed: New version of tempo/clock/time_gbt.dat has decreased from 9276 to 0 measurements.
2027-01-02 01:24:47.819 - Validation failed: New version of tempo/clock/time_gbt.dat has decreased from 9276 to 0 measurements.
```
[Full log](https://raw.githubusercontent.com/ipta/pulsar-clock-corrections/main/log/tempo/clock/time_gbt.dat.log)

Leading comments from clock file:

     -2740.50       0.0        -0.503 1    32764-dec
     -2612.50       0.0        -0.503 1    00-dec-00



All clock corrections:

![plot of all clock corrections](time_gbt.dat.png "All corrections")

Recent clock corrections:

![plot of recent clock corrections](time_gbt.dat.short.png "Recent corrections")

