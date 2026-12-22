<div align="center">
  <img src="assets/hitarth-noir-v2.gif" alt="Dark security thriller title sequence with surveillance cuts: Hitarth Jain, Security Engineering and AI Security Research" width="100%">
  <p>
    <a href="https://github.com/pulls?q=is%3Apr+author%3AYeagerist0+is%3Amerged"><img src="https://img.shields.io/badge/merged_PRs_in_other_projects-52-8b0000?style=for-the-badge&labelColor=0d0d0d" alt="52 merged pull requests in other projects"></a>
    <a href="https://github.com/pulls?q=is%3Apr+author%3AYeagerist0+is%3Amerged+repo%3Arapid7%2Fmetasploit-framework"><img src="https://img.shields.io/badge/Metasploit-30_merged-8b0000?style=for-the-badge&labelColor=0d0d0d" alt="30 merged in Metasploit"></a>
    <a href="#02--security-advisories"><img src="https://img.shields.io/badge/security_advisories-2_published-8b0000?style=for-the-badge&labelColor=0d0d0d" alt="2 published security advisories"></a>
    <a href="https://www.kaggle.com/hitarthjain0"><img src="https://img.shields.io/badge/Kaggle-ARC--AGI--2_bronze-8b0000?style=for-the-badge&labelColor=0d0d0d" alt="ARC-AGI-2 bronze medal"></a>
  </p>
  <p><strong>I build tools that prove their findings, and experiments that show their limits.</strong></p>
  <p>Bengaluru · CS '27 · Open to security engineering and AI security research internships</p>
  <p><a href="https://yeagerist0.github.io">Portfolio</a> · <a href="https://www.linkedin.com/in/hitarthjain-security/">LinkedIn</a> · <a href="mailto:jainhitarth963@gmail.com">Email</a></p>
</div>

## 01 / Built and tested

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Yeagerist0/warrant">Warrant</a> · AppSec</h3>
      Go web testing agent that checks scope at DNS, dial and redirect time. Its evidence gate refuses unsupported impact claims.
      <br><br><a href="https://github.com/Yeagerist0/warrant#status">Design + tests →</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Yeagerist0/sentinelx">SentinelX</a> · Detection</h3>
      Linux eBPF telemetry flows through a Go backend into linked investigations.
      <br><br><a href="https://github.com/Yeagerist0/sentinelx#verified-live-this-build">Live agent validation →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Yeagerist0/theknight">TheKnight</a> · Cloud</h3>
      AWS misconfiguration scanner that produces reviewable Terraform fixes.
      <br><br><a href="https://github.com/Yeagerist0/theknight-pr-test/pull/1">PR opened by the tool →</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Yeagerist0/prompt-injection-soc-telemetry">SOC telemetry</a> · AI security</h3>
      A 66-payload evaluation across three narrator designs, with confidence intervals and a corrected scoring mistake.
      <br><br><a href="https://github.com/Yeagerist0/prompt-injection-soc-telemetry#results">Results + limitations →</a>
    </td>
  </tr>
</table>

<details>
<summary>What evidence-first means in Warrant</summary>

The tool's reviewer can reject a finding when the claimed impact outruns the proof:

```text
$ warrant review examples/finding.reachability-gap.json
Unauthenticated write on the pairing channel

not reportable
  blocked: primitive operates on a victim-scoped identifier, but no observed claim
           shows where an attacker obtains that identifier from an internet position;
           find the disclosure and make that the finding, or do not file
  reduced: claimed high, but observed evidence supports medium
```

