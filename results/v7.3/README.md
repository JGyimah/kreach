# Findings at v7.3

A kreach run on Linux **v7.3** — the newest release kmax 4.10 can parse — with
`ARCH=x86_64` and `sound/` as the caller subsystem. **Ten findings, 10 of 10
builds spent confirmed**, each by a `vmlinux` link that failed on the predicted
symbol.

These supersede [`../`](..), which holds the same set at v6.17. Quote these if
you are sending a patch: a maintainer applies to something near the tip, not to
a release two cycles back.

| caller option | provider | symbol | witness | settings | link | `Fixes:` |
|---|---|---|---|---|---|---|
| `CONFIG_SND_SOC_FSL_XCVR` | `CONFIG_GENERIC_BITREVERSE` | `byte_rev_table` | [`644371d1b007.config`](witness/644371d1b007.config) | 1078 | 388 s | `28564486866f` |
| `CONFIG_SND_SOC_INTEL_KEEMBAY` | `CONFIG_GENERIC_BITREVERSE` | `byte_rev_table` | [`ba025badfe60.config`](witness/ba025badfe60.config) | 696 | 357 s | `c5477e966728` |
| `CONFIG_SND_SOC_FSL_AUD2HTX` | `CONFIG_REGMAP_MMIO` | `__devm_regmap_init_mmio_clk` | [`6d3bbbf14c84.config`](witness/6d3bbbf14c84.config) | 700 | 355 s | `8a24c834c053` |
| `CONFIG_SND_SOC_FSL_LPC3XXX` | `CONFIG_REGMAP_MMIO` | `__devm_regmap_init_mmio_clk` | [`277a3340a839.config`](witness/277a3340a839.config) | 505 | 168 s | `0959de657a10` |
| `CONFIG_SND_SOC_ROCKCHIP_I2S` | `CONFIG_REGMAP_MMIO` | `__devm_regmap_init_mmio_clk` | [`3c5ec3ae665b.config`](witness/3c5ec3ae665b.config) | 841 | 464 s | `4495c89fcf26` |
| `CONFIG_SND_SOC_ROCKCHIP_I2S_TDM` | `CONFIG_REGMAP_MMIO` | `__devm_regmap_init_mmio_clk` | [`2b48cf8a3dbd.config`](witness/2b48cf8a3dbd.config) | 506 | 180 s | `081068fd6414` |
| `CONFIG_SND_SOC_ROCKCHIP_PDM` | `CONFIG_REGMAP_MMIO` | `__devm_regmap_init_mmio_clk` | [`ad2f3dd9f157.config`](witness/ad2f3dd9f157.config) | 828 | 478 s | `fc05a5b22253` |
| `CONFIG_SND_SOC_ROCKCHIP_SAI` | `CONFIG_REGMAP_MMIO` | `__devm_regmap_init_mmio_clk` | [`69d816711f7b.config`](witness/69d816711f7b.config) | 511 | 181 s | `cc78d1eaabad` |
| `CONFIG_SND_SOC_ROCKCHIP_SPDIF` | `CONFIG_REGMAP_MMIO` | `__devm_regmap_init_mmio_clk` | [`ab3a8b918f35.config`](witness/ab3a8b918f35.config) | 842 | 519 s | `f874b80e1571` |
| `CONFIG_SND_SUN50I_DMIC` | `CONFIG_REGMAP_MMIO` | `__devm_regmap_init_mmio_clk` | [`706acba2ec1c.config`](witness/706acba2ec1c.config) | 512 | 160 s | `9fc2c8ed923d` |

One of the eleven findings from v6.17 is **not** here.
`CONFIG_SND_SOC_IDT821034` no longer reproduces: its Kconfig stanza is still
missing the `select`, so reading the source says the bug is live, but the
caller no longer emits the reference and the link cannot fail on it. Reading a
declaration tells you whether anyone fixed the rule; only compiling the caller
tells you whether the call is still there.

## Upstream

**Ten of the eleven are applied**, each on its first posting and without
objection. Five went to `broonie/sound.git for-7.4` on 2026-11-04, four to
`for-7.5` on 2026-11-08, and `kmb_platform` on 2026-11-16 after sitting nine
days while the rest of its batch landed:

