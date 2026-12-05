<p align="center"><img src="assets/banner.svg" alt="AWS: The Load Balancer That Survives a Dead Server" width="100%"></p>

| | |
|-|-|
| **Time** | 105-120 min |
| **Cost** | a few cents (load balancer and two servers for about an hour) |
| **You need** | An AWS administrator user (the IAM lab), the AWS CLI v2 configured for it, Python 3 and a terminal, curl |

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** Clippy runs on one server, so when that server dies the links die with it. You put two servers behind a load balancer, kill one on purpose, and watch the links keep working.

| You start with | You finish with |
|----------------|-----------------|
| nothing: you build every piece yourself, in your default VPC | a load balancer and an Auto Scaling group of two servers in two zones that replaces a dead server by itself, and a clean teardown |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=7b181899" width="300" alt="Requests flow through a load balancer to three targets; when target 2 fails its health check the balancer skips it"></p>

On Black Friday, a shop chain printed Clippy short links on every poster. At 08:02 the single server behind them ran out of memory and was gone for four minutes, while customers scanned QR codes that said "error". The fix is the classic one: an **Application Load Balancer** in front of an **Auto Scaling group** of two servers in two availability zones. You build it, then you terminate a server while you watch the URL.

> [!IMPORTANT]
> **Your mission**
> - Build the chain: security groups, launch template, target group, load balancer, Auto Scaling group, scaling policy
> - Let only the load balancer talk to the servers
> - Terminate a server while you hammer the URL, and read what happens
> - Tear it down (a load balancer bills every hour) and prove it

**Time:** 105-120 min | **Cost:** a few cents (a load balancer and two small servers for about an hour) | **You need:** an AWS administrator user, the AWS CLI v2 configured for it, Python 3, curl and a terminal. The lab uses your default VPC.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Words you will meet

| Word | In plain words |
|------|----------------|
| **availability zone (AZ)** | one separate data centre of a region. Two servers in two AZs survive the loss of one building |
| **load balancer (ALB)** | one address that spreads requests over several servers |
| **listener** | the part of the balancer that accepts requests on a port (here 80) |
| **target group** | the list of servers behind the balancer, with a health check |
| **health check** | a request the balancer sends every few seconds ("`/healthz`?"). A server that stops answering gets no traffic |
| **launch template** | the recipe for one server: image, size, firewall, start-up script |
| **Auto Scaling group (ASG)** | the team that owns the servers: it keeps the number you asked for, replaces dead ones and adds more under load |
| **grace period** | how long a brand-new server is left alone before its health is judged |
| **target tracking** | a scaling rule like a thermostat: "keep average CPU near 50%" |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Before you build: the map

A load balancer feels like one box. It is really three ideas that work together, and most "it does not work" moments come from mixing them up:

- the **listener** accepts a request (port 80 here) and decides what to do with it;
- the **target group** is the list of servers, with a **health check** that decides which of them deserve traffic;
- the **Auto Scaling group** *owns* the servers: it creates them, replaces them and adds more when they sweat.

Who watches whom? The balancer watches the servers (health checks). The group watches the balancer's opinion (health check type **ELB**) and replaces whoever it says is unhealthy. Hold on to that sentence, it comes back in Part 5.

> [!NOTE]
> **Note** Everyone on the course shares one AWS account, so every name and tag carries **your handle** (your IAM user name, shortened). You never set it. Print it once and keep the terminal open:
>
> ```bash
> H=$(bash .lab/handle.sh); echo $H
> ```
>
> Wherever this page says `<handle>`, use that word. Never touch a resource that carries someone else's.

Now the practical part. **Fork** this repository and clone it. `userdata.sh` is the script every new server runs on its first boot: it installs Clippy and sets its `APP_VERSION` to the **instance id**. That means `curl <url>/healthz` tells you *which server answered*. In the console, open **EC2 → Load Balancers** and **EC2 → Auto Scaling Groups** to see the screens you will fill in. You will do the work in the console first and write the CLI commands in `notes.md` as you go.

> [!NOTE]
> **Predict** Two servers, one load balancer. You send 10 requests in a row and print the `version` of each answer. What do you expect to see: all the same, alternating, or random? Write it down now, you will check in Part 4.

> [!NOTE]
> **Think** Only the load balancer is meant to be the front door, yet the servers must download packages from the internet at boot. In the default VPC every server gets a public IP, which is why this works (and why Part 1 locks the door with a security group). In a real VPC with private servers, what would give them internet access, and what would that cost? (Week 2, Day 2 comes back to this.)

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Two security groups: who may knock on which door

