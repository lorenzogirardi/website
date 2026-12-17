---
title: "Orange Pi 6 Plus: 45 TOPS I never got, a 56 euro board that runs a 35B model"
date: 2026-12-17
draft: false
description: "Orange Pi 6 Plus (CIX P1) LLM benchmarks: why the 45 TOPS NPU is unusable, Armbian install, llama.cpp and ik_llama.cpp on CPU, Qwen 35B MoE at 12 tok/s."
tags:
  - orange pi 6 plus
  - orange pi
  - cix p1
  - armbian
  - llama.cpp
  - ik_llama.cpp
  - llm
  - local llm
  - npu
  - qwen
  - moe
  - sbc
  - arm
  - homelab
  - self-hosted
  - benchmark
  - ai
  - monitoring
featuredImage: /images/orange-pi-6-plus-45-tops-armbian-llama-cpp/featured.jpg
---

### Table of Contents

  * The preorder, the refund and the postman
  * Why the 45 TOPS were never going to help
  * Armbian on a board that does not want it
    * Boot from USB, then copy to NVMe
    * The hang at "Loading initial ramdisk"
  * Making it a proper host
  * The benchmarks: four models, 64 configurations
    * The models
    * The method
    * The 0.41 tok/s trap
    * The results, model by model
    * Eight cores are faster than twelve
    * The two builds and flash attention
    * The memory bandwidth wall
    * Vulkan on Mali: not today
    * Before and after: the old install
  * The 35B model that beats the 9B
    * ik_llama.cpp
    * Tests on the real service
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

## The benchmarks: four models, 64 configurations

I built llama.cpp twice from the same commit (`bbad387`): one with explicit flags `-march=armv9-a+dotprod+sve2+i8mm+bf16` (`build`), one with `GGML_NATIVE`, OpenMP and KleidiAI (`build-kleidiai`). Both with Vulkan compiled in, because the Mali GPU shares memory with the CPU and I wanted to see with my own numbers if it helps.

### The models

| Model | File | Size | Why it is here |
|-------|------|-----:|----------------|
| Qwen2.5 3B Instruct Q5_K_M | `qwen2.5-3b-instruct-q5_k_m.gguf` | 2.43 GB | small and classic architecture, good to separate runtime problems from model problems |
| Qwen3.5 9B OBLITERATED Q4_K_M | `mradermacher/...-GGUF` | 5.62 GB | uncensored 9B, the one I was already running |
| Qwen3.5 9B Ultra-Uncensored-Heretic Q4_K_M | `llmfan46/...-GGUF` | 5.52 GB | second 9B candidate, same architecture |
| Qwen4 35B-A3B Uncensored IQ2_XXS | `AtomicChat/...-GGUF`, 2 shards | 23.13 GB | MoE, ~3B active parameters per token |

### The method

`llama-bench` on the pure CPU (`-dev none`), `-p 64 -n 64 -r 3`, **service stopped** during the runs. For each model I varied:

  * build: `build` or `build-kleidiai`
  * threads: 4, 6, 8 pinned on the A720 cores (`taskset -c 0,1,6-11`), and 12 not pinned
  * flash attention: off or on

That is 16 runs per model, 64 configurations in total, 192 repetitions per test type. With pinned threads the standard deviation is 0.2-0.4% (median), up to 6% with 12 unpinned threads, because the OS moves threads between cores.

A first campaign was done with a download running in the background, and it gave 5.9 tok/s on the 9B instead of 7.3. Redone with the service stopped. Lesson: do not benchmark while something else is hitting the disk and the network.

### The 0.41 tok/s trap

First measure on the 3B, `-ngl 0`, so "CPU only", right? Naaaa.

| Configuration | pp64 | tg32 |
|---------------|-----:|-----:|
| 8 threads, only `-ngl 0` | 4.99 | **0.42** |
| 8 threads, **`-dev none`** | 68.24 | **16.00** |

With Vulkan compiled in, the weights stay in RAM but the **matrix operations are still sent to the Vulkan device**, and the Mesa `panvk` driver is very slow. Forty times slower generation, no error, nothing. The fix is `--device none` (`-dev none` in `llama-bench`), and it is in every service unit now.

### The results, model by model

