An '''Amazon Machine Image''' ('''AMI''') is a special type of [[virtual appliance]] that is used to create a [[virtual machine]] within the [[Amazon Elastic Compute Cloud|Amazon EC2]]. It serves as the basic unit of deployment for services delivered using EC2.

## Contents 

Like all [[virtual appliance]]s, the main component of an AMI is a read-only filesystem image that includes an operating system (e.g., [[Linux]], [[Unix]], or [[Windows]]) and any additional software required to deliver a service or a portion of it.

An AMI includes the following:
* A template for the root volume for the instance (for example, an operating system, an application server, and applications)
* Launch permissions that control which AWS accounts can use the AMI to launch instances
* A block device mapping that specifies the volumes to attach to the instance when it's launched
The AMI filesystem is compressed, encrypted, signed, split into a series of 10&nbsp;MB chunks and uploaded into [[Amazon S3]] for storage. An XML manifest file stores information about the AMI, including name, version, architecture, default kernel id, decryption key and digests for all of the filesystem chunks.

An AMI does not include a kernel image, only a pointer to the default kernel id, which can be chosen from an approved list of safe kernels maintained by Amazon and its partners (e.g., [[Red Hat]], [[Canonical Ltd.|Canonical]], [[Microsoft]]). Users may choose kernels other than the default when booting an AMI.
## Operating systems 

When it launched in August 2006, the EC2 service offered [[Linux]] and later [[Sun Microsystems]]' [[OpenSolaris]] and [[Solaris (operating system)|Solaris Express Community Edition]]. In October 2008, EC2 added the [[Windows Server 2003]] and [[Windows Server 2008]] operating systems to the list of available [[operating system]]s. As of December 2010, it has also been reported to run [[FreeBSD]] in March 2011, [[NetBSD]] AMIs became available. In November 2012, [[Windows Server 2012]] support was added.
### Amazon Linux AMI
Amazon has their own [[Linux distribution]] [[Amazon Linux 2]] based on [[Red Hat Enterprise Linux]]. This offering has been in production since September 2011, and in development since 2010.
## Types of images 

* '''Public''': an AMI that can be used by anyone.
* '''Paid''': a for-pay AMI that is registered with Amazon DevPay and can be used by anyone who subscribes for it. DevPay allows developers to mark-up Amazon's usage fees and optionally add monthly subscription fees.
* '''Shared''': a private AMI that can only be used by Amazon EC2 users who are allowed access to it by the developer.

## See also
* [[AWS SageMaker]] | [[AWS Lambda]]
* [[AWS EC2]] | [[AWS Elastic Inference]]
* [[AWS Graviton]] | [[AWS Inferentia]]
