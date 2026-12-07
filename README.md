# DevOps Project 01: Java Login App on a 3-Tier AWS Architecture (rebuild runbook)

A complete, tested runbook for rebuilding this lab from an empty AWS account. It covers the network, data tier, CI (SonarCloud + JFrog), golden AMIs, app and web tiers, monitoring, drills and teardown, done by hand in the **AWS Console**.

It's based on [NotHarshhaa/DevOps-Projects, DevOps-Project-01](https://github.com/NotHarshhaa/DevOps-Projects/tree/master/DevOps-Project-01), with **every bug and gap found during the first build already fixed**. Follow it in order and you'll get the same end result: `Internet → public NLB → Nginx → internal NLB → Tomcat → RDS MySQL (Multi-AZ)`.

> **Placeholders:** values in `<angle brackets>` are yours to fill in, for example `<ACCOUNT_ID>`, `<JFROG_NAME>` or `<GITHUB_USER>`. Generated IDs (vpc-…, sg-…, DNS names) change on every build. Write them down as you go.

---

## Contents
0. [Overview and conventions](#0-overview-and-conventions)
1. [Phase 1: Networking](#phase-1-networking)
2. [Phase 2: Security groups, IAM, key pair, bastion](#phase-2-security-groups-iam-key-pair-bastion)
3. [Phase 3: Data tier (RDS MySQL Multi-AZ)](#phase-3-data-tier-rds-mysql-multi-az)
4. [Phase 4: Build workstation and CI (SonarCloud + JFrog)](#phase-4-build-workstation-and-ci-sonarcloud--jfrog)
5. [Phase 5: Golden AMIs](#phase-5-golden-amis)
6. [Phase 6: Monitoring prerequisites (log groups + agent configs)](#phase-6-monitoring-prerequisites)
7. [Phase 7: App tier (Tomcat + internal NLB + ASG)](#phase-7-app-tier)
8. [Phase 8: Web tier (Nginx + public NLB + ASG)](#phase-8-web-tier)
9. [Phase 9: Verification](#phase-9-verification)
10. [Phase 10: Drills](#phase-10-drills)
11. [Releasing a new app version](#releasing-a-new-app-version)
12. [Optional: alarms](#optional-alarms)
13. [Teardown](#teardown)
14. [Troubleshooting: problems hit during the first build](#troubleshooting)
15. [Cost](#cost)

---

## 0. Overview and conventions

### Architecture
```
                        Internet
                           │ :80
                 ┌─────────▼──────────┐   app-public-lb-subnet-2a/2b
                 │ app-public-web-nlb │   (internet-facing, SG app-public-lb-sg)
                 └─────────┬──────────┘
                           │ :80  (target group app-private-web-tg, health /healthz)
          ┌────────────────┴────────────────┐
     Nginx 2a                          Nginx 2b       app-private-web-asg (web subnets)
          └────────────────┬────────────────┘
                           │ :8080
                 ┌─────────▼──────────┐
                 │ app-private-app-nlb│   (internal, SG app-private-app-lb-sg, app subnets)
                 └─────────┬──────────┘
                           │ :8080 (target group app-private-app-tg, health /login)
          ┌────────────────┴────────────────┐
    Tomcat 2a                          Tomcat 2b      app-private-app-asg (app subnets)
          └────────────────┬────────────────┘
                           │ :3306
                 ┌─────────▼──────────┐
                 │ RDS MySQL 8.4      │   Multi-AZ, db subnets, SG app-private-db-sg
                 └────────────────────┘

  mgmt-vpc (192.168.0.0/16) ── Transit Gateway ── app-vpc (172.32.0.0/16)
  bastion + build workstation live in mgmt-vpc public subnets
```

### Conventions
- **Region:** `us-east-2` (Ohio). Check the region selector before every step.
- **Tags:** every resource gets `Name=<name>` and `Project=devops-project-01`. On instances and launch templates, apply tags to **Instances and Volumes**.
- **Naming:** `<vpc>-<public|private>-<tier>-<resource>-<az>`, for example `app-private-app-subnet-2a`.
- **Tools:** the AWS Console for AWS work, and a shell on the build workstation (Amazon Linux 2023) for code and builds.

### Versions used
| Component | Version |
|---|---|
| OS (all EC2) | Amazon Linux 2023, x86_64 |
| Java | Amazon Corretto 17 |
| Tomcat | 9.0.x (latest 9.0; **not 10**: Spring Boot 2.7 uses `javax`) |
| Spring Boot (app) | 2.7.18 |
| MySQL (RDS) | 8.4.x |
| Maven | 3.9.9 |

---

## Phase 1: Networking

### 1.1 VPCs
**VPC → Your VPCs → Create VPC → VPC only**
| Name | IPv4 CIDR |
|---|---|
| `app-vpc` | `172.32.0.0/16` |
| `mgmt-vpc` | `192.168.0.0/16` |

For **each** VPC, go to **Actions → Edit VPC settings → ✅ Enable DNS hostnames**. DNS resolution is already on by default.

### 1.2 Subnets
| VPC | Name | AZ | CIDR |
|---|---|---|---|
| mgmt-vpc | `mgmt-public-bastion-subnet-2a` | us-east-2a | 192.168.1.0/24 |
| mgmt-vpc | `mgmt-public-bastion-subnet-2b` | us-east-2b | 192.168.2.0/24 |
| app-vpc | `app-public-lb-subnet-2a` | us-east-2a | 172.32.1.0/24 |
| app-vpc | `app-public-lb-subnet-2b` | us-east-2b | 172.32.2.0/24 |
| app-vpc | `app-private-web-subnet-2a` | us-east-2a | 172.32.11.0/24 |
| app-vpc | `app-private-web-subnet-2b` | us-east-2b | 172.32.12.0/24 |
| app-vpc | `app-private-app-subnet-2a` | us-east-2a | 172.32.21.0/24 |
| app-vpc | `app-private-app-subnet-2b` | us-east-2b | 172.32.22.0/24 |
| app-vpc | `app-private-db-subnet-2a` | us-east-2a | 172.32.31.0/24 |
| app-vpc | `app-private-db-subnet-2b` | us-east-2b | 172.32.32.0/24 |

On **both mgmt subnets only**, go to **Actions → Edit subnet settings → ✅ Enable auto-assign public IPv4 address**.

### 1.3 Internet gateways
| Name | Attach to |
|---|---|
| `app-public-igw` | app-vpc |
| `mgmt-public-igw` | mgmt-vpc |

### 1.4 NAT gateways 💲 (one per AZ)
| Name | Subnet | Connectivity | Elastic IP |
|---|---|---|---|
| `app-public-nat-2a` | app-public-lb-subnet-2a | Public | Allocate → tag `app-public-nat-eip-2a` |
| `app-public-nat-2b` | app-public-lb-subnet-2b | Public | Allocate → tag `app-public-nat-eip-2b` |

Tag both EIPs with `Name` and `Project` (**EC2 → Elastic IPs**). Wait until both NAT gateways are **Available**.

### 1.5 Transit Gateway 💲
1. **Transit gateways → Create**: name `lab01-tgw`, defaults (keep **default route table association** and **propagation** ✅). Wait for **Available**.
2. **Transit gateway attachments → Create**, twice:

| Name | VPC | Subnets (one per AZ) |
|---|---|---|
| `lab01-tgw-attach-app-vpc` | app-vpc | app-private-app-subnet-2a, app-private-app-subnet-2b |
| `lab01-tgw-attach-mgmt-vpc` | mgmt-vpc | mgmt-public-bastion-subnet-2a, mgmt-public-bastion-subnet-2b |

> Best practice is a dedicated `/28` TGW subnet per AZ. The app subnets work fine for this lab; the attachment subnet doesn't limit which subnets can use the TGW, route tables do.

### 1.6 Route tables
| Name | VPC | Routes (besides local) | Associated subnets |
|---|---|---|---|
| `app-public-rt` | app-vpc | `0.0.0.0/0 → app-public-igw` | app-public-lb-subnet-2a, -2b |
| `app-private-rt-2a` | app-vpc | `0.0.0.0/0 → app-public-nat-2a` · `192.168.0.0/16 → lab01-tgw` | app-private-web-subnet-2a, app-private-app-subnet-2a |
| `app-private-rt-2b` | app-vpc | `0.0.0.0/0 → app-public-nat-2b` · `192.168.0.0/16 → lab01-tgw` | app-private-web-subnet-2b, app-private-app-subnet-2b |
| `app-private-db-rt` | app-vpc | `192.168.0.0/16 → lab01-tgw` (**no internet route**) | app-private-db-subnet-2a, -2b |
| `mgmt-public-rt` | mgmt-vpc | `0.0.0.0/0 → mgmt-public-igw` · `172.32.0.0/16 → lab01-tgw` | both mgmt subnets |

### ✅ Check
- **VPC → app-vpc → Resource map** shows 8 subnets wired to the right tables, IGW and NATs.
- **TGW route table → Routes** shows `172.32.0.0/16` and `192.168.0.0/16` **propagated**.
- No route anywhere shows **Blackhole**.

---

## Phase 2: Security groups, IAM, key pair, bastion

### 2.1 Security groups
Create them **in this order**; each one references the previous. Leave outbound at the default (all traffic).

| # | Name | VPC | Inbound rules |
|---|---|---|---|
| 1 | `mgmt-public-bastion-sg` | mgmt-vpc | SSH 22 from **My IP** |
| 2 | `mgmt-public-workstation-sg` | mgmt-vpc | SSH 22 from **My IP** |
| 3 | `app-public-lb-sg` | app-vpc | TCP 80 from `0.0.0.0/0` |
| 4 | `app-private-web-sg` | app-vpc | TCP 80 from **SG** `app-public-lb-sg` · SSH 22 from `192.168.1.0/24` and `192.168.2.0/24` |
| 5 | `app-private-app-lb-sg` | app-vpc | TCP 8080 from **SG** `app-private-web-sg` |
| 6 | `app-private-app-sg` | app-vpc | TCP 8080 from **SG** `app-private-app-lb-sg` · SSH 22 from `192.168.1.0/24` and `192.168.2.0/24` |
| 7 | `app-private-db-sg` | app-vpc | TCP 3306 from **SG** `app-private-app-sg` · TCP 3306 from `192.168.1.0/24` and `192.168.2.0/24` |

- **SG references don't work across the TGW**, so rules for the mgmt-vpc machines use CIDRs.
- **An NLB's SG can only be set when the NLB is created**, which is why the LB SGs exist before the NLBs.

### 2.2 IAM role for all EC2 instances
**IAM → Roles → Create role → AWS service → EC2**
- Managed policies: `AmazonSSMManagedInstanceCore`, `CloudWatchAgentServerPolicy`
- Name: `lab01-ec2-ssm-cw-role` (the console creates an instance profile with the same name)

The inline policy for the secrets is added in Phases 3–4.

### 2.3 Key pair
**EC2 → Key pairs → Create**: `lab01-key`, ED25519, `.pem`. On your laptop:
```bash
mkdir -p ~/.ssh/lab01 && mv ~/Downloads/lab01-key.pem ~/.ssh/lab01/ && chmod 400 ~/.ssh/lab01/lab01-key.pem
```

### 2.4 Bastion
**EC2 → Launch instance**
| Setting | Value |
|---|---|
| Name | `mgmt-public-bastion-ec2` (tags on Instances + Volumes) |
| AMI / type | Amazon Linux 2023 x86_64 / t3.micro |
| Key pair | `lab01-key` |
| Network | mgmt-vpc · `mgmt-public-bastion-subnet-2a` · public IP **Enable** |
| SG | `mgmt-public-bastion-sg` |
| IAM instance profile | `lab01-ec2-ssm-cw-role` |
| Metadata | **IMDSv2 only** |

### 2.5 SSH config on your laptop (`~/.ssh/config`)
```
Host lab01-bastion
  HostName <BASTION_PUBLIC_IP>
  User ec2-user
  IdentityFile ~/.ssh/lab01/lab01-key.pem

Host 172.32.*
  User ec2-user
  IdentityFile ~/.ssh/lab01/lab01-key.pem
  ProxyJump lab01-bastion
```
Now `ssh 172.32.21.x` reaches any private instance through the bastion and TGW. **Session Manager** also works as a fallback.

---

## Phase 3: Data tier (RDS MySQL Multi-AZ)

> **The app code uses database `UserDB` and table `Employee`.** The upstream README's `javaapp`/`users` schema is wrong; don't use it.

### 3.1 DB subnet group
**RDS → Subnet groups → Create**: `app-private-db-subnet-group`, VPC app-vpc, subnets `app-private-db-subnet-2a` and `-2b`. Add the `Project` tag afterwards from its detail page.

### 3.2 Database 💲 (takes 15–25 minutes)
**RDS → Create database → Standard create**
| Setting | Value |
|---|---|
| Engine / version | MySQL **8.4.x** (latest). **Not 8.0**: it's in paid Extended Support |
| Template | Production |
| Availability | **Multi-AZ DB instance (2 instances)**, *not* "Multi-AZ DB cluster" |
| Identifier | `app-private-db-mysql` |
| Master username | `admin` |
| Credentials | **Managed in AWS Secrets Manager** |
| Class | db.t3.medium |
| Storage | gp3 20 GiB · autoscaling ✅ **max 50 GiB** |
| Connectivity | Don't connect to EC2 · VPC app-vpc · subnet group `app-private-db-subnet-group` · Public access **No** · SG **`app-private-db-sg` only** (remove `default`) |
| Monitoring | Database Insights **Standard** · Enhanced Monitoring **off** |
| Additional → Initial DB name | **`UserDB`** |
| Backups | 7 days · Encryption ✅ · Deletion protection **off** (lab) |
| Tags | `Project` |

> RDS first creates a single-AZ instance and then converts it ("modifying"). Wait for **Available**. The Secrets Manager database picker in 3.3 only lists **Available** databases.

Copy the **endpoint**: `app-private-db-mysql.<id>.us-east-2.rds.amazonaws.com`.

### 3.3 App DB user secret
Generate a password (any shell):
```bash
openssl rand -base64 24 | tr -d '/+=@"'\'
```
**Secrets Manager → Store a new secret → Credentials for Amazon RDS database**
- username `appuser`, password = the generated one, database `app-private-db-mysql`
- name **`lab01/app-private-db/appuser`**, rotation **off** (the app reads it only at boot), tag `Project`

> Two secrets now exist: `rds!db-…` (master/admin, owned and rotated by RDS, **never** given to the app) and `lab01/app-private-db/appuser` (least privilege, read by Tomcat).

### 3.4 Load the schema (from the bastion)
```bash
sudo dnf install -y https://dev.mysql.com/get/mysql84-community-release-el9-1.noarch.rpm
sudo dnf install -y mysql-community-client jq
curl -sO https://truststore.pki.rds.amazonaws.com/us-east-2/us-east-2-bundle.pem   # ~4.5 KB is normal

DB=<RDS_ENDPOINT>
nc -zv $DB 3306                                                    # "Connected": bastion → TGW → db subnet works
mysql -h $DB -u admin -p --ssl-mode=VERIFY_IDENTITY --ssl-ca=us-east-2-bundle.pem
```
The admin password is in **Secrets Manager → `rds!db-…` → Retrieve secret value**. Then:
```sql
USE UserDB;
CREATE TABLE Employee (
  id         INT UNSIGNED NOT NULL AUTO_INCREMENT,
  first_name VARCHAR(250) NOT NULL,
  last_name  VARCHAR(250) NOT NULL,
  email      VARCHAR(250) NOT NULL,
  username   VARCHAR(250) NOT NULL,
  password   VARCHAR(250) NOT NULL,
  regdate    DATE         NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_username (username)
);
INSERT INTO Employee (first_name,last_name,email,username,password,regdate)
VALUES ('Test','User','t@example.com','test','test123',CURDATE());
```
Create `appuser` with **exactly the password stored in the secret**. Reading it from the secret avoids copy/paste mismatches (error 1045):
```bash
APPPW=$(aws secretsmanager get-secret-value --region us-east-2 \
  --secret-id lab01/app-private-db/appuser --query SecretString --output text | jq -r .password)
mysql -h $DB -u admin -p --ssl-mode=VERIFY_IDENTITY --ssl-ca=us-east-2-bundle.pem -e "
  CREATE USER 'appuser'@'172.32.%' IDENTIFIED BY '$APPPW';
  GRANT SELECT, INSERT ON UserDB.Employee TO 'appuser'@'172.32.%';
  SHOW GRANTS FOR 'appuser'@'172.32.%';"
unset APPPW; history -c
```
> For this to work from the bastion, the IAM policy in 3.5 must already exist. Otherwise, paste the password by hand, carefully.

### 3.5 Inline IAM policy: read only the two app secrets
**IAM → Roles → `lab01-ec2-ssm-cw-role` → Add permissions → Create inline policy → JSON**, name `lab01-read-app-db-secret`:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "ReadAppSecrets",
    "Effect": "Allow",
    "Action": "secretsmanager:GetSecretValue",
    "Resource": [
      "arn:aws:secretsmanager:us-east-2:<ACCOUNT_ID>:secret:lab01/app-private-db/appuser-*",
      "arn:aws:secretsmanager:us-east-2:<ACCOUNT_ID>:secret:lab01/jfrog/reader-*"
    ]
  }]
}
```
The `-*` matches the random suffix Secrets Manager adds to every ARN. The JFrog secret itself is created in Phase 4.

---

## Phase 4: Build workstation and CI (SonarCloud + JFrog)

### 4.1 Build workstation
**EC2 → Launch instance**: name `mgmt-public-workstation-ec2`, AL2023, **t3.medium**, `lab01-key`, mgmt-vpc · `mgmt-public-bastion-subnet-2b` · public IP **Enable**, SG `mgmt-public-workstation-sg`, **20 GiB** gp3, profile `lab01-ec2-ssm-cw-role`, IMDSv2 only.

Work as `ec2-user`. Session Manager logs you in as `ssm-user`; if you use it, run `sudo su - ec2-user` first.
```bash
sudo dnf install -y java-17-amazon-corretto-devel git unzip
cd /tmp && curl -fsSLO https://archive.apache.org/dist/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.tar.gz
sudo tar -xzf apache-maven-3.9.9-bin.tar.gz -C /opt && sudo ln -sfn /opt/apache-maven-3.9.9 /opt/maven
echo 'export PATH=/opt/maven/bin:$PATH' >> ~/.bashrc && source ~/.bashrc
java -version && mvn -version          # both show Java 17
```
GitHub access with a repo-scoped deploy key:
```bash
ssh-keygen -t ed25519 -C "lab01-workstation" -f ~/.ssh/github_lab01 -N ""
cat ~/.ssh/github_lab01.pub     # GitHub repo → Settings → Deploy keys → Add (✅ Allow write access)
printf 'Host github.com\n  IdentityFile ~/.ssh/github_lab01\n  IdentitiesOnly yes\n' >> ~/.ssh/config && chmod 600 ~/.ssh/config
```

### 4.2 Get the code into your own repo
Create an empty GitHub repo `java-login-app` (no README), then:
```bash
mkdir -p ~/lab01 && cd ~/lab01
git clone --depth 1 --filter=blob:none --sparse https://github.com/NotHarshhaa/DevOps-Projects.git upstream
cd upstream && git sparse-checkout set DevOps-Project-01/Java-Login-App && cd ..
cp -R upstream/DevOps-Project-01/Java-Login-App ./java-login-app && rm -rf upstream
cd java-login-app
rm settings.xml                     # contains the original author's JFrog credentials, never use it
git init -b main
git config user.name "<NAME>" && git config user.email "<GITHUB_EMAIL>"
git remote add origin git@github.com:<GITHUB_USER>/java-login-app.git
```

### 4.3 Fix the code (all fixes found during the first build)
**a) Remove the hardcoded DB credentials.** The real values come from environment variables at runtime:
```bash
cat > src/main/resources/application.properties <<'EOF'
spring.mvc.view.prefix=/pages/
spring.mvc.view.suffix=.jsp

# Placeholders only. Real values are injected at runtime via env vars:
# SPRING_DATASOURCE_URL / SPRING_DATASOURCE_USERNAME / SPRING_DATASOURCE_PASSWORD
spring.datasource.url=jdbc:mysql://localhost:3306/UserDB
spring.datasource.username=changeme
spring.datasource.password=changeme
EOF
```

**b) MySQL driver was renamed.** Spring Boot ≥ 2.7.8 only manages the new coordinates, so without this change the build fails with "version missing":
```bash
sed -i 's#<groupId>mysql</groupId>#<groupId>com.mysql</groupId>#; s#<artifactId>mysql-connector-java</artifactId>#<artifactId>mysql-connector-j</artifactId>#' pom.xml
```

**c) `tomcat-jasper` must be `provided`.** Otherwise Tomcat refuses to deploy the WAR (`More than one fragment with the name [org_apache_jasper_el]`) and every URL returns **404**. Edit `pom.xml` so the block reads:
```xml
<dependency>
    <groupId>org.apache.tomcat</groupId>
    <artifactId>tomcat-jasper</artifactId>
    <version>9.0.31</version>
    <scope>provided</scope>
</dependency>
```

**d) Point `distributionManagement` at your JFrog** (replace the whole block):
```bash
export JF=https://<JFROG_NAME>.jfrog.io        # server name only: no email, no path, no trailing slash
perl -0pi -e 's#<distributionManagement>.*?</distributionManagement>#<distributionManagement>
    <repository>
        <id>jfrog-lab01</id>
        <name>lab01-libs-release-local</name>
        <url>$ENV{JF}/artifactory/lab01-libs-release-local</url>
    </repository>
</distributionManagement>#s' pom.xml
grep -n -A6 '<distributionManagement>' pom.xml
```

**e) Set the release version.** The project `<version>` (under `<artifactId>dptweb</artifactId>`) is the version you deploy. Start at `1.0`, and **bump it for every release**; never overwrite a published version.

**Build and check the WAR:**
```bash
mvn -B clean verify                                                    # BUILD SUCCESS
unzip -l target/dptweb-*.war | grep -E 'WEB-INF/lib/(tomcat|servlet)'  # ONLY tomcat-embed-el-*.jar
git add . && git commit -m "Import app, remove hardcoded creds, fix MySQL driver + jasper scope, use my JFrog" && git push -u origin main
```
> Jars under `WEB-INF/lib-provided/` are fine. An external Tomcat ignores that folder; it's only used for `java -jar`.

### 4.4 SonarCloud (SonarQube Cloud)
1. https://sonarcloud.io → log in with GitHub → **+ → Create new organization → Import from GitHub** → install the app on **only** `java-login-app` → plan **Free** → note the **organization key**.
2. **Analyze new project** → `java-login-app` → New code: **Previous version** → note the **project key**.
3. **Project → Administration → Analysis Method → turn off Automatic Analysis.**
4. **My Account → Security → Generate token.**
5. Scan:
```bash
read -rsp "SONAR_TOKEN: " SONAR_TOKEN && export SONAR_TOKEN && echo
mvn -B verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
  -Dsonar.host.url=https://sonarcloud.io -Dsonar.organization=<ORG_KEY> -Dsonar.projectKey=<PROJECT_KEY>
```
Expect `ANALYSIS SUCCESSFUL`, about 28 issues (SQL injection, plain-text passwords), and a Quality Gate that **passes**. The "Sonar way" gate checks **new code only**; look at **Overall Code**.

### 4.5 JFrog Artifactory
1. https://jfrog.com/start-free/ → cloud. Your URL is `https://<JFROG_NAME>.jfrog.io`. **Note the trial expiry**; ASG instances download the WAR at every boot.
2. **Administration → Repositories → + Add → Local → Maven**, key **`lab01-libs-release-local`**, ✅ Releases, ❌ Snapshots.
3. **Profile → Edit Profile → Generate an Identity Token**. Copy it; it's shown once.
4. Maven credentials, outside the repo:
```bash
mkdir -p ~/.m2 && cat > ~/.m2/settings.xml <<'EOF'
<settings>
  <servers>
    <server>
      <id>jfrog-lab01</id>
      <username>${env.JFROG_USER}</username>
      <password>${env.JFROG_TOKEN}</password>
    </server>
  </servers>
</settings>
EOF
chmod 600 ~/.m2/settings.xml
```
The `<id>` must match the pom's `distributionManagement` id.

5. Deploy and verify:
```bash
read -rp  "JFrog user: "  JFROG_USER
read -rsp "JFrog token: " JFROG_TOKEN; echo
export JFROG_USER JFROG_TOKEN
mvn -B clean deploy -DskipTests          # "Uploaded to jfrog-lab01: …/dptweb-<VER>.war", BUILD SUCCESS

URL=$JF/artifactory/lab01-libs-release-local/com/devopsrealtime/dptweb/<VER>/dptweb-<VER>.war
curl -fsSL -u "$JFROG_USER:$JFROG_TOKEN" -o /tmp/test.war "$URL" && ls -lh /tmp/test.war   # ~28 MB, NOT 0
```

### 4.6 JFrog secret for the servers
**Secrets Manager → Store a new secret → Other type of secret**:
| Key | Value |
|---|---|
| `username` | your JFrog user |
| `token` | the identity token |
| `url` | `https://<JFROG_NAME>.jfrog.io/artifactory/lab01-libs-release-local` |

Name **`lab01/jfrog/reader`**, rotation off, tag `Project`. The IAM policy from 3.5 already allows it.

---

## Phase 5: Golden AMIs

Bake the slow, rarely-changing software into AMIs. Fetch configuration and secrets at boot.

### 5.1 Builder instances
| Setting | Web builder | App builder |
|---|---|---|
| Name | `lab01-web-builder` | `lab01-app-builder` |
| AMI / type | AL2023 / t3.micro | AL2023 / t3.micro |
| Subnet | app-private-web-subnet-2a, no public IP | app-private-app-subnet-2a, no public IP |
| SG | app-private-web-sg | app-private-app-sg |
| Profile / metadata | lab01-ec2-ssm-cw-role / IMDSv2 only | same |

SSH from your laptop: `ssh 172.32.21.x` (app builder), `ssh 172.32.11.x` (web builder).

### 5.2 App builder (Tomcat)
```bash
sudo dnf install -y java-17-amazon-corretto-headless amazon-cloudwatch-agent jq tar python3
sudo dnf install -y https://dev.mysql.com/get/mysql84-community-release-el9-1.noarch.rpm
sudo dnf install -y mysql-community-client

# Tomcat 9 (latest 9.0.x), checksum-verified
TV=$(curl -s https://dlcdn.apache.org/tomcat/tomcat-9/ | grep -oE 'v9\.0\.[0-9]+' | sort -V | tail -1 | tr -d v); echo $TV
cd /tmp
curl -fsSLO https://dlcdn.apache.org/tomcat/tomcat-9/v$TV/bin/apache-tomcat-$TV.tar.gz
curl -fsSLO https://dlcdn.apache.org/tomcat/tomcat-9/v$TV/bin/apache-tomcat-$TV.tar.gz.sha512
sha512sum -c apache-tomcat-$TV.tar.gz.sha512        # OK

sudo useradd -r -m -U -d /opt/tomcat -s /sbin/nologin tomcat
sudo tar -xzf apache-tomcat-$TV.tar.gz -C /opt/tomcat --strip-components=1
sudo sh -c 'rm -rf /opt/tomcat/webapps/*'           # sh -c: root must expand the glob (dir is 700)
sudo chown -R tomcat:tomcat /opt/tomcat
sudo chmod -R u+rwX,g+rX,o-rwx /opt/tomcat

sudo tee /etc/systemd/system/tomcat.service >/dev/null <<'EOF'
[Unit]
Description=Apache Tomcat 9
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=tomcat
Group=tomcat
Environment=JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
Environment=CATALINA_HOME=/opt/tomcat
Environment=CATALINA_BASE=/opt/tomcat
Environment="CATALINA_OPTS=-Xms256m -Xmx512m -XX:+UseG1GC"
EnvironmentFile=-/etc/tomcat/app.env
ExecStart=/opt/tomcat/bin/catalina.sh run
SuccessExitStatus=143
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

# Send Tomcat stdout to a file so the CloudWatch agent can ship it
sudo mkdir -p /etc/systemd/system/tomcat.service.d
sudo tee /etc/systemd/system/tomcat.service.d/logging.conf >/dev/null <<'EOF'
[Service]
StandardOutput=append:/opt/tomcat/logs/catalina.out
StandardError=inherit
EOF

sudo mkdir -p /etc/tomcat && sudo chown root:tomcat /etc/tomcat && sudo chmod 750 /etc/tomcat

# RDS CA bundle (public, safe to bake)
sudo mkdir -p /etc/pki/rds
sudo curl -fsSL -o /etc/pki/rds/us-east-2-bundle.pem https://truststore.pki.rds.amazonaws.com/us-east-2/us-east-2-bundle.pem
sudo chmod 644 /etc/pki/rds/us-east-2-bundle.pem

sudo systemctl daemon-reload && sudo systemctl enable --now tomcat
sleep 10; curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/    # 404 = Tomcat up, nothing deployed
```
**Least-privilege test** (proves the IAM policy, the network path and the grants):
```bash
S=$(aws secretsmanager get-secret-value --region us-east-2 --secret-id lab01/app-private-db/appuser --query SecretString --output text)
MYSQL_PWD=$(jq -r .password <<<"$S") mysql -h $(jq -r .host <<<"$S") -u appuser -e "SELECT COUNT(*) FROM UserDB.Employee;"   # 1
MYSQL_PWD=$(jq -r .password <<<"$S") mysql -h $(jq -r .host <<<"$S") -u appuser -e "DROP TABLE UserDB.Employee;"          # ERROR 1142 denied
unset S
```

### 5.3 Web builder (Nginx)
```bash
sudo dnf install -y nginx amazon-cloudwatch-agent
sudo systemctl enable --now nginx
curl -s -o /dev/null -w "%{http_code}\n" http://localhost/      # 200
```

### 5.4 Clean up (both builders), then create the images
```bash
sudo dnf clean all
sudo sh -c 'rm -rf /tmp/* /var/tmp/*'
sudo find /var/log -type f -exec truncate -s 0 {} \;
rm -f ~/.bash_history && history -c
```
**Select the instance → Actions → Image and templates → Create image** ("No reboot" **unchecked**, tag image and snapshots with `Name` and `Project`):
- `lab01-app-tomcat-ami-v1`: AL2023 + Corretto 17 + Tomcat 9 + CW agent
- `lab01-web-nginx-ami-v1`: AL2023 + nginx + CW agent

When both are **Available**, **terminate both builders**.

---

## Phase 6: Monitoring prerequisites

Do this **before** the app and web tiers, so the first instances already ship logs.

### 6.1 Log groups
**CloudWatch → Log groups → Create** (retention **1 day** for a short lab, or **1 week**; never "Never expire"), tag `Project`:

`/lab01/app/catalina` · `/lab01/app/access` · `/lab01/web/nginx-access` · `/lab01/web/nginx-error` · `/lab01/bootstrap`

### 6.2 CloudWatch agent configs (SSM Parameter Store)
**Systems Manager → Parameter Store → Create parameter**: Standard tier, **String**. The name **must** start with `AmazonCloudWatch-`, because `CloudWatchAgentServerPolicy` only allows that prefix.

**`AmazonCloudWatch-lab01-app`**
```json
{
  "agent": { "metrics_collection_interval": 60, "run_as_user": "root" },
  "metrics": {
    "namespace": "Lab01",
    "append_dimensions": { "AutoScalingGroupName": "${aws:AutoScalingGroupName}", "InstanceId": "${aws:InstanceId}" },
    "aggregation_dimensions": [["AutoScalingGroupName"]],
    "metrics_collected": {
      "mem":  { "measurement": ["mem_used_percent"] },
      "disk": { "measurement": ["used_percent"], "resources": ["/"] }
    }
  },
  "logs": { "logs_collected": { "files": { "collect_list": [
    { "file_path": "/opt/tomcat/logs/catalina.out",               "log_group_name": "/lab01/app/catalina", "log_stream_name": "{instance_id}" },
    { "file_path": "/opt/tomcat/logs/localhost_access_log.*.txt", "log_group_name": "/lab01/app/access",   "log_stream_name": "{instance_id}" },
    { "file_path": "/var/log/lab01-bootstrap.log",                "log_group_name": "/lab01/bootstrap",    "log_stream_name": "app-{instance_id}" }
  ] } } }
}
```

**`AmazonCloudWatch-lab01-web`**
```json
{
  "agent": { "metrics_collection_interval": 60, "run_as_user": "root" },
  "metrics": {
    "namespace": "Lab01",
    "append_dimensions": { "AutoScalingGroupName": "${aws:AutoScalingGroupName}", "InstanceId": "${aws:InstanceId}" },
    "aggregation_dimensions": [["AutoScalingGroupName"]],
    "metrics_collected": {
      "mem":  { "measurement": ["mem_used_percent"] },
      "disk": { "measurement": ["used_percent"], "resources": ["/"] }
    }
  },
  "logs": { "logs_collected": { "files": { "collect_list": [
    { "file_path": "/var/log/nginx/access.log",    "log_group_name": "/lab01/web/nginx-access", "log_stream_name": "{instance_id}" },
    { "file_path": "/var/log/nginx/error.log",     "log_group_name": "/lab01/web/nginx-error",  "log_stream_name": "{instance_id}" },
    { "file_path": "/var/log/lab01-bootstrap.log", "log_group_name": "/lab01/bootstrap",        "log_stream_name": "web-{instance_id}" }
  ] } } }
}
```
The disk metric is published as **`disk_used_percent`**.

---

## Phase 7: App tier

### 7.1 Target group
**EC2 → Target groups → Create**
| Setting | Value |
|---|---|
| Type / name | Instances / `app-private-app-tg` |
| Protocol : port | **TCP : 8080** ⚠️ Double-check. The port **can't be changed** after creation |
| VPC | app-vpc |
| Health check | **HTTP**, path **`/login`**, port traffic-port |
| Advanced | Healthy **3** · Unhealthy **3** · Interval **10s** · Success codes **200-399** |

Don't register targets. After creating: **Attributes → Edit → Deregistration delay 30**, keep **Preserve client IP** on, **Stickiness off**.

> `/login` returns 200 only when the WAR is deployed **and** Spring has started. A TCP check would pass on an empty Tomcat.

### 7.2 Internal NLB 💲
**Load balancers → Create → Network Load Balancer**
| Setting | Value |
|---|---|
| Name / scheme | `app-private-app-nlb` / **Internal** |
| VPC / mappings | app-vpc / 2a → app-private-app-subnet-2a, 2b → app-private-app-subnet-2b |
| Security group | **`app-private-app-lb-sg` only** (can't be added later) |
| Listener | **TCP 8080** → `app-private-app-tg` |

After creating: **Attributes → Edit → ✅ Cross-zone load balancing**. Copy the **DNS name** (for example `app-private-app-nlb-<hash>.elb.us-east-2.amazonaws.com`; internal NLBs have **no** `internal-` prefix). You need it in Phase 8.

### 7.3 App user data (boot script)
Change `VERSION` to the version you deployed to JFrog:
```bash
#!/bin/bash
# lab01 app tier bootstrap: CW agent, DB creds + WAR from JFrog, then start Tomcat
set -euo pipefail
exec > >(tee -a /var/log/lab01-bootstrap.log) 2>&1
echo "=== bootstrap start $(date -Is)"
/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s \
  -c ssm:AmazonCloudWatch-lab01-app || echo "WARN: CloudWatch agent failed to start"

REGION=us-east-2
DB_SECRET=lab01/app-private-db/appuser
JF_SECRET=lab01/jfrog/reader
GROUP_PATH=com/devopsrealtime/dptweb
ARTIFACT=dptweb
VERSION=1.0                     # ← change this to deploy a new app version

get_secret() { aws secretsmanager get-secret-value --region "$REGION" --secret-id "$1" --query SecretString --output text; }

# 1) DB credentials -> /etc/tomcat/app.env (read by systemd, never committed or baked)
DB=$(get_secret "$DB_SECRET")
install -d -m 750 -o root -g tomcat /etc/tomcat
cat > /etc/tomcat/app.env <<EOF
SPRING_DATASOURCE_URL=jdbc:mysql://$(jq -r .host <<<"$DB"):$(jq -r .port <<<"$DB")/$(jq -r .dbname <<<"$DB")?sslMode=REQUIRED
SPRING_DATASOURCE_USERNAME=$(jq -r .username <<<"$DB")
SPRING_DATASOURCE_PASSWORD=$(jq -r .password <<<"$DB")
EOF
chown root:tomcat /etc/tomcat/app.env && chmod 640 /etc/tomcat/app.env
unset DB

# 2) Download the WAR from JFrog and validate it before deploying
JF=$(get_secret "$JF_SECRET")
TMP=$(mktemp /tmp/app.XXXXXX.war)
curl -fsSL --retry 5 --retry-delay 5 \
  -u "$(jq -r .username <<<"$JF"):$(jq -r .token <<<"$JF")" \
  -o "$TMP" "$(jq -r .url <<<"$JF")/$GROUP_PATH/$VERSION/$ARTIFACT-$VERSION.war"
unset JF
SIZE=$(stat -c %s "$TMP")
[ "$SIZE" -gt 1000000 ] || { echo "ERROR: WAR too small ($SIZE bytes)"; exit 1; }
python3 -c 'import sys,zipfile; bad=zipfile.ZipFile(sys.argv[1]).testzip(); sys.exit(1 if bad else 0)' "$TMP" \
  || { echo "ERROR: WAR is not a valid zip"; exit 1; }
rm -rf /opt/tomcat/webapps/ROOT /opt/tomcat/webapps/ROOT.war
install -o tomcat -g tomcat -m 640 "$TMP" /opt/tomcat/webapps/ROOT.war
rm -f "$TMP"
echo "WAR $VERSION deployed ($SIZE bytes)"

# 3) Tomcat stdout -> catalina.out (harmless if already baked into the AMI)
mkdir -p /etc/systemd/system/tomcat.service.d
cat > /etc/systemd/system/tomcat.service.d/logging.conf <<'EOF'
[Service]
StandardOutput=append:/opt/tomcat/logs/catalina.out
StandardError=inherit
EOF
systemctl daemon-reload
systemctl restart tomcat

# 4) Wait until the app answers
code=000
for i in $(seq 1 60); do
  code=$(curl -s -o /dev/null -w '%{http_code}' http://localhost:8080/login || true)
  [ "$code" = "200" ] && break
  sleep 5
done
echo "=== bootstrap end $(date -Is) /login=$code"
```

### 7.4 Launch template
**EC2 → Launch templates → Create**
| Setting | Value |
|---|---|
| Name | `app-private-app-lt` · ✅ Auto Scaling guidance |
| AMI | My AMIs → `lab01-app-tomcat-ami-v1` |
| Type / key | t3.micro / `lab01-key` |
| Subnet | **Don't include** |
| SG | `app-private-app-sg` |
| Tags | `Name=app-private-app-ec2` and `Project=devops-project-01`, each on **Instances + Volumes** |
| Advanced → IAM instance profile | `lab01-ec2-ssm-cw-role` |
| Advanced → Metadata | **V2 only** |
| Advanced → User data | the script from 7.3 |

### 7.5 Auto Scaling group
| Step | Setting |
|---|---|
| 1 | `app-private-app-asg` · template `app-private-app-lt` · version **Latest** |
| 2 | VPC app-vpc · subnets app-private-app-subnet-2a, -2b |
| 3 | Attach to existing target group **`app-private-app-tg`** · ✅ ELB health checks · grace **300s** · ✅ group metrics |
| 4 | Desired 2 / Min 2 / Max 4 · **Target tracking** (*not* predictive): average CPU **50**, warmup **300** |
| 5–6 | Instance maintenance: **Launch before terminating** · tag `Project` |

### ✅ Check (3–5 minutes)
- **Target group → Targets:** 2 × **healthy**.
- **CloudWatch → `/lab01/bootstrap` → `app-i-…`** ends with `WAR <ver> deployed … /login=200`.
- `/lab01/app/catalina` contains `Started ServletInitializer` and `Using generated security password`, and **no `SEVERE`**.

> Don't curl the internal NLB **from a Tomcat instance**. With client IP preservation, a target can't be both client and target (NLB hairpinning), so about 50% of requests time out. Test from Nginx in Phase 8.

---

## Phase 8: Web tier

### 8.1 Target group
`app-private-web-tg`: Instances, **TCP 80**, VPC app-vpc, health check **HTTP `/healthz`**, Healthy **3** · Unhealthy **3** · Interval **10s** · Success code **200**. After creating: deregistration delay **30**, Preserve client IP **on**, Stickiness **off**.

> `/healthz` is answered by Nginx itself. **Web health must not depend on the app tier**; otherwise one app outage would make the web ASG kill healthy Nginx instances.

### 8.2 Public NLB 💲
`app-public-web-nlb`, **Internet-facing**, app-vpc, mappings **app-public-lb-subnet-2a / -2b**, SG **`app-public-lb-sg` only**, listener **TCP 80 → `app-private-web-tg`**. After creating: ✅ **Cross-zone load balancing**. Copy its DNS name.

### 8.3 Web user data
Set `APP_NLB` to the internal NLB's DNS name from 7.2:
```bash
#!/bin/bash
# lab01 web tier bootstrap: CW agent + Nginx reverse proxy -> internal app NLB
set -euo pipefail
exec > >(tee -a /var/log/lab01-bootstrap.log) 2>&1
echo "=== bootstrap start $(date -Is)"
/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s \
  -c ssm:AmazonCloudWatch-lab01-web || echo "WARN: CloudWatch agent failed to start"

APP_NLB=<INTERNAL_APP_NLB_DNS_NAME>
APP_PORT=8080

# Nginx resolves upstream names once at start-up: make sure DNS answers first
for i in $(seq 1 30); do getent hosts "$APP_NLB" >/dev/null && break; sleep 2; done

cat > /etc/nginx/nginx.conf <<'EOF'
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log notice;
pid /run/nginx.pid;
include /usr/share/nginx/modules/*.conf;

events { worker_connections 1024; }

http {
    log_format main '$remote_addr - [$time_local] "$request" $status $body_bytes_sent '
                    '"$http_user_agent" rt=$request_time urt=$upstream_response_time ua=$upstream_addr';
    access_log /var/log/nginx/access.log main;

    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    sendfile      on;
    keepalive_timeout 65;
    server_tokens off;

    upstream app_backend {
        server __APP_NLB__:__APP_PORT__;
        keepalive 16;
    }

    server {
        listen 80 default_server;
        server_name _;

        # Web-tier health check: answered by Nginx itself, never proxied
        location = /healthz {
            access_log off;
            default_type text/plain;
            return 200 "ok\n";
        }

        location / {
            proxy_pass http://app_backend;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_set_header Host              $host;
            proxy_set_header X-Real-IP         $remote_addr;
            proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_connect_timeout 5s;
            proxy_read_timeout    30s;
        }
    }
}
EOF
sed -i -e "s/__APP_NLB__/$APP_NLB/" -e "s/__APP_PORT__/$APP_PORT/" /etc/nginx/nginx.conf

nginx -t
systemctl enable nginx
systemctl restart nginx

# Report only; the web tier must not fail because the app tier is down
code=000
for i in $(seq 1 12); do
  code=$(curl -s -o /dev/null -w '%{http_code}' http://localhost/login || true)
  [ "$code" = "200" ] && break; sleep 5
done
echo "=== bootstrap end $(date -Is) /healthz=$(curl -s -o /dev/null -w '%{http_code}' http://localhost/healthz) /login(via app)=$code"
```

### 8.4 Launch template
`app-private-web-lt`: AMI `lab01-web-nginx-ami-v1`, t3.micro, `lab01-key`, no subnet, SG `app-private-web-sg`, tags `Name=app-private-web-ec2` and `Project`, each on Instances + Volumes, profile `lab01-ec2-ssm-cw-role`, IMDSv2 only, user data from 8.3.

### 8.5 Auto Scaling group
`app-private-web-asg`: template version **Latest**, subnets **app-private-web-subnet-2a / -2b**, target group **`app-private-web-tg`**, ✅ ELB health checks, grace **120s**, group metrics on, 2/2/4, **target tracking** CPU 50 with warmup **120**, **Launch before terminating**, tag `Project`.

---

## Phase 9: Verification

From anywhere on the internet (for example the workstation):
```bash
WEB=<PUBLIC_WEB_NLB_DNS_NAME>
curl -s -o /dev/null -w "healthz: %{http_code}\n" http://$WEB/healthz              # 200 (Nginx alone)
curl -sI -H "Accept: text/html" http://$WEB/ | grep -iE "^HTTP|^location"          # 302 → http://$WEB/login
curl -s http://$WEB/login | grep -io "<title>.*</title>"                            # Please sign in
```
- Without `Accept: text/html`, `curl -I /` returns **401**. Spring Security sends non-browser clients a Basic-auth challenge instead of a redirect.
- In a browser, `http://<WEB>/` redirects to Spring Security's **"Please sign in"** page.

| Where | Expect |
|---|---|
| Both target groups | 2/2 healthy |
| `/lab01/bootstrap` | 4 streams (`app-i-…` × 2, `web-i-…` × 2), each ending in `=200` |
| `/lab01/web/nginx-access` | your real public IP as the client (client IP preservation); `ua=` alternating between the two internal NLB IPs |
| CloudWatch Metrics → **Lab01** | `mem_used_percent` and `disk_used_percent` per ASG |

**Logs Insights** on `/lab01/web/nginx-access`:
```
parse @message /ua=(?<upstream>\S+)/
| stats count() by upstream
```

---

## Phase 10: Drills

Run a traffic loop on the workstation during each drill:
```bash
WEB=<PUBLIC_WEB_NLB_DNS_NAME>
while true; do printf "%s " "$(date +%T)"; curl -s -o /dev/null -m 3 -w "%{http_code}\n" -H "Accept: text/html" http://$WEB/login; sleep 1; done | tee ~/drill.log
# afterwards:
echo "total: $(wc -l < ~/drill.log)  failed: $(grep -cE ' (000|5[0-9][0-9])$' ~/drill.log)"
```

### Drill A: Planned replacement (instance refresh): expect 0 errors
Start the loop, then **ASG → Instance refresh → Start**: **Launch before terminating** (min 100 / max 110–150), warmup 300 (app) or 120 (web), Skip matching off.
- **Result in the first build:** 1,215 requests, **0 errors**. The ASG deregisters, drains (30s) and then terminates.

### Drill B: Unplanned failure (self-healing)
Start the loop, then **terminate one `app-private-app-ec2`** in the Console.
- **Result in the first build:** **4 × `000`** within about 23 seconds, while the NLB detected the dead target (3 × 10s health checks). The ASG launched a replacement about 2 minutes later, when its EC2 health check noticed.
- **Lesson:** unplanned failures can only be made shorter (faster health checks, Nginx retries), never invisible.

### Drill C: "Login fails at random" (sessions vs load balancing)
1. Find each Tomcat's generated password with **Logs Insights** on `/lab01/app/catalina`:
   ```
   filter @message like /generated security password/
   | fields @timestamp, @logStream, @message | sort @timestamp desc
   ```
   The user is always `user`.
2. Log in from the browser several times. You'll see a mix of success, **"Bad credentials"** and **403**.
3. Trace it with `/lab01/web/nginx-access` (the `ua=` field) and `/lab01/app/access` (`@logStream` = Tomcat instance). Consecutive requests land on **different Tomcats**, and the session, CSRF token and password exist only in one Tomcat's memory.
4. **Lab fix:** go to **Target group → Attributes → ✅ Stickiness (source IP)** on **both** target groups. Login then works consistently with one Tomcat's password.
5. **Trade-offs:**
   - Source-IP affinity can reset after idle time.
   - Users behind one IP all hit one server.
   - Sessions still die with their instance.

   The real fix is **shared sessions** (Spring Session + Redis/JDBC) or an **ALB with cookie stickiness**.
6. **Turn stickiness off again** when you're done.

> The app's own `/login` and `/register` pages (backed by the `Employee` table) are unreachable, because Spring Security owns `/login`. Fixing that is application work (a `SecurityFilterChain` that permits them).

### Drill D: Stickiness increases the blast radius
With stickiness **on**, find which Tomcat the loop is pinned to (Logs Insights `stats count() by @logStream` on `/lab01/app/access`), keep the loop running, and terminate **that** instance. Expect a solid run of failures (instead of ~25% scattered errors), and a browser session that's logged out.

### Drill E: RDS Multi-AZ failover
From the workstation or bastion (both are in subnets that `app-private-db-sg` allows):
```bash
read -rp  "DB user: " DBU
read -rsp "DB password: " MYSQL_PWD; echo; export MYSQL_PWD
DB=<RDS_ENDPOINT>
while true; do printf "%s " "$(date +%T)"; mysql -h $DB -u "$DBU" --connect-timeout=2 --ssl-mode=REQUIRED -N -e "select @@hostname" 2>&1 | tail -1; sleep 1; done | tee ~/failover.log
```
Then go to **RDS → app-private-db-mysql → Actions → Reboot → ✅ Reboot with failover**. Watch the hostname change after a short outage (typically 30–90s). The endpoint name stays the same, while `dig +short $DB` changes. Check **Logs & events** and the primary AZ.

---

## Releasing a new app version
1. In the repo, make the code change and **bump `<version>`** in `pom.xml` (for example 1.0 → 1.1). Then run `mvn -B clean verify` and check the WAR (4.3).
2. `mvn -B deploy -DskipTests`, then commit and push.
3. **Launch template → Actions → Modify template (create new version)**: change only `VERSION=` in the user data.
4. **ASG → Instance refresh** (launch before terminating). Nobody SSHes in; every server is replaced and stays identical.

---

## Optional: alarms
These weren't built in the first run.
1. Create SNS topic `lab01-alerts` with an email subscription, and confirm the email.
2. Add a metric filter on `/lab01/app/catalina`: pattern `SEVERE` → `Lab01/AppSevereCount` (value 1, default 0).
3. Create the alarms, with missing data treated as good:

| Alarm | Metric | Condition |
|---|---|---|
| app/web TG unhealthy hosts | NetworkELB `UnHealthyHostCount` | Max ≥ 1, 2 of 2 × 1 min |
| app TG no healthy hosts | `HealthyHostCount` | Min < 1, 1 × 1 min |
| app severe errors | `Lab01/AppSevereCount` | Sum ≥ 1 in 5 min |
| app memory | `Lab01 mem_used_percent` (ASG) | Avg > 85, 3 × 1 min |
| RDS CPU / storage | `CPUUtilization` / `FreeStorageSpace` | > 80% for 2 × 5 min / < 2 GiB |

---

## Teardown
Delete in this order; dependencies block deletion otherwise. Check that each step has finished before the next.

1. **ASGs:** delete `app-private-web-asg` and `app-private-app-asg`. This terminates their instances.
2. **Load balancers:** delete `app-public-web-nlb` and `app-private-app-nlb`. Then delete both **target groups**.
3. **Launch templates:** delete `app-private-web-lt` and `app-private-app-lt`.
4. **EC2:** terminate the bastion and the workstation.
5. **AMIs:** deregister both, then delete their **snapshots** (EC2 → Snapshots, filter by `Project`).
6. **RDS:** delete `app-private-db-mysql` (skip the final snapshot for a lab; the `rds!` secret is deleted with it). Then delete the DB subnet group.
7. **Secrets Manager:** delete `lab01/app-private-db/appuser` and `lab01/jfrog/reader`. They're scheduled for deletion; a 7-day minimum is fine.
8. **CloudWatch:** delete the 5 `/lab01/*` log groups (and alarms or SNS, if created). **SSM:** delete both `AmazonCloudWatch-lab01-*` parameters.
9. **TGW:** delete both **attachments**. Once they're gone, delete `lab01-tgw`.
10. **NAT gateways:** delete both, wait for **Deleted**, then **release both Elastic IPs** (they bill while unattached).
11. **VPCs:** delete `app-vpc` and `mgmt-vpc`. This also removes subnets, route tables, IGWs (detach first if prompted) and SGs.
12. **IAM:** delete role `lab01-ec2-ssm-cw-role`. **Key pair:** delete `lab01-key`, plus the local `.pem` if you won't rebuild.
13. **Outside AWS:** revoke the SonarCloud token, the JFrog identity token and the GitHub deploy key.

**Final check:**
- **Resource Groups & Tag Editor**: search all resource types in us-east-2 with tag `Project=devops-project-01`. It should find nothing.
- **Billing → Cost Explorer** the next day.

---

## Troubleshooting
Everything here happened during the first build. The steps above already include the fixes.

| Symptom | Cause | Fix |
|---|---|---|
| Maven: `'dependencies.dependency.version' for mysql:mysql-connector-java:jar is missing` | Driver renamed; Boot ≥ 2.7.8 only manages `com.mysql:mysql-connector-j` | 4.3 b |
| All URLs return **404** after deployment; `SEVERE … More than one fragment with the name [org_apache_jasper_el]` | `tomcat-jasper` bundled in `WEB-INF/lib` | `<scope>provided</scope>` (4.3 c) |
| Targets unhealthy, ASG replaces instances every ~6 min | Target group created on port **80** instead of 8080 (immutable) | Recreate the target group: detach from ASG → delete listener → delete TG → create TCP 8080 → new listener → reattach |
| ASG activity: `One or more target groups not found` | ASG still references a deleted target group's ARN | ASG → Integrations → Load balancing → remove the old one, add the new one |
| ASG didn't replace unhealthy instances right after attaching a target group | The attachment stays **"Added"** until the first target is healthy, and only then is it **"InService"** | Expected safety behaviour |
| JFrog: TLS certificate mismatch | `JF` contained an email (`https://me@x.y.jfrog.io`) | `JF=https://<JFROG_NAME>.jfrog.io` |
| JFrog: 404 | `JF` included the repo path | Server root only; the pom adds `/artifactory/<repo>` |
| Downloaded WAR is 0 bytes | Silent download problem | `curl -fsSL` plus the size and zip checks in the boot script |
| MySQL `ERROR 1045` for `appuser` | Password in the DB ≠ password in the secret | `ALTER USER 'appuser'@'172.32.%' IDENTIFIED BY '<secret value>'` (create it from the secret, 3.4) |
| MySQL `ERROR 1142` | Logged in, but no privilege. **Expected** for DROP as `appuser` | (n/a) |
| MySQL `ERROR 2026` SSL | CA bundle missing on that host | Download `us-east-2-bundle.pem` |
| `sudo rm -rf /opt/tomcat/webapps/*` deletes nothing | Your shell expands the glob and can't read the 700 directory | `sudo sh -c 'rm -rf /opt/tomcat/webapps/*'` |
| Secrets Manager "select database" list is empty | RDS still **modifying** (Multi-AZ conversion) | Wait for **Available** |
| SonarCloud gate **Passed** with SQL injection present | "Sonar way" evaluates **new code** only | Look at Overall Code |
| `curl -I` returns 401 instead of 302 | Spring Security answers non-browser clients with Basic auth | Add `-H "Accept: text/html"` |
| `GET /login////` returns 500 | Spring's StrictHttpFirewall rejects `//` | Expected |
| 403 Whitelabel page on login | CSRF/session from another Tomcat, or a resubmitted old form | Drill C; reload the login page before submitting |
| Scaling policy shows as `PredictiveScaling` | Created under "Predictive" | Delete it; create **Dynamic → Target tracking** |
| curl to the internal NLB from a Tomcat instance times out ~50% | NLB hairpinning with client IP preservation | Test from Nginx instead |
| AWS CLI: `Token has expired` (SSO) | SSO session expired | `aws sso login --profile <PROFILE>` |

---

## Cost
On-demand prices in us-east-2. Approximate.

| Item | $/hour |
|---|---|
| RDS db.t3.medium Multi-AZ | ~0.136 |
| 2 × TGW attachments | 0.100 |
| 2 × NAT gateways (+ data) | 0.090 |
| 2 × NLB | ~0.045 |
| 4 × t3.micro (ASGs) + bastion | ~0.052 |
| Workstation t3.medium | ~0.042 |
| Public IPv4 addresses | ~0.020 |
| Storage, secrets, logs, metrics | ~0.02 |
| **Total** | **≈ $0.50–0.55/hour (~$12–13/day)** |

**Pausing overnight:** stop RDS (Actions → Stop temporarily, max 7 days), stop the bastion and workstation, set both ASGs to 0/0/0, and optionally delete the NAT gateways (keep the EIPs) and TGW attachments, then recreate them. Routes recover by themselves for the TGW; NAT routes must point to the new NAT IDs. **Tear down completely** if the break is longer than a day or two.
