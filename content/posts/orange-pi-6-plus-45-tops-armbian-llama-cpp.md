---
title: "Orange Pi 6 Plus: 45 TOPS I never got, a 56 euro board that runs a 35B model"
date: 2026-12-17
draft: false
description: "A year with the Orange Pi 6 Plus: the NPU that was not for LLMs, a refund plus a customs bill, then Armbian, llama.cpp and a 35B MoE model at 12 tok/s on CPU."
tags:
  - ai
  - homelab
  - arm
  - armbian
  - llama.cpp
  - performance
  - monitoring
  - containers
featuredImage: /images/orange-pi-6-plus-45-tops-armbian-llama-cpp/featured.jpg
---

### Table of Contents

  * The preorder, the refund and the postman
  * Why the 45 TOPS were never going to help
  * Armbian on a board that does not want it
    * Boot from USB, then copy to NVMe
    * The hang at "Loading initial ramdisk"
  * Making it a proper host
  * llama.cpp: where the speed really comes from
    * The 0.41 tok/s trap
    * Eight cores are faster than twelve
    * The memory bandwidth wall
    * Vulkan on Mali: not today
  * The 35B model that beats the 9B
  * Plugging it behind the gateway
  * Conclusion
  * Reflections



Here we are, again with a board that arrived late, wrong, and then twice.

## The preorder, the refund and the postman

More than a year ago I preordered the **Orange Pi 6 Plus**. It looked promising: 45 TOPS declared by Orange Pi itself on the [product page](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-6-Plus.html), and the price was still the pre-shortage one, around 300 euro from AliExpress.

Good, or better, good but not great. With time and more information released, it turned out that the AI accelerator was built for specific models, not for traditional LLM inference. Sad, very sad. And 300 euro are still 300 euro.

The fact is that after 3 months nothing arrived, and in January 2026 I got the refund.

**Exactly the day after**, the postman showed up asking me to pay the import VAT: 56 euro.

Way, way less sad than before, I would say.

So I ended up with a board I had been refunded for, paid 56 euro, and had no real plan for. For a year I played with it, but the platform is really closed, even the OS images were Orange Pi bundles that I never liked.

Last week, with some free time over the weekend, I redid it from scratch with **Armbian** and the new models. The experience was not the worst, actually for 56 euro it is fantastic. This post is what I did and what I measured.

## Why the 45 TOPS were never going to help