Create two security groups in the default VPC, both tagged `lab = aws-alb-asg` and `student = <handle>`:

| Name | Inbound rule |
|------|--------------|
| `clippy-alb-<handle>` | port 80 from `0.0.0.0/0` |
| `clippy-web-<handle>` | port 80 **from the security group `clippy-alb-<handle>`** (not from a CIDR) |

<details>
<summary>Show where to click</summary>

**EC2 → Security Groups → Create security group.** Leave the VPC as the default one. Under **Inbound rules → Add rule**: type **HTTP**; for the source pick **Anywhere-IPv4** for the load balancer group, and **Custom** then start typing `clippy-alb` and choose the *group* (it shows an `sg-...` id) for the server group. Add the tags `lab` and `student` at the bottom. Create the load balancer's group first, because the second one needs it to exist.

</details>

> [!NOTE]
> **Predict** After this lab, you find a server's public IP and run `curl http://<that-ip>`. Does it answer? Why, or why not? Test it at the end of Part 4.

> [!NOTE]
> **Think** Why does the second rule name a *security group* as the source? What stops somebody from calling a server directly if they discover its public IP?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - Launch template and target group: the recipe and the guest list

1. **Launch template** `clippy-web-<handle>`: Ubuntu 24.04 (the AMI id comes from the public parameter `/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id`), `t3.micro`, security group `clippy-web-<handle>`, **IMDSv2 required**, the contents of `userdata.sh` as user data, and the instance tags `lab = aws-alb-asg`, `student = <handle>` and `Name = clippy-web-<handle>`.

<details>
<summary>Show how to get the image id and the subnets</summary>

```bash
aws ssm get-parameter --name /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id \
  --query Parameter.Value --output text
aws ec2 describe-subnets --filters Name=default-for-az,Values=true \
  --query 'Subnets[].[SubnetId,AvailabilityZone]' --output table
```

The first prints the `ami-...` id to use in the launch template. The second lists the default VPC's subnets and the zone of each: pick **two with different zones** for the balancer and the group.

</details>

2. **Target group** `clippy-web-<handle>`: HTTP port 80 in the default VPC, health check path `/healthz`, interval 10 seconds, healthy threshold 2, unhealthy threshold 2, timeout 5.

<details>
<summary>Show where to click</summary>

**Launch template:** **EC2 → Launch Templates → Create launch template**. Tick *Provide guidance...* only if you like; the fields that matter are the AMI (paste the id), instance type, **Security groups** (pick `clippy-web-<handle>`, and leave *Subnet* empty), **Resource tags** (the section starts empty: click **Add new tag** first, then fill in *Key* and *Value* and set *Resource types* to **Instances**; repeat **Add new tag** for each tag) and, under **Advanced details**: **Metadata version → V2 only (token required)** and **User data** (paste `userdata.sh`).

**Target group:** **EC2 → Target Groups → Create target group**. Choose type **Instances**, protocol **HTTP**, port **80**, the default VPC, then open **Advanced health check settings** for the path, interval and thresholds. On the next page register **no targets**: the Auto Scaling group adds them for you.

</details>

> [!NOTE]
> **Think** The health check path is `/healthz`, not `/`. Clippy also has `/readyz`. What would each choose to report if the database were down, and which one should a load balancer use?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - The load balancer: the front door

Create an **Application Load Balancer** `clippy-alb-<handle>`: internet-facing, security group `clippy-alb-<handle>`, **one public subnet in each of at least two availability zones**, and a listener on port 80 that forwards to the target group. Note its DNS name.

<details>
<summary>Show where to click</summary>

**EC2 → Load Balancers → Create load balancer → Application Load Balancer.** Scheme **Internet-facing**. In **Network mapping** tick two zones (one subnet each). Remove the `default` security group and pick `clippy-alb-<handle>`. In **Listeners and routing** keep HTTP:80 and choose your target group as the default action. Add the tags, then create it. The DNS name is on the balancer's detail page.

</details>

> [!NOTE]
> **Predict** The balancer exists, but the target group is empty. What does `curl http://<dns-name>` return right now? (Try it. Reading an error message you predicted is a small pleasure.)

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - The Auto Scaling group: the team that replaces itself

Create the group `clippy-web-<handle>` from the launch template:

- minimum **2**, desired 2, maximum **4**, in subnets of **two availability zones**;
- attached to the target group;
- health check type **ELB**, and a **grace period of 300 seconds**;
- a **target tracking** scaling policy on average CPU utilization, target 50%.

<details>
<summary>Show where to click</summary>

