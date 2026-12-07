# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Terminate one server on purpose and paste the Auto Scaling activity history and a loop of `curl` against the load balancer during the replacement. Did any request fail? What decides how many?

**Your answer:**

Activity history output:
Launching a new EC2 instance: i-084995ad2cdfa5f4b
At 2026-12-07T17:03:17Z an instance was launched 

- in response to an unhealthy instance needing to be replaced.
Yes. I saw a few 5xx errors after terminating an instance. Once the load balancer and Auto Scaling Group recovered, requests returned to 200.

What decides how many failed? I think it depends on how quickly the load balancer detects the unhealthy instance and stops sending it traffic. The health-check interval and unhealthy threshold affected this. I don't think the actual number of failures isn't fixed.

### Q2. Show the security groups: why does the instance group allow port 80 from the load balancer's group and not from the world?

**Your answer:**

Umm.... I ran the teardown before the opening this so i can't show the security groups. Sorry XD

But to answer your question....The load balancer allows HTTP traffic on port 80 from anywhere (0.0.0.0/0), so users can access the application through it.

The EC2 instances only allow port 80 traffic from the load balancer's security group. This prevents people from accessing the servers directly from the internet. It makes the load balancer the single entry point and adds an extra layer of security.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

Your handle: amilius (the checks look only at ...-amilius)
PASS  no AWS keys in the repository
== The load balancer ==
PASS  an Application Load Balancer named clippy-alb-<handle> exists, internet-facing and active
PASS  it spans at least 2 availability zones
PASS  target group clippy-web-<handle>: HTTP port 80, health check on /healthz
PASS  health check is fast: interval 30s or less, unhealthy threshold 3 or less
PASS  a listener on port 80 forwards to the target group
== The Auto Scaling group ==
PASS  an Auto Scaling group clippy-web-<handle> exists
PASS  minimum 2, maximum 4 (and desired between them)
PASS  health check type is ELB (a server that fails /healthz is replaced, not just one that is powered off)
PASS  it is attached to the target group
PASS  its servers are spread over at least 2 availability zones
PASS  a target tracking policy on average CPU (target between 30 and 70)
PASS  servers are tagged lab=aws-alb-asg and student=<handle>, and require IMDSv2
== The security groups ==
PASS  the load balancer accepts port 80 from anywhere and nothing else
PASS  the servers accept port 80 ONLY from the load balancer's security group (not from the internet, not by CIDR)
== Use it ==
PASS  at least 2 targets are healthy
PASS  20 requests to the load balancer all answer 200
PASS  the answers come from at least 2 different servers (the version field shows the instance id)
PASS  the activity history shows a server terminated and a replacement launched (you killed one on purpose)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

Checking account 686699774218, region us-east-1, handle amilius
PASS  no Auto Scaling group clippy-web-amilius
PASS  no load balancer clippy-alb-amilius (it bills every hour)
PASS  no target group clippy-web-amilius
PASS  no launch template clippy-web-amilius
PASS  no running server tagged lab=aws-alb-asg for you
PASS  no security groups clippy-alb-amilius or clippy-web-amilius

TEARDOWN VERIFIED (6/6) in account 686699774218

