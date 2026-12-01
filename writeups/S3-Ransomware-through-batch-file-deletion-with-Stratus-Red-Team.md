# Challenge Lab Name: `S3 Ransomware through batch file deletion with Stratus Red Team`
<details open>
<summary><b>Scenario & Overview</b></summary>

> **Platform:** <a href="https://cybr.com" target="_blank" title="Open Cybr Labs Platform"><img src="https://img.shields.io/badge/Cybr_Labs_↗-181717?style=flat&logo=pwnedlabs&logoColor=white" style="vertical-align: middle; height: 20px;" alt="Cybr Labs Platform Link"></a> &nbsp;
>
>Ransomware can target cloud storage by deleting every object in an S3 bucket and leaving a ransom note behind. In this lab you use Stratus Red Team, an open source automated red teaming tool, to simulate this attack in a safe environment. You warm up the attack technique, detonate it against a real bucket, and confirm the result. You finish by cleaning up and reviewing how to detect this threat.

</details>


<details open>
<summary><b>Initial Access & Enumeration</b></summary>

For the initial access I was given AWS credentials which I configured into the default profile by running the command `aws configure`. I used the default region of **us-east-1** and the default output format as **json**. 

To find out the IAM user attached to these credentials I ran the command below. 

```bash
└─$ aws sts get-caller-identity                  
{
    "UserId": "AIDARXPVZ5WJ7V65UA6K4",
    "Account": "119163973011",
    "Arn": "arn:aws:iam::119163973011:user/S3RansomwareBatchDeletionUser"
}
```

Since I was going to be using Stratus Red Team I also created shell variables containing the default profile and the AWS region to be used for the infrastructure setup. I did this by running both commands shown below. 

```bash
export AWS_PROFILE=default
export AWS_REGION=us-east-1
```