The SoC is a **CIX P1**: 12 cores (8 Cortex-A720 and 4 Cortex-A520), a Mali-G720 GPU, an NPU, 32 GB of LPDDR5 shared by everything. The 45 TOPS on the product page is a **combined** figure (CPU+NPU+GPU), with the NPU alone at 28.8 TOPS. And as it turned out, for LLMs that NPU is practically unusable. This is not only my impression, here is what I found:

  * The runtime, `libnoe`, is **closed source**. There is an open [request to CIX to open it and to start a developer SDK program](https://github.com/cixtech/cix-linux-main/issues/21), with no commitment in the thread. The model format (`.cix`) is undocumented, and models go through a vendor compiler (ONNX to `.cix`).
  * In the same issue, the one LLM comment says it is available and usable, "although not good for LLM workload". What people actually report running there is small stuff, like a `bge-small` embedding model at about 51 embeddings per second.
  * In the [Radxa Orion O6 thread](https://github.com/geerlingguy/sbc-reviews/issues/62) (same silicon) someone relays that, according to a CIX NPU developer, running LLMs on the NPU is not currently supported. Secondhand, but consistent with the rest.
  * The [bring-up notes for this very board on Armbian](https://github.com/peppekerstens/opi6plus-armbian) say that no proven llama.cpp NPU path exists and that the AIPU driver is blacklisted by default in the Armbian CIX config. A [review](https://agent-wars.com/news/2026-04-11-orange-pi-6-plus-software-gap) titles it "45 TOPS, 12 Cores, and a Software Problem".

So the 45 TOPS exist on paper, but the stack to use them for a chat model does not, at least not today. The memory is 128-bit LPDDR5, and that is the number that decides everything else.

For a token generator what matters is a different number: **how many bytes per second you can read from RAM**. I will show later that on this board it is about 40 GB/s, and it does not change whatever you compile.

My setup, to be clear:

  * Orange Pi 6 Plus, 32 GB RAM, 457 GB NVMe
  * Armbian 26.11 (Debian 13 trixie), kernel 6.18 `current`
  * llama.cpp and ik_llama.cpp, CPU only
  * collectd + Grafana Alloy for metrics and logs, Bifrost in front as the gateway

## Armbian on a board that does not want it

The board is a community-supported target on armbian.com. The page has no boot, firmware or install notes, so here is what I found.

The images are **bootable disk images, not installers**. I wrote them from the Mac to a 2.5" SATA disk behind a USB bridge:

```bash
diskutil list external
diskutil unmountDisk /dev/disk4
xz -dc Armbian_trixie_current_minimal.img.xz | sudo dd of=/dev/rdisk4 bs=4m status=progress
diskutil eject /dev/disk4
```

Three images tried, one result: only the **Debian 13 minimal** booted (after the fix below). The two Ubuntu 26.04 ones (minimal and GNOME) stopped at the same point. One of the writes also failed halfway with `Device not configured`: a flaky USB hub, rewritten with `bs=1m` and fine.

### The hang at "Loading initial ramdisk"

This is the bit that made me crazy. The screen froze after "Loading initial ramdisk", no network, nothing. The board is headless, so no console to look at.

With `quiet` removed and `earlycon=efifb keep_bootcon` added from the GRUB `e` editor, the last line was:

```text
ARMH0011:00: ttyAMA0 at MMIO 0x40b0000 (irq = 21, base_baud = 0) is a SBSA
```

The shipped command line contains `console=ttyAMA0,115200`. Removing just that parameter let the boot continue. My hypothesis: the kernel writes to that UART and hangs. It is a hypothesis, supported by the fact that the fix works, not something I proved.

I made it permanent in `/etc/default/grub.d/98-armbian.cfg`:

```bash
cp -a /etc/default/grub.d/98-armbian.cfg /etc/default/grub.d/98-armbian.cfg.orig
sed -i 's/console=ttyAMA0,115200 //; s/ quiet splash loglevel=3 plymouth.ignore-serial-consoles/ loglevel=4 rootwait nomodeset/' /etc/default/grub.d/98-armbian.cfg
update-grub
```

I also checked what it was **not**: the initrd has `usb-storage`, `uas`, `sd_mod`, the kernel has the EFI framebuffer and `ARCH_CIX`. Same hang is reported by others on the Armbian forum for the GNOME image, with no fix posted.

![Armbian first boot on the Orange Pi 6 Plus](/images/orange-pi-6-plus-45-tops-armbian-llama-cpp/armbian-first-boot.jpg)

Debian trixie on kernel 6.18, 31 GB of RAM seen, 457 GB NVMe. Boring, which is the best compliment.

### Boot from USB, then copy to NVMe

Once running from USB I copied the system to the internal NVMe. One detail matters: the ESP must be **partition 1 and the root partition 2**, because the GRUB binary on the image looks for `(,gpt2)/boot/grub`.

```bash
parted -s /dev/nvme0n1 mklabel gpt \
  mkpart ARMBI_EFI fat32 4MiB 516MiB set 1 esp on \
  mkpart armbi_root ext4 516MiB 100%
mkfs.vfat -F32 -n ARMBI_EFI /dev/nvme0n1p1
mkfs.ext4 -F -L armbi_root /dev/nvme0n1p2
mount /dev/nvme0n1p2 /mnt/nvroot && mkdir -p /mnt/nvroot/boot/efi
mount /dev/nvme0n1p1 /mnt/nvroot/boot/efi
rsync -aHAX --numeric-ids --exclude="/proc/*" --exclude="/sys/*" --exclude="/dev/*" \
  --exclude="/run/*" --exclude="/tmp/*" --exclude="/mnt/*" / /mnt/nvroot/
```

Then new UUIDs in `/etc/fstab`, bind-mount `dev proc sys run`, and `chroot /mnt/nvroot update-grub` so that `grub.cfg` uses the new root UUID.

## Making it a proper host

A static IP with netplan, a route to my other LAN through the box that does the SNAT for the VPN tunnels, and then monitoring. A small lesson here: when you change the IP of a headless host over SSH, **always arm an automatic revert**. My first attempt came back in DHCP because the confirmation arrived after the timer expired, and I found the host on another address only by comparing the SSH fingerprint.

Monitoring is the usual stack:

{{< mermaid >}}
flowchart LR
    A[collectd :25826 UDP] --> B[(InfluxDB)]
    C[Grafana Alloy] --> D[(Loki :3100)]
    E[exec script, llama-server /health and /metrics] --> A
    B --> F[Grafana]
    D --> F
    G[Bifrost gateway] --> H[llama-server :8081]
{{< /mermaid >}}

The LLM metrics (tokens per second, RSS, process CPU, `/health` latency) come from a small bash script run by the collectd `exec` plugin, reading the llama-server `/metrics` endpoint (start it with `--metrics`). Two bugs worth mentioning, both silly: the Italian locale prints `61,0` with a comma and collectd rejects it (`export LC_ALL=C`), and `ps -p` does not like a trailing comma in the PID list.

![Grafana dashboard for the Orange Pi LLM host](/images/orange-pi-6-plus-45-tops-armbian-llama-cpp/grafana-einstein.jpg)

Summary row, system row, application row and a business row: "does the gateway get answers from this box?". The red bits in the availability tile are me stopping the service for benchmarks.

## llama.cpp: where the speed really comes from

I built llama.cpp twice from the same commit: one with explicit flags `-march=armv9-a+dotprod+sve2+i8mm+bf16`, one with `GGML_NATIVE`, OpenMP and KleidiAI. Both with Vulkan compiled in, because the Mali GPU shares memory with the CPU and I wanted to see with my own numbers if it helps.

### The 0.41 tok/s trap

First measure on a 3B model, `-ngl 0`, so "CPU only", right? Naaaa.

| Configuration | pp64 | tg32 |
|---------------|-----:|-----:|
| 8 threads, only `-ngl 0` | 4.99 | **0.42** |
| 8 threads, **`-dev none`** | 68.24 | **16.00** |

With Vulkan compiled in, the weights stay in RAM but the **matrix operations are still sent to the Vulkan device**, and the Mesa `panvk` driver is very slow. Forty times slower generation, no error, nothing. The fix is `--device none` (`-dev none` in `llama-bench`), and it is in every service unit now.

### Eight cores are faster than twelve

This one surprised me. The CIX P1 has 8 big cores and 4 little ones. With all 12 threads, ggml syncs every thread after each operation, so the slow A520 cores gate every barrier. Pinning to the A720 only (`taskset -c 0,1,6-11`) gave:

| Model | tg, 8 A720 pinned | tg, 12 cores | Loss |
|-------|------------------:|-------------:|-----:|
| Qwen3.5 9B Q4_K_M | 7.27 | 4.86 | 33% |
| Qwen2.5 3B Q5_K_M | 16.54 | 9.55 | 42% |
| Qwen4 35B-A3B IQ2_XXS | 11.28 | 4.71 | 58% |

More threads, slower. In the service unit it is one line: `CPUAffinity=0 1 6 7 8 9 10 11`.

![btop on the board while llama-server generates](/images/orange-pi-6-plus-45-tops-armbian-llama-cpp/featured.jpg)

btop during a run: the eight A720 at 97-99%, the four A520 idle at 2-8%. That is exactly what I want to see.

### The memory bandwidth wall

For a dense model every generated token reads all the weights once, so `file size x tok/s` is roughly the bytes per second read from RAM:

| Model | Size | tg (tok/s) | Implied bandwidth |
|-------|-----:|-----------:|------------------:|
| Qwen2.5 3B Q5_K_M | 2.44 GB | 16.54 | 40.2 GB/s |
| Qwen3.5 9B OBLITERATED Q4_K_M | 5.62 GB | 7.27 | 40.8 GB/s |
| Qwen3.5 9B Heretic Q4_K_M | 5.52 GB | 7.39 | 40.8 GB/s |

Three different models, the same ~40 GB/s. That is the answer to the 45 TOPS question: **generation is bound by memory, not by compute**. No build and no flag moved it more than 5-8%. The two builds confirm it: KleidiAI is 12-23% faster on the prompt (compute-bound) and 4-8% slower on generation. For agent use generation dominates, so I kept the plain armv9 build.

The 40 GB/s is deduced, not measured with a bandwidth tool. Worth saying.

### Vulkan on Mali: not today

`-dev Vulkan0 -ngl 99` ends with `vk::OutOfDeviceMemoryError`, and with small batches (`-b 64 -ub 64`) with `vk::DeviceLostError`. Mesa itself says `panvk` is not a conformant implementation, testing use only. The closed CIX driver exists, but the installer script adds an APT pin with priority 1001, installs a 6.6 kernel and puts it first in GRUB, on a headless host with no console. I read the 784 lines of the script before running anything, and decided not to. Expected gain: zero or negative, given the bandwidth wall. Risk: an unreachable box after the reboot.

If it isn't there, it can't break.

## The 35B model that beats the 9B

Enter the **MoE**. Qwen4-35B-A3B has 35 billion parameters in total but only ~3 billion active per token. In IQ2_XXS it is a 23 GB file that fits in 31 GB of RAM (the Q4_K_M, 38.6 GB, does not, I checked before downloading... well, I started a download by mistake and killed it).

Result: **11.3 tok/s**, faster than the dense 9B at 7.3. Four times the file size, more speed, because the router reads only the experts it needs.

Then I tried `ik_llama.cpp`, the fork with better CPU kernels, on the same model and the same pinned cores:

| Runtime | pp64 | tg64 |
|---------|-----:|-----:|
| llama.cpp | 26.7 | 11.3 |
| ik_llama.cpp | 47.9 | 11.9 |
| **ik_llama.cpp with `-rtr 1`** | **51.9** | **12.9** |

Prompt almost doubled (+94%), generation +14%. `-rtr` repacks the weights in RAM at load time. It runs now with 21.9 GiB of RSS, 8 GiB available and swap at 0.

One gotcha with the fork: turning off the reasoning with the same flag as llama.cpp did **not** work. 0 clean answers out of 12, each costing ~60 tokens of thinking mixed into the text. What worked was `--jinja --reasoning-budget 0`: 12 out of 12, 3-5 tokens per answer.

A test through the gateway, asking for "explain in 12 row what is nftables and how to configure":

![nftables answer from the 35B MoE through the gateway](/images/orange-pi-6-plus-45-tops-armbian-llama-cpp/nftables-answer.jpg)

Correct answer, real config, ~12.8 tok/s. I did get it truncated the first time with `max_tokens 600`: the limit was mine, not the model's.

## Plugging it behind the gateway

A `llama-server` serves one model per port, so a second model means a second provider in Bifrost. I added `einstein-qwen4` pointing to the board on `:8081` with a 600 s timeout (the first request after a pause can reload the weights from NVMe), and ran my end-to-end script: 15 checks, auth, model list, streaming, usage fields, metrics. 15 pass, 0 fail.

The service itself is plain systemd:

```ini
[Service]
ExecStart=/opt/ik_llama.cpp/build/bin/llama-server \
  -m /Storage/models/Qwen4-35B-A3B-Uncensored-AD-IQ2_XXS-00001-of-00002.gguf \
  --device none -t 8 -rtr -c 8192 --parallel 2 \
  --jinja --reasoning-budget 0 \
  --host 0.0.0.0 --port 8081 --metrics
CPUAffinity=0 1 6 7 8 9 10 11
DynamicUser=yes
Restart=always
```

## Conclusion

The 45 TOPS were never the number that mattered for LLM inference on this board. Memory bandwidth is, about 40 GB/s, and it was the same for three different models. Once you know that, the recipe is short: CPU only (`--device none`), only the 8 big cores, and a **MoE model** that reads fewer bytes per token.

For 56 euro and a weekend I have a small box with 32 GB of RAM that serves a 35B model at 12-13 tok/s behind a real gateway, with metrics and logs. Not the 300 euro machine I preordered, not the NPU I was promised, and honestly better than I expected.

## Reflections

What is still missing, honestly:

  * **Not measured**: long contexts, two concurrent requests on the same model, cold-load time, quantized KV cache, speculative decoding.
  * **Stability of the fork**: ik_llama.cpp hung on me in November with a 9B (`GGML_ASSERT(S > 0)`). Not seen here, but I have not done a long run either. A watchdog restarts the unit if `/health` stops answering.
  * **The platform is still closed**: the firmware update path, the UART pinout and whether USB-bridge boot is officially supported are things I did not find documented anywhere.

Also, all the benchmark numbers are `llama-bench` throughput with 64-token prompts: good for comparing configurations, not a promise about your workload.

If you like the gateway side of this story, read [Replacing LiteLLM and Langfuse with Bifrost](/posts/replacing-litellm-and-langfuse-with-bifrost/).
