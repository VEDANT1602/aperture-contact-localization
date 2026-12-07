# Five or six touches to center an elliptical aperture

With 220 ms per touch, five contacts gave 1,434 accurate, on-time center estimates on 3,200 simulated starts. Six contacts gave 514. At 200 ms per touch all 2,310 geometrically accurate six-contact fits finished on time.

![Percentage of all starts meeting the accuracy and time requirements as contact duration changes](study/timing-curve.png)

All starts used one ellipse and a 0.25 mm center tolerance. Under the 1.8 s deadline, six 220 ms touches and 0.42 s of overhead leave 0.06 s for the correction. At the assigned 30 mm/s, the probe can travel only 1.8 mm. A reader with a different cycle budget can use the stored fit error and travel distance for each start. [Paired fixtures](study/fixtures.csv) · [Timing sweep](study/timing_frontier.csv)

From the repository root, run `python -m pip install -r study/requirements.txt` in the [documented Python environment](study/README.md), then `python study/verify.py`. The check covers four-contact ambiguity, noiseless centers, and the current timing tables. The root-level solver belongs to the earlier four-contact experiment.

Worked geometry example by Vedant Thaker. [Edition history](study/PREPARATION.md) · [Technical-report catalog](https://github.com/VEDANT1602/research-library/blob/main/CATALOG.md)

[Paper (PDF)](manuscript.pdf) · [Editable text](manuscript.md) · [Methods and study files](study/README.md) · [Manuscript history](study/VERSION.md)

[Author-owned software license](LICENSE) · [Third-party terms](LICENSING.md) · [Previous version](https://github.com/VEDANT1602/aperture-contact-localization/tree/4ad1174b78bda6b990f2fcc977d9d9cc882cb899)