Columns: generation (tok/s) with flash attention off and on, and prompt processing (pp64, tok/s) with flash attention on. In bold the best generation.

**Qwen2.5 3B Q5_K_M**

| Build | Threads | tg fa=0 | tg fa=1 | pp64 |
|-------|--------:|--------:|--------:|-----:|
| build | 4 | 11.12 | 11.62 | 38.0 |
| build | 6 | 14.55 | 15.21 | 46.5 |
| build | 8 | 16.00 | **16.54** | 61.6 |
| build | 12 (not pinned) | 9.42 | 9.55 | 35.8 |
| kleidiai | 4 | 11.29 | 11.81 | 43.0 |
| kleidiai | 6 | 13.96 | 14.62 | 51.8 |
| kleidiai | 8 | 15.16 | 15.86 | 68.8 |
| kleidiai | 12 (not pinned) | 9.85 | 10.95 | 39.2 |

**Qwen3.5 9B OBLITERATED Q4_K_M**

| Build | Threads | tg fa=0 | tg fa=1 | pp64 |
|-------|--------:|--------:|--------:|-----:|
| build | 4 | 6.48 | 6.55 | 19.1 |
| build | 6 | 7.20 | 7.26 | 25.0 |
| build | 8 | 7.23 | **7.27** | 31.9 |
| build | 12 (not pinned) | 4.79 | 4.86 | 19.3 |
| kleidiai | 4 | 6.66 | 6.73 | 22.9 |
| kleidiai | 6 | 6.76 | 6.83 | 29.7 |
| kleidiai | 8 | 6.68 | 6.72 | 37.4 |
| kleidiai | 12 (not pinned) | 5.24 | 5.22 | 21.5 |

**Qwen3.5 9B Ultra-Uncensored-Heretic Q4_K_M**

| Build | Threads | tg fa=0 | tg fa=1 | pp64 |
|-------|--------:|--------:|--------:|-----:|
| build | 4 | 6.69 | 6.76 | 19.4 |
| build | 6 | 7.34 | 7.38 | 25.4 |
| build | 8 | 7.22 | **7.39** | 32.5 |
| build | 12 (not pinned) | 4.88 | 4.96 | 19.7 |
| kleidiai | 4 | 6.84 | 6.91 | 22.0 |
| kleidiai | 6 | 6.97 | 7.02 | 28.7 |
| kleidiai | 8 | 6.89 | 6.92 | 36.9 |
| kleidiai | 12 (not pinned) | 5.08 | 5.11 | 21.4 |

**Qwen4 35B-A3B Uncensored IQ2_XXS**

| Build | Threads | tg fa=0 | tg fa=1 | pp64 |
|-------|--------:|--------:|--------:|-----:|
| build | 4 | 7.97 | 8.08 | 15.2 |
| build | 6 | 10.04 | 10.18 | 21.1 |
| build | 8 | 11.04 | **11.28** | 26.5 |
| build | 12 (not pinned) | 4.62 | 4.71 | 14.6 |
| kleidiai | 4 | 8.43 | 8.54 | 18.3 |
| kleidiai | 6 | 9.61 | 9.72 | 25.7 |
| kleidiai | 8 | 10.27 | 10.33 | 32.7 |
| kleidiai | 12 (not pinned) | 4.89 | 5.13 | 15.8 |

The winner is the same for all four: **`build`, 8 threads on the A720, `--device none`**. The two 9B are a tie (7.27 against 7.39 tok/s, +1.7% for Heretic, no practical effect).

### Eight cores are faster than twelve

This one surprised me. The CIX P1 has 8 big cores and 4 little ones. With all 12 threads, ggml syncs every thread after each operation, so the slow A520 cores gate every barrier. Cost of using all the cores instead of the 8 pinned A720 (`build`, flash attention on):

| Model | tg, 8 A720 | tg, 12 cores | Loss tg | Loss pp |
|-------|-----------:|-------------:|--------:|--------:|
| Qwen3.5 9B OBLITERATED | 7.27 | 4.86 | 33% | 40% |
| Qwen3.5 9B Heretic | 7.39 | 4.96 | 33% | 39% |
| Qwen2.5 3B | 16.54 | 9.55 | 42% | 42% |
| Qwen4 35B-A3B | 11.28 | 4.71 | **58%** | 45% |

