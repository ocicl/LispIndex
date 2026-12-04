# Cloud: Platforms

3 libraries

---

## cl-azure

**System Name:** `cl-azure`

**Purpose:** Access Microsoft Windows Azure cloud services from Common Lisp.

**Why Use It:**
- **Blob Storage**: List containers, upload/download blobs, manage Azure blob storage
- **Table and Queue Storage**: Access Azure tables and queues
- **Service Bus**: Brokered messaging with send/receive queue messages
- **Management API**: List and manage hosted services via Management API with certificate auth
- **Media Services**: Experimental support for Azure Media Services API

**Best For:** Cloud applications using Azure, hybrid cloud solutions, Azure storage access, and managing Azure resources from Lisp.

**Note:** License unspecified. Proof-of-concept implementation. Requires Azure account credentials. PFX certificate needed for Management API. Christmas 2010/2011 holiday project.

**ocicl recipes:** [cl-azure](https://github.com/ocicl/cl-azure/blob/master/README.org)

**ocicl registry names:** `cl-azure`

---


## cl-openstack-client

**System Name:** `cl-openstack-client`

**Purpose:** A Common Lisp client for OpenStack services.

**Upstream:** [Project source](https://opendev.org/x/cl-openstack-client)

**ocicl recipes:** [cl-openstack-client](https://github.com/ocicl/cl-openstack-client/blob/master/README.org)

---


## trivial-openstack

**System Name:** `trivial-openstack`

**Purpose:** A simple OpenStack REST client/library implemented in Common Lisp.

**Why Use It:**
- **OpenStack REST Client**: Simple client library for the OpenStack REST API
- **Keystone Auth**: `authenticate` obtains a token and service endpoints
- **Nova Compute**: Lists, creates and deletes servers and manages floating IPs and default security group rules
- **Glance Images**: Lists available images and Nova flavors

**Best For:** Best for scripting basic OpenStack administration from Common Lisp.

**Upstream:** [Project source](https://github.com/zodmaner/trivial-openstack)

**ocicl recipes:** [trivial-openstack](https://github.com/ocicl/trivial-openstack/blob/master/README.org)

**ocicl registry names:** `trivial-openstack`

---
