# Cloud: AWS

11 libraries

---

## aws-foundation

**System Name:** `aws-foundation`

**Purpose:** Foundation library for interfacing with Amazon AWS services.

**Why Use It:**
- **AWS Access**: Common Lisp interface to AWS services
- **Cognito Support**: Access AWS Cognito
- **Transcribe Support**: Access AWS Transcribe
- **AWS4 Signing**: Handles AWS Signature Version 4 authentication
- **JSON Responses**: Handles JSON response decoding

**Best For:** Applications integrating with AWS services like Cognito, Transcribe, etc.

**ocicl recipes:** [aws-foundation](https://github.com/ocicl/aws-foundation/blob/master/README.org)

**ocicl registry names:** `aws-foundation`

---


## aws-sdk-lisp

**System Name:** `aws-sdk`

**Purpose:** Comprehensive AWS SDK for Common Lisp with support for many AWS services.

**Why Use It:**
- **Complete SDK**: Full-featured AWS SDK for Common Lisp
- **Many Services**: Individual systems for each AWS service (SNS, S3, EC2, etc.)
- **Credential Management**: Multiple credential configuration methods
- **Session Management**: Proper session handling
- **Active Development**: Ongoing development and service additions

**Best For:** Applications requiring comprehensive AWS integration across multiple services.

**Note:** Alpha quality - APIs likely to change.

**ocicl recipes:** [aws-sdk-lisp](https://github.com/ocicl/aws-sdk-lisp/blob/master/README.org)

**ocicl registry names:** `aws-sdk`

---


## aws-sign4

**System Name:** `aws-sign4`

**Purpose:** Implementation of Amazon Web Services Signature Version 4 signing.

**Why Use It:**
- **AWS Signing**: Sign AWS requests with Signature Version 4
- **HTTP Client Agnostic**: Not tied to specific HTTP client
- **Presigned URLs**: Create presigned S3 URLs for temporary access
- **Test Suite**: Passes all Amazon test suite tests
- **Portable**: Tested on ABCL, ACL, CCL, CLISP, SBCL
- **S3 Presigning**: Generate time-limited S3 download URLs

**Best For:** Applications needing low-level AWS request signing or S3 presigned URL generation.

**ocicl recipes:** [aws-sign4](https://github.com/ocicl/aws-sign4/blob/master/README.org)

**ocicl registry names:** `aws-sign4`

---


## cl-cognito

**System Name:** `cl-cognito`

**Purpose:** Amazon Cognito utilities for authentication and user management.

**Why Use It:**
- **AWS integration**: Direct interface to Amazon Cognito service
- **Crypto support**: Built-in HMAC signing with Ironclad
- **JSON handling**: Easy data interchange with cl-json-helper

**Best For:** AWS applications requiring user authentication, identity management, and secure API access with Cognito.

**Note:** BSD license. Version 2.4. Depends on aws-foundation and ironclad.

**ocicl recipes:** [cl-cognito](https://github.com/ocicl/cl-cognito/blob/master/README.org)

**ocicl registry names:** `cl-cognito`

---


## cl-ses4

**System Name:** `cl-ses4`

**Purpose:** Amazon SES client using Signature Version 4.

**Why Use It:**
- **AWS SES Integration**: Send emails via Amazon Simple Email Service
- **Signature v4**: Modern AWS authentication (v3 deprecated)
- **Raw Email Support**: Send both simple and raw MIME emails
- **Standalone Binary**: Can be built as command-line tool
- **PHP mail() Compatible**: Works as PHP sendmail replacement
- **Region Support**: Multi-region SES endpoint configuration

**Best For:** Transactional email, AWS integration, email sending infrastructure.

**Note:** Public Domain (UNLICENSE). Requires AWS credentials.

**ocicl recipes:** [cl-ses4](https://github.com/ocicl/cl-ses4/blob/master/README.org)

**ocicl registry names:** `cl-ses4`

---


## hh-aws

**System Name:** `hh-aws`

**Purpose:** Library for accessing Amazon Web Services APIs (S3, SimpleDB, EC2, SQS).

**Why Use It:**
- **Multiple AWS Services**: S3 storage, SimpleDB database, EC2 compute, SQS message queues
- **REST-Based**: Uses REST APIs rather than SOAP for simplicity
- **Configurable Credentials**: Generic credentials system supporting custom authentication methods
- **File-Based Credentials**: Default support for ~/.aws/access-key-id and ~/.aws/secret-key files
- **Legacy Service Support**: Access to older AWS API versions still in use

**Best For:** AWS integration, cloud storage (S3), cloud computing (EC2), message queues (SQS), SimpleDB access.

**Note:** Uses older AWS API versions - may need updates. MIT license.

**ocicl recipes:** [hh-aws](https://github.com/ocicl/hh-aws/blob/master/README.org)

**ocicl registry names:** `hh-aws`

---


## ec2

**System Name:** `ec2`

**Purpose:** Common Lisp EC2 Package.

**Why Use It:**
- **AWS EC2**: Control Amazon EC2 instances programmatically
- **Comprehensive API**: AMI, instance, volume, snapshot management
- **CloudWatch**: Monitoring and metrics integration
- **Load Balancing**: ELB integration for load balancer management
- **Security Groups**: Firewall rule management
- **Signature Support**: AWS signature versions for authentication

**Best For:** Automating AWS EC2 infrastructure management from Common Lisp.

**Note:** Licensed under MIT. Author: David E. Young.

**ocicl recipes:** [ec2](https://github.com/ocicl/ec2/blob/master/README.org)

**ocicl registry names:** `ec2`

---


## ec2-price-finder

**System Name:** `ec2-price-finder`

**Purpose:** Quickly find the cheapest EC2 instance across regions.

**Why Use It:**
- **Price Comparison**: Compare EC2 instance pricing across different regions
- **Web Interface**: Built-in web server with Hunchentoot and Spinneret
- **CSV Data**: Reads and parses EC2 pricing data from CSV files
- **Real-time Search**: Interactive web UI for finding best pricing options

**Best For:** AWS cost optimization, finding cheapest EC2 instances for your workload requirements.

**Note:** Licensed under BSD-3-Clause. Author: Chaitanya Gupta.

**ocicl recipes:** [ec2-price-finder](https://github.com/ocicl/ec2-price-finder/blob/master/README.org)

**ocicl registry names:** `ec2-price-finder`

---


## elb-log

**System Name:** `elb-log`

**Purpose:** ELB log manager for Common Lisp.

**Why Use It:**
- **AWS Integration**: Download and parse AWS Elastic Load Balancer logs from S3 using zs3
- **Log Parsing**: Parse ELB log format with cl-ppcre regex support
- **Timestamp Handling**: Uses local-time for log timestamp parsing
- **Structured Data**: Provides struct-based representation of log entries
- **Syntax Extensions**: Leverages cl-syntax for cleaner code with interpolation and annotations
- **Testing**: Includes cl-annot-prove for integrated testing

**Best For:** Applications that need to analyze AWS Elastic Load Balancer access logs programmatically.

---


## dyna

**System Name:** `dyna`

**Purpose:** Dyna is an AWS DynamoDB ORM for Common Lisp.

**Why Use It:**
- **DynamoDB ORM**: An AWS DynamoDB ORM for Common Lisp
- **CLOS Tables**: Tables are CLOS classes using the `<dyna-table-class>` metaclass with hash and range key slots
- **Simple Operations**: `save-dyna` and `find-dyna` store and fetch instances
- **Low-Level API**: Also exposes low-level calls such as `put-item` and `get-item`

**Best For:** Storing and fetching CLOS objects in AWS DynamoDB.

**Upstream:** [Project source](https://github.com/Rudolph-Miller/dyna)

**ocicl recipes:** [dyna](https://github.com/ocicl/dyna/blob/master/README.org)

---


## zaws

**System Name:** `zaws`

**Purpose:** Amazon Web Service access from Common Lisp.

**Why Use It:**
- **AWS Interfaces**: Library for writing interfaces to Amazon Web Services
- **Request Handling**: Creates and authenticates requests and processes responses

**Best For:** Best for building your own AWS service clients in Lisp.

**Note:** The README warns the project is half-baked and recommends waiting.

**Upstream:** [Project source](https://github.com/xach/zaws)

**ocicl recipes:** [zaws](https://github.com/ocicl/zaws/blob/master/README.org)

**ocicl registry names:** `zaws`

---