| patch | branch | commit |
|---|---|---|
| `ASoC: rockchip_i2s: select REGMAP_MMIO` | for-7.4 | [`1c57404bf9ba`](https://git.kernel.org/broonie/sound/c/1c57404bf9ba) |
| `ASoC: rockchip_i2s_tdm: select REGMAP_MMIO` | for-7.4 | [`b8284f2b73f8`](https://git.kernel.org/broonie/sound/c/b8284f2b73f8) |
| `ASoC: rockchip_pdm: select REGMAP_MMIO` | for-7.4 | [`420c7918a61b`](https://git.kernel.org/broonie/sound/c/420c7918a61b) |
| `ASoC: rockchip_sai: select REGMAP_MMIO` | for-7.4 | [`829904994e7a`](https://git.kernel.org/broonie/sound/c/829904994e7a) |
| `ASoC: rockchip_spdif: select REGMAP_MMIO` | for-7.4 | [`67a7e2073909`](https://git.kernel.org/broonie/sound/c/67a7e2073909) |
| `ASoC: sunxi: sun50i-dmic: select REGMAP_MMIO` | for-7.5 | [`4267121a564e`](https://git.kernel.org/broonie/sound/c/4267121a564e) |
| `ASoC: fsl_aud2htx: select missing dependencies` | for-7.5 | [`c29a99ab4b11`](https://git.kernel.org/broonie/sound/c/c29a99ab4b11) |
| `ASoC: fsl: lpc3xxx-i2s: select REGMAP_MMIO` | for-7.5 | [`b5c35242c515`](https://git.kernel.org/broonie/sound/c/b5c35242c515) |
| `ASoC: fsl_xcvr: select BITREVERSE` | for-7.5 | [`99c9016f6bbd`](https://git.kernel.org/broonie/sound/c/99c9016f6bbd) |
| `ASoC: Intel: kmb_platform: select BITREVERSE` | for-7.5 | [`098ca46ed476`](https://git.kernel.org/broonie/sound/c/098ca46ed476) |

The fsl three were taken as a series through the merge
[`dc20f3ab498d`](https://git.kernel.org/broonie/sound/c/dc20f3ab498d), whose
message quotes the cover letter — so the sentence promising that "the
reproducer configuration for each finding is published with it under
results/" is now in the kernel's own history, not just in list mail. That
directory has to stay where it is.

Every message was applied verbatim, with only a `Link:` trailer and the
maintainer's `Signed-off-by:` added. **Every `sound/` finding in this set is
now fixed upstream.** The one patch still outstanding is the drm/xe one,
which goes through a different tree. They go to Linus in the next merge
window unless a problem is found.

Three things the acceptance settles, all of which were open questions when the
patches were written. `select` rather than `depends on` drew no comment, so the
caveat every record carries — that the specification's preferred fix cannot be
applied to a promptless provider — is the right call in practice as well as in
principle. The commit message shape was taken as-is. And the `Found with
kreach` credit line cost nothing, which is worth knowing for anyone weighing
whether to name a tool.

## The fix to send

`select <PROVIDER>` in the caller's Kconfig stanza, which is what each
finding's `fix` field says, with a `caveat` giving the reason: neither
provider has a Kconfig prompt, so a `depends on` would be inert and would
leave the driver unselectable. The spec rules `select` out; these ten
acceptances are part of why that rule is now narrowed to providers the user
can actually set.

**That fix is verified, not just reasoned.** With the select added, all ten
witnesses link — 98 s to 336 s each — and with all ten applied at once
`allnoconfig`, `defconfig`, `allmodconfig` and `allyesconfig` come back
Kconfig-clean. See [`fix-verification.json`](fix-verification.json), produced
by [tools/verify_fix.py](../../tools/verify_fix.py). The one check still
outstanding is an `allmodconfig` `vmlinux` link, which needs about 20 GB of
object tree and does not fit on the machine these were found on.

All eleven patches were sent; they are archived on
[lore.kernel.org](https://lore.kernel.org/all/?q=f%3Ajude.gyimah87%40gmail.com)
rather than kept in this repository.

For the two `byte_rev_table` findings, send **`select BITREVERSE`**, not
`select GENERIC_BITREVERSE`. v7.3 gates `bitrev.o` on the latter, which is why
it appears as the provider, but `BITREVERSE` is the symbol a driver selects:

```
config BITREVERSE
        tristate
        select GENERIC_BITREVERSE if !HAVE_ARCH_BITREVERSE
```

That does the right thing on the architectures with a native implementation,
where no `bitrev.o` is needed at all: arm64 and mips select
`HAVE_ARCH_BITREVERSE` whenever `BITREVERSE` is on, and riscv, loongarch and
arm select it under a further CPU or ISA condition.

## Two things to know before sending one

**`SND_SOC_FSL_AUD2HTX`'s witness fails on a second symbol as well.** Its link
log also carries `undefined reference to 'devm_snd_dmaengine_pcm_register'`,
which kreach does not report and cannot: that symbol lives inside
`#ifdef CONFIG_SND_SOC_GENERIC_DMAENGINE_PCM` in `sound/soc/soc-devres.c`,
while the object holding it, `soc-devres.o`, is unconditionally part of
`snd-soc-core`. Object-level presence conditions say the provider is built
in; the symbol inside it is not. The reported finding stands and the witness
reproduces, but this one configuration needs both fixes to link, so do not
quote it as a one-line fix. The other nine fail on the predicted symbol
alone.

**Three of the quoted link errors carry an absolute path** --
`/home/ubuntu/src/linux/sound/...` for `FSL_LPC3XXX`, `ROCKCHIP_I2S_TDM` and
`ROCKCHIP_SAI`. That is what `ld` printed, not something kreach added, but
trim it to a tree-relative path before it goes in a commit message.

## Reproducing one

```bash
cp results/v7.3/witness/644371d1b007.config <builddir>/.config
make O=<builddir> olddefconfig
make O=<builddir> -j$(nproc) vmlinux
```

Each witness is minimised and produced by the kernel's own Kconfig, so an
unmodified `make` reproduces the failure. The `settings` column is how many
options each one enables — worth a glance before you start, since the largest
needs appreciably more memory and disk than the smallest.

Every path in `findings.txt` resolves inside this directory: `kreach s7
--publish` copies each finding's witness and link log in and rewrites the
record to match. A log starts with the `make olddefconfig` that produced the
configuration and ends with the failing link, so the `undefined reference`
quoted in the report can be read in context rather than taken on trust.

## Files

| | |
|---|---|
| `findings.txt` | the report, one section per caller option, with a commit-message block |
| `findings.jsonl` | one record per finding, for scripts |
| `summary.json` | counts by case and fix pattern, plus per-stage timings |
| `table.md` | the table above, regenerable |
| `witness/` | the minimised `.config` for each finding |
| `build/` | the `vmlinux` link log for each finding, one file per witness |
