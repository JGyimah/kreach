# Findings at v7.3, arm64

A kreach run on Linux **v7.3**, `ARCH=arm64` (cross-compiled, gcc 13.3), with
`sound/` as the caller subsystem. **Fourteen findings**, each confirmed by a
`vmlinux` link that failed on the predicted symbol.

**Six of the fourteen the x86_64 sweep did not confirm** — but not because
x86_64 cannot reach them. See [New on arm64](#new-on-arm64) for what actually
separates the two runs; the short version is that x86_64 can only reach these
drivers through `COMPILE_TEST`, and those configurations are too degenerate to
trigger the bug.

| | |
|---|---|
| satisfiable queries | 38 of 8,062 |
| settled by the reference pre-check, no build spent | 14 |
| builds spent | 24 |
| **confirmed** | **14** |
| rejected: the build linked cleanly | 10 |
| precision over builds spent | 14/24 = 0.58 |

## New on arm64

These six are the ones the x86_64 sweep did not confirm — and not for want
of reach. The Amlogic menu has a `COMPILE_TEST && COMMON_CLK` escape, so
that run raised all four meson pairs and built all four, confirming none;
its `COMPILE_TEST` witnesses do not exercise the calls that fail here.
`SND_AW2` and `SND_SOC_SOF` were satisfiable there too and simply never
built, that sweep having spent 17 builds on 55 satisfiable queries.

| caller | provider | symbol |
|---|---|---|
| `SND_MESON_AIU` | `REGMAP_MMIO` | `__devm_regmap_init_mmio_clk` |
| `SND_MESON_AXG_PDM` | `REGMAP_MMIO` | `__devm_regmap_init_mmio_clk` |
| `SND_MESON_AXG_SPDIFIN` | `REGMAP_MMIO` | `__devm_regmap_init_mmio_clk` |
| `SND_MESON_AXG_SPDIFOUT` | `REGMAP_MMIO` | `__devm_regmap_init_mmio_clk` |
| `SND_AW2` | `SND_PCM` | `snd_pcm_new` |
| `SND_SOC_SOF` | `SND_INTEL_DSP_CONFIG` | `intel_nhlt_get_endpoint_blob` |

## The one finding of a different shape

Thirteen of the fourteen are a missing `select`. `SND_SOC_SOF` →
`SND_INTEL_DSP_CONFIG` on `intel_nhlt_get_endpoint_blob` is not: the guard
at `sound/soc/sof/ipc4-topology.c:1793` tests `SND_INTEL_NHLT`, a `bool`,
while the code is shipped by `SND_INTEL_DSP_CONFIG`, a tristate, so it
cannot tell built-in from modular. There is no `select` to add, which is why
this one was reported to the SOF maintainers on 2026-11-07 rather than
patched. Reproducer:
[`witness/031032ef6141.config`](witness/031032ef6141.config); link log:
[`build/031032ef6141.log`](build/031032ef6141.log).

None of the three remedies that report proposed survived review. A patch for
the first was sent on 2026-11-25 and rejected, and the other two were
measured afterwards and do not work either. What fixed it was making the
provider selectable — `SND_INTEL_NHLT` given its own tristate and module, so
a caller can select it — applied as
[`9cef9067672e`](https://git.kernel.org/pub/scm/linux/kernel/git/tiwai/sound.git/commit/?id=9cef9067672e1bdd71b397264d03515ffed099f7)
on 2026-12-03.

## Upstream

**All fourteen are fixed upstream.** The four Amlogic drivers went
in from this run, on the second posting — the first was respun because patch
2/4's description referred to "these three" with nothing naming three, a
sentence that predated the `aiu` finding and whose antecedent was only in the
cover letter, which `git am` drops:

| patch | commit |
|---|---|
| `ASoC: meson: aiu: select REGMAP_MMIO` | [`cc2f13940cee`](https://git.kernel.org/broonie/sound/c/cc2f13940cee) |
| `ASoC: meson: axg-pdm: select REGMAP_MMIO` | [`12d753e6ca1d`](https://git.kernel.org/broonie/sound/c/12d753e6ca1d) |
| `ASoC: meson: axg-spdifin: select REGMAP_MMIO` | [`4603b51f1dad`](https://git.kernel.org/broonie/sound/c/4603b51f1dad) |
| `ASoC: meson: axg-spdifout: select REGMAP_MMIO` | [`10ac156211d2`](https://git.kernel.org/broonie/sound/c/10ac156211d2) |

All four carry `Reviewed-by:` from Jerome Brunet and Valerio Setti. The `aiu`
one is the finding S6 had discarded as `skipped_reference_not_emitted`,
recovered only when the reference check was taught to look at every object an
option gates — see
[The gx-formatter case](#the-one-finding-of-a-different-shape) below for the
mechanism and `kreach/s6_confirm.py` for the fix.

The other eight are the ones that reproduce on x86_64 too, and their fixes
landed from that run: five Rockchip drivers in `for-7.4` and
`fsl_aud2htx`, `fsl: lpc3xxx-i2s` and `sunxi: sun50i-dmic` in `for-7.5`.
They are listed with their commits in
[../v7.3/README.md](../v7.3/README.md).

`SND_AW2` was applied by Takashi Iwai through `tiwai/sound.git` rather than
ASoC, as [`bca568589ad1`](https://git.kernel.org/broonie/sound/c/bca568589ad1),
and has since merged forward into `for-7.5` with the rest.
Takashi Iwai asked on applying it why build tests had not caught it for so
long, which the four stock configurations answer between them: `defconfig`
leaves the driver out, `allmodconfig` makes it a module as well, and
`allyesconfig` builds the provider in. Only `randconfig` can express the
pair, and 110 stanzas in 44 Kconfig files select `SND_PCM` — any one of them
at `y` pins the provider and hides every caller that does not select it. The
provider being selected by almost everything is what protected the bug.

`SND_SOC_SOF` took longest and is described below; its fix landed on
2026-12-03, which closes this set.

## Confirmed on both architectures

Eight findings reproduce here as well as on x86_64, including all five
Rockchip drivers already applied to `broonie/sound.git for-7.4`:

`SND_SOC_ROCKCHIP_I2S`, `SND_SOC_ROCKCHIP_I2S_TDM`, `SND_SOC_ROCKCHIP_PDM`,
`SND_SOC_ROCKCHIP_SAI`, `SND_SOC_ROCKCHIP_SPDIF`, `SND_SOC_FSL_AUD2HTX`,
`SND_SOC_FSL_LPC3XXX`, `SND_SUN50I_DMIC`.

That is worth more than a duplicate count. On x86_64 those drivers only
compile because `COMPILE_TEST` pulls them into a build they were not written
for, which a maintainer could fairly dismiss as artificial. Here they are
built for the architecture they target, and the link fails anyway.

## Not found here

`SND_SOC_FSL_XCVR` and `SND_SOC_INTEL_KEEMBAY`, both `byte_rev_table` cases.
arm64 selects `HAVE_ARCH_BITREVERSE`, so `GENERIC_BITREVERSE` does not gate
`bitrev.o` there and the y/m pair does not arise — which is the same
architecture-native-implementation argument the fix for those two rests on.
Checked, not assumed.

## The model travelled

Before trusting any of this, the S1 acceptance test was run for the new
architecture: **4 of 8 randconfigs satisfy K**, identical to the x86_64
baseline. The encoding and the six repairs are not x86-specific. Direction 2
is unchanged at 0 of 7, drifting 65 to 279 symbols — the same conditional-
default gap, no new arm64-specific problem.

Of the symbols that drift, `ACPI_LEGACY_TABLES_LOOKUP`,
`ARCH_MIGHT_HAVE_ACPI_PDC` and a run of `ARMADA_*_CLK` recur. All are
promptless and computed by Kconfig, which is the class tristate-valued
default evaluation would fix, so arm64 supplies more evidence for that work
rather than complicating it.

One recall caveat specific to cross-building: R4 probes toolchain-dependent
symbols against the host and found **100 unavailable** here against 14 on
x86_64. Those are pinned off, so some arm64 code is not considered reachable.
That costs recall, not precision.

## The fix is verified, not just reasoned

With the `select` added, **thirteen of the fourteen witnesses link** — 111 s
to 269 s each — and with all thirteen applied at once `allnoconfig`,
`defconfig`, `allmodconfig` and `allyesconfig` come back Kconfig-clean. The
fourteenth, `SND_SOC_SOF`, was not attempted: it has no mechanical `select`
to add, for the reason set out in
[The one finding of a different shape](#the-one-finding-of-a-different-shape).
See
[`fix-verification.json`](fix-verification.json), produced by
[tools/verify_fix.py](../../tools/verify_fix.py).

The one check still outstanding is the same one as on x86_64: an
`allmodconfig` `vmlinux` link, which wants about 20 GB of object tree
against the 4.8 GB free here.

## Files

| | |
|---|---|
| `findings.txt` | the report, one section per caller option |
| `fix-verification.json` | each fix applied and rebuilt, plus the stock-config regression |
| `findings.jsonl` | one record per finding, for scripts |
| `summary.json` | counts by case and fix pattern, plus per-stage timings |
| `table.md` | the findings as a table, regenerable |
| `witness/` | the minimised `.config` for each finding |
| `build/` | the `vmlinux` link log for each finding |