More threads, slower. In the service unit it is one line: `CPUAffinity=0 1 6 7 8 9 10 11`.

![btop on the board while llama-server generates](/images/orange-pi-6-plus-45-tops-armbian-llama-cpp/featured.jpg)

btop during a run: the eight A720 at 97-99%, the four A520 idle at 2-8%. That is exactly what I want to see.

The prompt scales with the cores (it is compute-bound), generation saturates already at 6 threads (it is memory-bound): on the 9B going from 6 to 8 threads gains +28% on the prompt and nothing on generation. I keep 8 for the prompt.

### The two builds and flash attention

| Model | `build` pp / tg | `build-kleidiai` pp / tg | Delta pp | Delta tg |
|-------|----------------:|-------------------------:|---------:|---------:|
| 9B OBLITERATED | 31.9 / 7.27 | 37.4 / 6.72 | +17% | -7% |
| 9B Heretic | 32.5 / 7.39 | 36.9 / 6.92 | +13% | -6% |
| 3B | 61.6 / 16.54 | 68.8 / 15.86 | +12% | -4% |
| Qwen4 35B-A3B | 26.5 / 11.28 | 32.7 / 10.33 | +23% | -8% |

KleidiAI wins on the prompt (+12 to +23%) and loses on generation (-4 to -8%). For agent use generation dominates, so I kept the plain armv9 build.

Flash attention is worth +0.5 to +3.4% in generation on `build`, close to the noise (3B: 16.54 ± 0.49 against 16.00 ± 0.09), and I measured it only at a 64-token context. I did not force it in the service.

### The memory bandwidth wall

For a dense model every generated token reads all the weights once, so `file size x tok/s` is roughly the bytes per second read from RAM:

| Model | Size | tg (tok/s) | Implied bandwidth |
|-------|-----:|-----------:|------------------:|
| Qwen2.5 3B Q5_K_M | 2.43 GB | 16.54 | 40.2 GB/s |
| Qwen3.5 9B OBLITERATED Q4_K_M | 5.62 GB | 7.27 | 40.8 GB/s |
| Qwen3.5 9B Heretic Q4_K_M | 5.52 GB | 7.39 | 40.8 GB/s |

Three different models, the same ~40 GB/s. That is the answer to the 45 TOPS question: **generation is bound by memory, not by compute**. No build and no flag moved it more than 5-8%.

The 40 GB/s is deduced, not measured with a bandwidth tool. Worth saying.

For the Qwen4 the same math gives 261 GB/s, physically impossible on this memory. Obviously a MoE does not read the whole file for each token, only the experts chosen by the router plus the shared tensors.

### Vulkan on Mali: not today

On the old Ubuntu install I had already measured Vulkan on a 9B-class model at 2.0 tok/s of prompt against 22.7 for the CPU. On the new one:

| Test | Result |
|------|--------|
| 3B, `-ngl 99`, Vulkan `panvk` | crash `vk::OutOfDeviceMemoryError` |
| Qwen4, `-ngl 99 -b 64 -ub 64` | crash `vk::OutOfDeviceMemoryError` |
| Qwen4, `-ngl 8 -b 64 -ub 64` | crash `vk::DeviceLostError` |

Mesa itself says `panvk` is not a conformant implementation, testing use only. The closed CIX driver exists, but the installer script adds an APT pin with priority 1001, installs a 6.6 kernel and puts it first in GRUB, on a headless host with no console. I read the 784 lines of the script before running anything, and decided not to. Expected gain: zero or negative, given the bandwidth wall. Risk: an unreachable box after the reboot.

If it isn't there, it can't break.

### Before and after: the old install

For reference, the numbers I had on the previous Ubuntu 24.04 install (kernel 6.6.89-cix). Not comparable one to one: different system, models and quantizations.

| Date | Model / runtime | pp | tg |
|------|-----------------|---:|---:|
| 2026-09-01 | Qwen3.5 9B, ik_llama.cpp | 22.0 | 6.7 |
| 2026-09-01 | Qwen3.5 4B, ik_llama.cpp | 38.3 | 12.6 |
| 2026-11-16 | Qwen3.5 9B, llama.cpp | 29.43 | 7.06 |
| 2026-11-16 | Qwen3.5 9B, ik_llama.cpp | 30.25 | 6.77 |
| 2026-11-16 | Defiant Fable 9B, llama.cpp | 28.06 | 3.21 |