After setting the necessary shell variables I opened up [Pacu](https://github.com/RhinoSecurityLabs/pacu), an AWS exploitation framework, to automate finding the permissions for the **S3RansomwareBatchDeletionUser** IAM user. Before running the **iam__bruteforce_permissions** module, I first imported the initial access credentials by running the command to import the AWS profile **default** I configured. 


```bash
Pacu (red:No Keys Set) > import_keys default
  Imported keys as "imported-default"
Pacu (red:imported-default) > run iam__bruteforce_permissions --region us-east-1
  Running module iam__bruteforce_permissions...
[iam__bruteforce_permissions] Enumerated IAM Permissions:
[iam__bruteforce_permissions] Enumerating us-east-1
....
....
```

To find what the **iam__bruteforce_permissions** module found I ran the command below which listed the IAM user's permissions. 

```bash
Pacu (red:imported-default) > whoami
{
  "UserName": null,
  "RoleName": null,
  "Arn": null,
  "AccountId": null,
  "UserId": null,
  "Roles": null,
  "Groups": null,
  "Policies": null,
  "AccessKeyId": "AKIARXPVZ5WJVMMMXWWM",
  "SecretAccessKey": "67j1UmiFjO9ZmnPZIMuN********************",
  "SessionToken": null,
  "KeyAlias": "imported-default",
  "PermissionsConfirmed": null,
  "Permissions": {
    "Allow": [
      "dynamodb:DescribeEndpoints",
      "s3:ListBuckets",
      "sts:GetCallerIdentity",
      "sts:GetSessionToken",
      "ec2:DescribeAccountAttributes",
      "ec2:DescribeInstances"
    ],
    "Deny": []
  }
}
```

From the output I could see that there were a few permissions I had, those of which that allowed me to list S3 buckets and EC2 instances in the AWS account. Since I knew I had permission to list S3 buckets I checked by running `aws s3 ls` but there was nothing listed. I also checked for EC2 instances running `aws ec2 describe-instances` but there was nothing listed as well. 

The next step was to set up the AWS infrastructure by using the Stratus Red Team emulator.  

</details>

<details open>
<summary><b>Setting Up Stratus Red Team</b></summary>

For this lab, I had to install DataDog's [Stratus Red Team](https://github.com/DataDog/stratus-red-team), a granular and self-contained emulation of offensive cloud techniques. Once it was installed I ran the `stratus` command which output what commands could be used, such as for setting up and deploying the infrastructure. 

```bash
└─$ stratus
Usage:
  stratus [command]

Available Commands:
  cleanup     Cleans up any leftover infrastructure or configuration from a TTP.
  completion  Generate the autocompletion script for the specified shell
  detonate    Detonate one or multiple attack techniques
  help        Help about any command
  list        List attack techniques
  revert      Revert the detonation of an attack technique
  show        Displays detailed information about an attack technique.
  status      Display the status of TTPs.
  version     Display the current CLI version
  warmup      "Warm up" an attack technique by spinning up the prerequisite infrastructure or configuration, without detonating it

Flags:
  -h, --help   help for stratus

Use "stratus [command] --help" for more information about a command.
```

The important commands to know for this lab are:
- `warmup` will set up the required resources to execute the attack
- `detonate` will execute the attack itself 
- `cleanup` will remove the infrastructure or configuration created for the scenario

The walkthrough recommends to run the `warmup` command first so you can see what was created in your account, and then run `detonate` to compare the end result.


Using the `stratus list` command will list all of the available attack techniques, and for this lab I specifically used the **aws.impact.s3-ransomware-batch-deletion**. Information about a module can be found by running the `stratus show` and the module name like shown below. 


```bash
└─$ stratus show aws.impact.s3-ransomware-batch-deletion 

Simulates S3 ransomware activity that empties a bucket through batch deletion, then uploads a ransom note.

Warm-up:

- Create an S3 bucket, with versioning enabled
- Create a number of files in the bucket, with random content and extensions

Detonation:

- List all available objects and their versions in the bucket
- Delete all objects in the bucket in one request, using [DeleteObjects](https://docs.aws.amazon.com/AmazonS3/latest/API/API_DeleteObjects.html)
- Upload a ransom note to the bucket

Note: The attack does not need to disable versioning, which does not protect against ransomware. This attack removes all versions of the objects in the bucket.

References:

- [The anatomy of a ransomware event targeting S3 (re:Inforce, 2022)](https://d1.awsstatic.com/events/aws-reinforce-2022/TDR431_The-anatomy-of-a-ransomware-event-targeting-data-residing-in-Amazon-S3.pdf)
- [The anatomy of ransomware event targeting data residing in Amazon S3 (AWS Security Blog)](https://aws.amazon.com/blogs/security/anatomy-of-a-ransomware-event-targeting-data-in-amazon-s3/)
- [Ransomware in the cloud](https://invictus-ir.medium.com/ransomware-in-the-cloud-7f14805bbe82)
- https://www.firemon.com/what-you-need-to-know-about-ransomware-in-aws/
- https://rhinosecuritylabs.com/aws/s3-ransomware-part-1-attack-vector/
- https://unit42.paloaltonetworks.com/large-scale-cloud-extortion-operation/
- https://unit42.paloaltonetworks.com/shinyhunters-ransomware-extortion/
```

As shown in the output, I knew that once I used the `warmup` command there would be an S3 bucket with a few objects in it on the AWS account I was given initial access to. I then ran the command below which let me know when the infrastructure setup was finished. 


```bash
└─$ stratus warmup aws.impact.s3-ransomware-batch-deletion
2026/11/23 11:12:02 Checking your authentication against AWS
2026/11/23 11:12:03 Creating /home/nicolas/.stratus-red-team as it doesn't exist yet
2026/11/23 11:12:05 Warming up aws.impact.s3-ransomware-batch-deletion
2026/11/23 11:12:05 Initializing Terraform
2026/11/23 11:12:14 Applying Terraform to spin up technique prerequisites
2026/11/23 11:12:33 S3 bucket stratus-red-team-ransomware-bucket-f3ea2dce containing 51 fake objects ready
```

After the command finished running I went ahead and ran the command `stratus status aws.impact.s3-ransomware-batch-deletion` where the STATUS showed me **WARM**. 

```bash
└─$ stratus status aws.impact.s3-ransomware-batch-deletion
+-----------------------------------------+-------------------------------------------+--------+
| ID                                      | NAME                                      | STATUS |
+-----------------------------------------+-------------------------------------------+--------+
| aws.impact.s3-ransomware-batch-deletion | S3 Ransomware through batch file deletion | WARM   |
+-----------------------------------------+-------------------------------------------+--------+
```

From here I went ahead and used the AWS CLI to list S3 buckets in the AWS account. 

```bash
└─$ aws s3 ls                                                              
2026-11-23 11:12:24 stratus-red-team-ransomware-bucket-f3ea2dce
```

From the output I could see that there was an S3 bucket **stratus-red-team-ransomware-bucket-f3ea2dce** inside the AWS account now. From here I could list the objects using the command shown below. 


```bash
└─$ aws s3 ls stratus-red-team-ransomware-bucket-f3ea2dce --recursive  
2026-11-23 11:12:32        204  liable.tar.gz
2026-11-23 11:12:31        310 abiding septum.png
2026-11-23 11:12:29        248 activism_crabbing.png
2026-11-23 11:12:29         58 affirm-germinate.txt
2026-11-23 11:12:28         58 ambitious-obsessive.sql
2026-11-23 11:12:32        316 art-glowing.png
2026-11-23 11:12:30        178 backlight_jubilant.txt
2026-11-23 11:12:30         30 banknote wife.txt
2026-11-23 11:12:30        254 bulginess-cognitive.sql
2026-11-23 11:12:29        220 carton mountable.pdf
2026-11-23 11:12:32        248 carton unlatch.pdf
2026-11-23 11:12:31        374 consult-bondless.png
2026-11-23 11:12:32        242 consumer drastic.txt
2026-11-23 11:12:32         48 curliness_rope.sql
2026-11-23 11:12:31         58 curse-ogle.tar.gz
2026-11-23 11:12:29        378 dealing-singular.txt
2026-11-23 11:12:32        264 deputize-treading.txt
...
...
```

I also ran the command `aws s3api get-bucket-versioning --bucket stratus-red-team-ransomware-bucket-f3ea2dce` which confirmed that this specific S3 bucket had bucket versioning enabled. 

The next step was to run the `detonate` command for the scenario, which in this case would download all objects from the bucket, delete all the objects as a batch, and upload a ransom note. 

```bash
└─$ stratus detonate aws.impact.s3-ransomware-batch-deletion
2026/11/23 11:20:39 Checking your authentication against AWS
2026/11/23 11:20:39 Not warming up - aws.impact.s3-ransomware-batch-deletion is already warm. Use --force to force
2026/11/23 11:20:39 Simulating a ransomware attack on bucket stratus-red-team-ransomware-bucket-f3ea2dce
2026/11/23 11:20:44 Successfully downloaded all objects from the bucket
2026/11/23 11:20:44 Listing objects in bucket stratus-red-team-ransomware-bucket-f3ea2dce
2026/11/23 11:20:45 Found 51 object versions to delete
2026/11/23 11:20:45 Removing all objects through a DeleteObjects batch request
2026/11/23 11:20:45 Successfully removed all objects from the bucket
2026/11/23 11:20:45 Uploading fake ransom note
```

From the command output above, I could see what exactly happened as the command ran. I could also check the status of the module by running `stratus status aws.impact.s3-ransomware-batch-deletion` which showed a status of **DETONATED**. 


Now that the scenario was **DETONATED** I could check the S3 bucket again to see what objects there were. From the output I could see that the objects found earlier were gone.  

```bash
└─$ aws s3 ls stratus-red-team-ransomware-bucket-f3ea2dce --recursive             
2026-11-23 11:20:47        230 FILES-DELETED.txt
```

As shown above, there was one file `FILES-DELETED.txt` which I then proceeded to download to my local machine by running `aws s3 cp s3://stratus-red-team-ransomware-bucket-f3ea2dce/FILES-DELETED.txt .`. I then viewed the file, and shown below I could see that it was a ransom note. 

```BASH
└─$ cat FILES-DELETED.txt 
Your data is backed up in a safe location. To negotiate with us for recovery, get in touch with rick@astley.io. In 7 days, if we don't hear from you, that data will either be sold or published, and might no longer be recoverable.'
```

</details>


<details open>
<summary><b>Destroying the Stratus Red Team Scenario</b></summary>

Now that the scenario completed, I went ahead and destroyed the infrastructure by running the `cleanup` command below. 

```bash
└─$ stratus cleanup aws.impact.s3-ransomware-batch-deletion
2026/11/23 11:26:06 Cleaning up aws.impact.s3-ransomware-batch-deletion
2026/11/23 11:26:06 Cleaning up technique prerequisites with terraform destroy
+-----------------------------------------+-------------------------------------------+--------+
| ID                                      | NAME                                      | STATUS |
+-----------------------------------------+-------------------------------------------+--------+
| aws.impact.s3-ransomware-batch-deletion | S3 Ransomware through batch file deletion | COLD   |
+-----------------------------------------+-------------------------------------------+--------+
```

I could see from the command output that the STATUS was now **COLD**. I checked that the infrastructure was destroyed by running `aws s3 ls`, which showed no output and meant that the S3 bucket was deleted.

</details>


<details open>
<summary><b>Impact & Reflection</b></summary>

In this specific [scenario](https://stratus-red-team.cloud/attack-techniques/AWS/aws.impact.s3-ransomware-batch-deletion/) I was able to see how a ransomware attack could be devasting for a company. Reading through this AWS [article](https://aws.amazon.com/blogs/security/anatomy-of-a-ransomware-event-targeting-data-in-amazon-s3/) I was able to see that the most common entry for these ransomware events were IAM access keys being exposed and insecurely configured software applications running on EC2 instances. Both the article and this [discussion](https://d1.awsstatic.com/events/aws-reinforce-2022/TDR431_The-anatomy-of-a-ransomware-event-targeting-data-residing-in-Amazon-S3.pdf) from AWS re:Inforce 2022 provided some great tips for trying to prevent these types of attacks on S3 data. One of the tips was to enable Multi-factor Authentication for destructive actions, and another was enabling version. 

From this scenario, I saw that even with S3 bucket versioning enabled it did not prevent the destruction that occurred. Versioning is helpful when it comes to accidental deletions or modifications, and also for change management purposes. So if an attacker has permission to delete objects in an S3 bucket, versioning will be ineffective when it comes to directly preventing this attack. A preventative measure to not losing S3 data would be using AWS Backup which centralizes and automates data protection across AWS resources.  

</details>