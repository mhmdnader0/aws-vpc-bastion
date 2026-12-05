# AWS EC2 Monitoring with CloudWatch and SNS

Monitoring and email alerting for a Linux EC2 instance: CPU, memory and disk metrics, CloudWatch alarms, SNS notifications and a dashboard.

## Architecture

```
EC2 (Amazon Linux 2023)
 ├── EC2 metrics (CPU) ─────────────┐
 └── CloudWatch agent (memory, disk)┤
                                    ▼
                              CloudWatch ──► Dashboard
                                    │
                                  Alarms ──► SNS topic ──► Email
```

**Region:** eu-north-1 | **Instance type:** t3.micro

## Alarms

| Metric | Source | Condition (5-minute average) |
|---|---|---|
| `CPUUtilization` | AWS/EC2 | > 70% |
| `mem_used_percent` | CWAgent | > 70% |
| `disk_used_percent` (`/`) | CWAgent | > 70% |

## Setup

1. Launch an EC2 instance, allowing SSH from your IP only.
2. Create an SNS topic (`ec2-alerts`), add an email subscription and confirm it.
3. Create an IAM role with `CloudWatchAgentServerPolicy` and attach it to the instance.
4. Install the agent:

   ```bash
   sudo dnf install -y amazon-cloudwatch-agent
   ```

5. Save this as `/opt/aws/amazon-cloudwatch-agent/etc/config.json`:

   ```json
   {
     "metrics": {
       "append_dimensions": { "InstanceId": "${aws:InstanceId}" },
       "metrics_collected": {
         "mem": { "measurement": ["mem_used_percent"] },
         "disk": { "measurement": ["used_percent"], "resources": ["/"] }
       }
     }
   }
   ```

6. Start the agent:

   ```bash
   sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
     -a fetch-config -m ec2 -s \
     -c file:/opt/aws/amazon-cloudwatch-agent/etc/config.json
   ```

7. Create the three alarms with `ec2-alerts` as the notification target.
8. Build a dashboard with the three graphs and an alarm status widget.

## Testing

CPU load was generated on the instance:

```bash
timeout 900 yes > /dev/null &
timeout 900 yes > /dev/null &
```

The CPU alarm went from **OK** to **ALARM** at 74.1%, SNS sent an email, and the alarm returned to **OK** after the load dropped.

Only the CPU alarm was load-tested.

## Screenshots

![Dashboard](images/dashboard.png)

![Alarm email](images/alarm-email.png)

## Troubleshooting notes

- **SSH `Permission denied (publickey)`:** check that the path passed to `ssh -i` points to the `.pem` file.
- **Disk alarm stuck on `Insufficient data`:** the disk metric has extra dimensions (`path`, `device`, `fstype`). Create the alarm directly from the graphed metric.
