<div align="center">

<h1>eswitch</h1>

<a href="https://github.com/Tape-Out/xrspec"><img alt="spec" src="https://img.shields.io/badge/spec-v0.3-2E3440?style=flat-square"></a>
<img alt="lang" src="https://img.shields.io/badge/lang-BSV-4C6A92?style=flat-square">
<img alt="bus" src="https://img.shields.io/badge/bus-flat-5E81AC?style=flat-square">
<a href="LICENSE-MIT"><img alt="MIT" src="https://img.shields.io/badge/MIT-5E81AC?style=flat-square"></a>
<a href="LICENSE-APACHE"><img alt="Apache-2.0" src="https://img.shields.io/badge/Apache--2.0-6D8CB5?style=flat-square"></a>
<a href="LICENSE-MULAN"><img alt="MulanPSL-2.0" src="https://img.shields.io/badge/MulanPSL--2.0-8FC6D6?style=flat-square"></a>

<sub>Cut through forwarding with a learned address table.</sub>

</div>

<hr>

<h3>Configuration</h3>

<div align="center">
<table>
<tr><th align="center" valign="middle"><small>Knob</small></th><th align="center" valign="middle"><small>Default</small></th><th align="center" valign="middle"><small>Type / Domain</small></th><th align="center" valign="middle"><small>Description</small></th></tr>
<tr><td align="center" valign="middle"><small><code>ports</code></small></td><td align="center" valign="middle"><small><code>4</code></small></td><td align="center" valign="middle"><small><code>[2, 8]</code></small></td><td align="center" valign="middle"><small>Parameter ports</small></td></tr>
<tr><td align="center" valign="middle"><small><code>macEntries</code></small></td><td align="center" valign="middle"><small><code>16</code></small></td><td align="center" valign="middle"><small><code>[4, 64]</code></small></td><td align="center" valign="middle"><small>Parameter macEntries</small></td></tr>
<tr><td align="center" valign="middle"><small><code>vlan</code></small></td><td align="center" valign="middle"><small><code>False</code></small></td><td align="center" valign="middle"><small><code>bool</code></small></td><td align="center" valign="middle"><small>Feature toggle vlan</small></td></tr>
</table>
</div>

<details>
<summary><sub>Register Map</sub></summary>

<br />

<div align="center">
<table>
<tr><th align="center" valign="middle"><small>Offset</small></th><th align="center" valign="middle"><small>Register</small></th><th align="center" valign="middle"><small>Description</small></th></tr>
<tr><td align="center" valign="middle"><small><code>0x000</code></small></td><td align="center" valign="middle"><small><code>ctrl</code></small></td><td align="center" valign="middle"><small>control</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x004</code></small></td><td align="center" valign="middle"><small><code>porten</code></small></td><td align="center" valign="middle"><small>per port enable</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x008</code></small></td><td align="center" valign="middle"><small><code>linkup</code></small></td><td align="center" valign="middle"><small>per port link state, from hardware</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x010</code></small></td><td align="center" valign="middle"><small><code>agetime</code></small></td><td align="center" valign="middle"><small>ageing time of learned entries, in seconds</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x014</code></small></td><td align="center" valign="middle"><small><code>tick</code></small></td><td align="center" valign="middle"><small>clock cycles per second, minus one</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x100</code></small></td><td align="center" valign="middle"><small><code>maclo</code></small></td><td align="center" valign="middle"><small>learned address, low 32 bits, one per table entry</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x104</code></small></td><td align="center" valign="middle"><small><code>machi</code></small></td><td align="center" valign="middle"><small>learned address high 16 bits, port and valid, one per table entry</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x300</code></small></td><td align="center" valign="middle"><small><code>rxcnt</code></small></td><td align="center" valign="middle"><small>frames received per port</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x340</code></small></td><td align="center" valign="middle"><small><code>txcnt</code></small></td><td align="center" valign="middle"><small>frames forwarded per port</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x380</code></small></td><td align="center" valign="middle"><small><code>drops</code></small></td><td align="center" valign="middle"><small>frames per ingress port that missed an egress port because another frame held it</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x3C0</code></small></td><td align="center" valign="middle"><small><code>isol</code></small></td><td align="center" valign="middle"><small>egress ports each ingress port must not forward to</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x0F4</code></small></td><td align="center" valign="middle"><small><code>arch_id</code></small></td><td align="center" valign="middle"><small>architecture identifier</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x0F8</code></small></td><td align="center" valign="middle"><small><code>cap</code></small></td><td align="center" valign="middle"><small>hardware capability mask</small></td></tr>
<tr><td align="center" valign="middle"><small><code>0x0FC</code></small></td><td align="center" valign="middle"><small><code>version</code></small></td><td align="center" valign="middle"><small>IP version</small></td></tr>
</table>
</div>

</details>

<hr>

<h3>Usage</h3>

```console
$ ran lint eswitch
$ ran test eswitch
$ ran export eswitch -f rdl
```

<hr>

<h3>License</h3>

Licensed under [MIT](LICENSE-MIT), [Apache-2.0](LICENSE-APACHE), or [MulanPSL-2.0](LICENSE-MULAN).