[Full example and design notes](https://github.com/Yeagerist0/warrant#why-it-works-this-way)

</details>

## 02 / Security advisories

Two vulnerabilities I reported privately in OWASP Agent Memory Guard, published with finder credit and fixed:

| Advisory | Severity | What failed |
|---|---|---|
| [GHSA-fw7x-cwvp-w568](https://github.com/OWASP/www-project-agent-memory-guard/security/advisories/GHSA-fw7x-cwvp-w568) | High · 8.2 | A nesting-depth pad disabled the content detectors |
| [GHSA-mr6c-q273-8v8h](https://github.com/OWASP/www-project-agent-memory-guard/security/advisories/GHSA-mr6c-q273-8v8h) | Moderate · 4.9 | Glob patterns in `immutable_keys` got no integrity baselines |

## 03 / Patches that landed

As of 17 December 2026, 66 of my pull requests have merged, 52 of them in
repositories outside my own account. Thirty have merged in Metasploit. A selection:

| Project | Merged | Examples |
|---|---|---|
| **Metasploit** | 30 | [Login scanner stopped after the first wrong password](https://github.com/rapid7/metasploit-framework/pull/22077) · [Redirect check validated the wrong response](https://github.com/rapid7/metasploit-framework/pull/22088) · [String-key JSON-RPC responses rejected](https://github.com/rapid7/metasploit-framework/pull/22142) · [RPC job endpoint specs](https://github.com/rapid7/metasploit-framework/pull/22053) · [SNMP module crash fixes](https://github.com/rapid7/metasploit-framework/pull/22239) · [Credential reporting fixes](https://github.com/rapid7/metasploit-framework/pull/22240) |
| **ProjectDiscovery httpx and dnsx** | 10 | [Malformed DSL match/filter conditions accepted](https://github.com/projectdiscovery/httpx/pull/2830) · [Out-of-range DNS response codes accepted](https://github.com/projectdiscovery/dnsx/pull/1127) · [CSP domains missed across tabs and newlines](https://github.com/projectdiscovery/httpx/pull/2793) · [Absolute favicon URLs retried as paths](https://github.com/projectdiscovery/httpx/pull/2681) |
| **OWASP Agent Memory Guard** | 4 | [Bounded recursion in content detectors](https://github.com/OWASP/www-project-agent-memory-guard/pull/135) · [Events for swallowed detector errors](https://github.com/OWASP/www-project-agent-memory-guard/pull/138) |
| **OWASP WSTG and Core Rule Set** | 3 | [SSTI directive-syntax test probes](https://github.com/OWASP/wstg/pull/1506) · [Velocity and FreeMarker detection](https://github.com/coreruleset/coreruleset/pull/4774) |
| **NVIDIA garak** | 2 | [Detector loaded the wrong category](https://github.com/NVIDIA/garak/pull/2146) · [Config override ignored](https://github.com/NVIDIA/garak/pull/2243) |
| **TensorFlow** | 1 | [Input validation for `tf.name_scope` in eager mode](https://github.com/tensorflow/tensorflow/pull/128181) |

Current RPC testing contributions: [workspace endpoint specs](https://github.com/rapid7/metasploit-framework/pull/22335) and [module result endpoint specs](https://github.com/rapid7/metasploit-framework/pull/22336) are open with local tests passing and CI green; awaiting maintainer review.

[Browse all merged pull requests](https://github.com/pulls?q=is%3Apr+author%3AYeagerist0+is%3Amerged)

## 04 / Research notes

[Instruction provenance probe](https://github.com/Yeagerist0/instruction-provenance-probe) documents a length confound and a corrected null result. I leave failed hypotheses visible so the next experiment starts from what the evidence actually shows.

## 05 / Kaggle

**Notebooks Expert**, rank 1,001 of 56,860 in Code. 🥉 Bronze medal, [ARC Prize 2026 (ARC-AGI-2)](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-2) — team placed 190th of 3,543. ([Profile](https://www.kaggle.com/hitarthjain0))

[ARC-AGI-2 dual-pass pooled](https://github.com/Yeagerist0/arc-agi2-dual-pass-pooled) — the bronze-medal notebook: Qwen3-4B with per-task LoRA test-time training, two independent decoding passes pooled by vote, and a CPU symbolic pre-pass that injects certified leave-one-out solutions ahead of the model's own guesses.

<p align="center"><strong>Go · Python · eBPF · Linux · AWS · Terraform · PyTorch · Burp Suite</strong></p>