**EC2 → Auto Scaling Groups → Create Auto Scaling group.** Step 1: name and launch template. Step 2: the default VPC and **two subnets in different zones**. Step 3: **Attach to an existing load balancer → Choose from your load balancer target groups**, pick yours, and tick **Turn on Elastic Load Balancing health checks**; set the grace period to 300. Step 4: desired 2, min 2, max 4, and **Target tracking scaling policy** (Average CPU, 50). The tags go in step 6 (tick *Tag new instances*).

</details>

Wait for the targets to become `healthy` (the servers take two to four minutes to install Clippy). **While you wait**, write your Part 5 predictions in `notes.md` (will you see errors, for how long, which code first?) and read the ASG's **Activity** tab to watch the two servers launch.

```bash
TG=$(aws elbv2 describe-target-groups --names clippy-web-$H --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 describe-target-health --target-group-arn $TG --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State]' --output text
DNS=$(aws elbv2 describe-load-balancers --names clippy-alb-$H --query 'LoadBalancers[0].DNSName' --output text)
for i in 1 2 3 4 5 6; do curl -s http://$DNS/healthz; echo; done
```

The `version` field changes: the balancer is spreading requests over two servers. Compare with your prediction from Part 0, and try the direct-IP `curl` from Part 1 now.

> [!NOTE]
> **Think** Why 300 seconds of grace? Find out for yourself: what happens to a server that needs four minutes to install Clippy if the grace period is 120 seconds and the health check type is ELB? (If you see a server being terminated and relaunched in a loop, you found it.)

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - The main event: kill a server on purpose

<p align="center"><img src="assets/gifs/recon.gif?v=05e667b0" width="640" alt="Terminal recording: verify.sh on the empty account failing because no health check, listener or Auto Scaling group exists yet"></p>

In one terminal, hit the URL five times a second:

```bash
while true; do for i in 1 2 3 4 5; do curl -s -o /dev/null -m 3 -w '%{http_code} ' http://$DNS/healthz; done; date +%T; sleep 1; done
```

> [!NOTE]
> **Predict** You are about to terminate one of two servers. Before you do, write down: will you see errors? For how many seconds? What will the *first* error code be, `502`, `503` or `000`?

In another terminal, terminate one of the servers (console, or `aws ec2 terminate-instances`). Watch the first terminal and then the group's activity:

```bash
aws autoscaling describe-scaling-activities --auto-scaling-group-name clippy-web-$H --max-items 5 --query 'Activities[].[Description,Cause]' --output text
```

You will probably see a few errors (`502` or `000`) for several seconds, then only `200`, then, a few minutes later, a replacement joins.

> [!NOTE]
> **Think** Why were there errors at all? Multiply the health check interval by the unhealthy threshold: that is how long the balancer keeps sending traffic to a dead server. How would you shrink that window, and what would you pay for it (more health check traffic, more false alarms)?

This is the most interesting part. Look at your own timeline and fill in four numbers in `notes.md`: when you terminated the server, when the first error appeared, when the last error appeared, and when the replacement became `healthy`. Three delays add up (the balancer notices, the group reacts, the new server boots), and none of them is zero.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 6 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=a2597c04" width="640" alt="Terminal recording: verify.sh after one server was terminated on purpose and replaced, ending with ALL CHECKS PASSED 19 of 19"></p>

```bash
./verify.sh
```

It reads the real load balancer, target group, group, policies and security groups, sends 20 requests, checks they were answered by at least two different servers, and looks for the terminated-and-replaced server in the activity history. Fix what is red and run it again until it ends with **ALL CHECKS PASSED**.

> [!TIP]
> **Stuck?** Targets stay `unhealthy`: read the reason in `describe-target-health`, check the security group on the servers and give the user data time. `unhealthy` forever with `Request timed out`: the `clippy-web-<handle>` group must allow port 80 from the `clippy-alb-<handle>` group. A server keeps being replaced: the grace period is shorter than the install time. `DNS name not found` for the first minute is normal.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=49b5b6ee" width="640" alt="Terminal recording: teardown.sh deleting the Auto Scaling group, load balancer and security groups, then verify-teardown.sh ending with TEARDOWN VERIFIED 6 of 6"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh`. It deletes the Auto Scaling group, the load balancer, the target group, the launch template and the security groups. Then run `./verify-teardown.sh`.

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `notes.md` with your commands and what you saw (optional)

**Questions to answer**

1. Terminate one server on purpose and paste the Auto Scaling activity history and a loop of `curl` against the load balancer during the replacement. Did any request fail? What decides how many?
2. Show the security groups: why does the instance group allow port 80 from the load balancer's group and not from the world?
3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
