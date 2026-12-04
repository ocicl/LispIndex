# Cloud: Storage

3 libraries

---

## cl-dropbox

**System Name:** `cl-dropbox`

**Purpose:** Common Lisp client for the Dropbox API.

**Why Use It:**
- **Cloud Integration**: Access Dropbox cloud storage from Lisp applications
- **OAuth Support**: OAuth authentication for secure API access
- **File Operations**: Upload, download, and manage files in Dropbox

**Best For:** Cloud storage integration, file synchronization, backup systems.

**Note:** Serial components by Jose Pereira.

**ocicl recipes:** [cl-dropbox](https://github.com/ocicl/cl-dropbox/blob/master/README.org)

**ocicl registry names:** `cl-dropbox`

---


## cl-s3

**System Name:** `cl-s3`

**Purpose:** Amazon S3 Web Service client interface for object storage.

**Why Use It:**
- **Full S3 API**: All API calls with all options
- **REST Interface**: Uses S3 REST API
- **Authentication**: Proper S3 authorization
- **MD5 Validation**: Optional integrity checking
- **Keep-alive**: Efficient connection handling via S-HTTP-CLIENT
- **Portable**: Works across CL implementations via S-SYSDEPS

**Best For:** Cloud storage, backups, static file hosting, distributed storage.

**Note:** LLGPL. Written by Sven Van Caekenberghe. Documented public API.

**ocicl recipes:** [cl-s3](https://github.com/ocicl/cl-s3/blob/master/README.org)

**ocicl registry names:** `cl-s3`

---


## zs3

**System Name:** `zs3`

**Purpose:** A Common Lisp library for working with Amazon's Simple Storage Service (S3) and CloudFront content delivery service.

**Why Use It:**
- **Amazon S3**: Complete S3 API client
- **CloudFront**: CloudFront distribution management
- **Bucket Operations**: Create, delete, list buckets
- **Object Storage**: Upload, download, delete objects
- **ACL Management**: Access control lists
- **Lifecycle Policies**: Object lifecycle management
- **Drakma HTTP**: HTTP client integration
- **BSD License**: Permissive licensing

**Best For:** Cloud applications using AWS S3 for object storage or CloudFront for content delivery.

**ocicl recipes:** [zs3](https://github.com/ocicl/zs3/blob/master/README.org)

**ocicl registry names:** `zs3`

---
