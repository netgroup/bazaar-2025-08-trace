# MANTIS-001 · Windows malware network traces

MANTIS-001 contains **2,652 packet captures** with **1,943,316 packets** attributed to Windows malware executions from the Bazaar 2025-08 collection. Each capture corresponds to a distinct malware binary.

The collection campaign assigned a five-minute execution window to each of 4,658 samples. This repository contains the traces for the 2,652 samples for which MANTIS observed and attributed network traffic. It includes no malware executables or full host captures.

## Find a trace

Start with the [dataset descriptor](dataset_Bazaar_2025_08.yaml). Each entry under `traces` describes one capture.

| Field | Meaning |
| --- | --- |
| `binary_sha256` | SHA-256 digest of the analyzed executable. Search for this value to find a sample. |
| `trace_uri` | Path to the corresponding `clean.pcap`, relative to the repository root. |
| `trace_sha256` | SHA-256 digest of the PCAP file. Use this value to verify the downloaded capture. |
| `packets` | Number of packets in the capture. |

## Download and verify

Two large captures use [Git LFS](https://git-lfs.com/). Install Git LFS before cloning to retrieve the actual PCAP files.

```sh
git lfs install
git clone https://github.com/netgroup/bazaar-2025-08-trace.git
cd bazaar-2025-08-trace
git lfs pull
```

To verify a capture, run `sha256sum` on Linux or `shasum -a 256` on macOS with the path from `trace_uri`. Compare the result with `trace_sha256` in the same entry.

## Interpret the labels

MANTIS correlates socket events from monitored Windows processes and threads with packets in a host capture. Each `clean.pcap` contains the traffic attributed to one execution. The label describes which execution the traffic was associated with. It does not imply that every packet is malicious. Activity outside the observation window is not captured.

## Associated manuscript

*Accurate Attribution of Malware Network Traffic for Evolving Security Datasets*
