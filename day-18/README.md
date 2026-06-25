# AWS Cloud Cost Optimization - Identifying Stale Resources

## Identifying Stale EBS Snapshots

In this example, we'll create a Lambda function that identifies EBS snapshots that are no longer associated with any active EC2 instance and deletes them to save on storage costs.

### Description:

The Lambda function fetches all EBS snapshots owned by the same account ('self') and also retrieves a list of active EC2 instances (running and stopped). For each snapshot, it checks if the associated volume (if exists) is not associated with any active instance. If it finds a stale snapshot, it deletes it, effectively optimizing storage costs.


---

## Logic explanation to the interviewer

For interview, don’t explain line by line. Explain **problem → design → logic → outcome**. Also mention one improvement because interviewers often check whether you think beyond coding.

You can explain like this:

---

### Automation: Automated EBS Snapshot Cleanup using AWS Lambda + Python (boto3)

**Problem Statement**

> We observed unused EBS snapshots accumulating over time in AWS. Since snapshots are incremental and stored in S3 internally, retaining unused snapshots increased cloud storage costs.

**Solution**

> I developed a serverless automation using **AWS Lambda (Python + boto3)** to identify and remove obsolete EBS snapshots automatically.

**Architecture**

```
EventBridge (Scheduled Trigger)
        ↓
AWS Lambda
        ↓
Boto3 API Calls
        ↓
EC2 / EBS Snapshot Cleanup
```

**Logic / Workflow**

1. Lambda is triggered automatically using **EventBridge schedule** (for example daily/weekly).
2. Lambda connects to AWS using **boto3 EC2 client**.
3. It retrieves all **EBS snapshots owned by our AWS account** using:

   ```python
   describe_snapshots()
   ```
4. It fetches all **currently running EC2 instances**:

   ```python
   describe_instances()
   ```
5. For each snapshot:

   * Check whether the snapshot still has an associated **VolumeId**.
   * If volume is missing → snapshot is considered orphaned → delete it.
   * If volume exists:

     * Verify whether the volume is attached to an active instance.
     * If not attached / volume no longer exists → delete snapshot.
6. Log deletion details into **CloudWatch Logs** for audit and monitoring.

**Exception Handling**

> I added exception handling for scenarios where the associated EBS volume had already been deleted (`InvalidVolume.NotFound`) so the automation continues without failing.

**Outcome**

> This reduced manual effort and helped optimize AWS storage costs by cleaning up unused EBS snapshots automatically.

---

If interviewer asks **“Why Lambda?”**

Answer:

> Lambda was selected because this is an event-driven lightweight task. No server management was required and we only paid for execution time.

If interviewer asks **“Any improvements?”**

Say:

* Add **tag-based exclusions** (Ex: `Backup=retain`)
* Add **SNS notifications before deletion**
* Add **retention policy (delete only snapshots older than 30 days)**
* Store logs/metrics in CloudWatch
* Add **dry-run mode** before actual deletion

One thing to note technically: your current code checks **volume attachment**, but it does **not actually validate whether the volume belongs to a running EC2 instance**. An interviewer may notice that, so be ready to discuss that refinement.

---