Armbian with the 6.18 kernel gives 7.27 on the same 9B class: in line, with no regression. And the Defiant Fable, an uncensored 9B with the output tensor at 16 bit, was dropped in November because it was slower.

## The 35B model that beats the 9B

Enter the **MoE**. Qwen4-35B-A3B has 35 billion parameters in total but only ~3 billion active per token. In IQ2_XXS it is a 23 GB file that fits in 31 GB of RAM. The Q4_K_M (38.6 GB) does not fit, I checked before downloading... well, I started the download by mistake and killed it. The other quantizations in the repo: IQ2_XS 24.2 GB, IQ3_S 31.1 GB (too tight), IQ4_XS 35.4 GB.

Result: **11.3 tok/s**, faster than the dense 9B at 7.3. Four times the file size, 55% more generation speed, because the router reads only the experts it needs. A curiosity: `llama-bench` counts 56.4 billion parameters and 3.28 bits per weight, not the 35B and 2.06 bpw of the label. I did not investigate.

What it means in practice, for a 1000-token prompt and a 200-token answer (`llama-bench` numbers, no server overhead):

| Model | 200 tokens generated | 1000 tokens of prompt | Total |
|-------|---------------------:|----------------------:|------:|
| Qwen2.5 3B | 12.1 s | 16.2 s | 28.3 s |
| 9B OBLITERATED | 27.5 s | 31.3 s | 58.9 s |
| 9B Heretic | 27.1 s | 30.8 s | 57.8 s |
| Qwen4 35B-A3B | 17.7 s | 37.7 s | 55.5 s |

For long answers the Qwen4 is faster, for long prompts with short answers the 9B is slightly ahead.

### ik_llama.cpp

Then I tried `ik_llama.cpp`, the fork with better CPU kernels, on the same model and the same pinned cores:

| Runtime and options | pp64 | tg64 |
|---------------------|-----:|-----:|
| llama.cpp (control) | 26.72 | 11.33 |
| ik_llama.cpp, `-t 8` | 47.90 | 11.89 |
| **ik_llama.cpp, `-t 8 -rtr 1`** | **51.87** | **12.91** |
| ik_llama.cpp, `-t 8 -fmoe 0` | 47.83 | 11.86 |
| ik_llama.cpp, `-t 6` | 37.16 | 10.49 |
| ik_llama.cpp, 12 threads not pinned | 16.95 | 5.46 |

Prompt almost doubled (+94%), generation +14%, and the A520 effect shows up again (-65% prompt, -54% generation with 12 threads). `-rtr` repacks the weights in RAM at load time. It runs now with 21.9 GiB of RSS, 8 GiB available and swap at 0.

One gotcha with the fork: turning off the reasoning with the same flag as llama.cpp did **not** work. Six requests per case, two prompts (`pong` and `17*23`):

| Server configuration | Clean answers | Average tokens per answer |
|----------------------|--------------:|--------------------------:|
| llama.cpp, `--chat-template-kwargs {"enable_thinking":false}` | 12 / 12 | 2-4 |
| ik_llama.cpp, `--reasoning off` | 0 / 12 | 58-66 |
| ik_llama.cpp, `--reasoning off` + per-request kwargs | 0 / 12 | 61-68 |
| ik_llama.cpp, `--jinja --reasoning-budget 0` | **12 / 12** | **3-5** |

Without the right flag every answer costs about 20 times the tokens, with the thinking mixed into the text.

### Tests on the real service

| Test | Result |
|------|--------|
| 9B, a short request | 6.04-7.24 tok/s depending on background load |
| Qwen4, `17*23` | correct, 10.22 tok/s (llama.cpp) |
| Qwen4 through the gateway, 200 tokens | 19.5 s total, about 10.3 tok/s |
| Both models loaded together | RAM used 8.6 GB, cache 23.4 GB, swap 0, the 9B at 7.24 tok/s |
| Streaming (SSE) through the gateway | chunks arrive fine |
| 31-token prompt through the gateway | `cached_tokens` 13: prefix cache works |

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
