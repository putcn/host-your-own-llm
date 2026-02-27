# host-your-own-llm

## 1. What I Archived

I used 2 gaming PCs to build my own LLM host at home. TPS rates are around 40 running Qwen3.5 35B fp8. It powers my Claude Code and OpenClaw running 24x7. Here is my COT along the path.

## 2. Do You Need to Host Your Own LLM?

If you do not fall into the following case, just don't:

- I just want to try it out by myself.
- I have huge need for cheap tokens. (Running tasks 24x7)
- I have some spare hardware.

My situation checks above all. So I decided to go for it.

But if not, major model provider's mid-tier subscription plan is good enough for daily use. I do not recommend "Pay as You Go", it's usually more expensive with higher SLA, but I do not think most individual users need that kind of SLA for their hobby projects.

So, for 99% of you, go pay for the subscription and start playing. For the rest 1%, let's have some fun.

## 3. Hardware Selection

First of all, I assume you want to run the host in your home, not a data center. So we'll rule out all the loud monsters.

---

### What to Avoid: Apple Machines

Second, we do not want to run models on Apple machines, including MacBook Pro, Mac Studio. Yes they have huge memory for the model, but here are the reasons I do not recommend them:

- Their GPU is weak compared to Nvidia's. They are designed for efficiency, not performance. The Neural engine is not designed to handle anything like LLM.
- Machine is getting hot and loud running LLM hosts.
- They are not scalable.

---

### Workstations vs Gaming PCs: The PCIe Lane Question

Now, our choices are limited to x86 work stations and gaming PCs.

They are both powerful machines, but what really makes a workstation a workstation? Can gaming PCs be so powerful to be a workstation?

Short answer from my understanding: Number of PCIe Lanes and No Way.

You may find some workstations fitted with an 8 or less core CPU, and priced 2x or 3x that of the high-end gaming PC. The main reason behind it is the extensibility. In order to host different cards, network, graphics, or even 10 SSDs, the machine needs to have enough PCIe lanes available for them.

The top of the line AMD consumer CPU 9950x3d has 28 PCIe 5.0 Lanes, 24 of which are available for external devices. Usually, your 4090/5090 will take 16 of them, you are left with 8 for your SSDs, NICs and anything else.

But the Threadripper (AMD workstation CPU) provides 128 PCIe 5.0 lanes for the pro model, and 48 for the non-pro model.

The reason I mention this is that the model you want to use in production/projects does not fit in one GPU, then you need to provide a way for them to talk. (NVLink is no longer there in consumer GPUs, so this is out of this article's scope). Either you have multiple cards in one node or multiple nodes, PCIe bandwidth is usually the shortest component in the bucket effect. Here we assume you have 2x 24GB VRAM or more GPUs. 3090 or lower is not recommended, because bf8 is not natively supported until 4090. So we are left with 4090 or 5090s.

So if you are the 0.01% rich or happen to have Threadripper machine, just plug 2 or more GPUs into it and skip to the software part.

And, there is another exception, if you have a 48G 4090 (you heard me right), that's going to be way simpler, no multi card, multi node headaces, just plug and play with Ollama or vllm.

---

### Build Guide for the 0.99%

For the rest 0.99%, if you are buying a new motherboard, go get one that can split the PCIe x16 into x8 + x8, which is called PCIe bifurcation, then buy a 1500W and above PSU, 128G memory, at least an 8 core CPU, then you are good to go.

If you just have 2 regular PCs and 2 GPUs, congrats, you are going to setup multi-GPU multi-node topology with me.

In this case, you usually only have 1 or 2 PCIe x8 available in each PC after you install your GPU. As I tested, the bandwidth required peaks at about 20G/s between nodes which is much more than most home network's bandwidth. What I recommend is to buy 2 used 56G InfiniBand PCIe cards and direct connect them with a cable. This is for a 2-node setup and usually good enough for a 35B model, and this is exactly what I setup. You do not need to buy the 100G or faster ones, for the following reasons:

- your bandwidth is capped by the PCIe x8
- 35B model does not need that much bandwidth.

If you want to have more than 2 nodes in your cluster, buy a 56G InfiniBand switch to connect them.

If you are building this from scratch, you are estimated to spend $10k or more. Just think how many tokens you can buy from a model provider. If this hasn't stopped you, keep reading.

## 4. Software Stack

TBD

## 5. Applications

TBD