An '''Amazon Machine Image''' ('''AMI''') is a special type of [[virtual appliance]] that is used to create a [[virtual machine]] within the [[Amazon Elastic Compute Cloud|Amazon EC2]]. It serves as the basic unit of deployment for services delivered using EC2.<ref>{{cite web|url=http://aws.amazon.com/ec2/#functionality|title=Amazon EC2 Functionality|author=Amazon}}</ref>

## Contents 

Like all [[virtual appliance]]s, the main component of an AMI is a read-only filesystem image that includes an operating system (e.g., [[Linux]], [[Unix]], or [[Windows]]) and any additional software required to deliver a service or a portion of it.<ref>{{cite web|url=http://docs.amazonwebservices.com/AmazonEC2/gsg/2006-06-26/creating-an-image.html|title=Creating an Image|author=Amazon|access-date=2009-03-27|archive-url=https://web.archive.org/web/20090403045744/http://docs.amazonwebservices.com/AmazonEC2/gsg/2006-06-26/creating-an-image.html|archive-date=2009-04-03|dead-url=yes|df=}}</ref>

An AMI includes the following:
* A template for the root volume for the instance (for example, an operating system, an application server, and applications)
* Launch permissions that control which AWS accounts can use the AMI to launch instances
* A block device mapping that specifies the volumes to attach to the instance when it's launched
The AMI filesystem is compressed, encrypted, signed, split into a series of 10&nbsp;MB chunks and uploaded into [[Amazon S3]] for storage. An XML manifest file stores information about the AMI, including name, version, architecture, default kernel id, decryption key and digests for all of the filesystem chunks.

An AMI does not include a kernel image, only a pointer to the default kernel id, which can be chosen from an approved list of safe kernels maintained by Amazon and its partners (e.g., [[Red Hat]], [[Canonical Ltd.|Canonical]], [[Microsoft]]). Users may choose kernels other than the default when booting an AMI.<ref>[http://aws.amazon.com/blogs/aws/new-ec2-feature/ AWS Blog post announcing EC2 User Selectable Kernels]</ref>

## Operating systems 

When it launched in August 2006, the EC2 service offered [[Linux]] and later [[Sun Microsystems]]' [[OpenSolaris]] and [[Solaris (operating system)|Solaris Express Community Edition]]. In October 2008, EC2 added the [[Windows Server 2003]] and [[Windows Server 2008]] operating systems to the list of available [[operating system]]s. As of December 2010, it has also been reported to run [[FreeBSD]];<ref>[http://www.daemonology.net/freebsd-on-ec2/ FreeBSD on EC2 status]. Daemonology.net. Retrieved on 2013-08-09.</ref> in March 2011, [[NetBSD]] AMIs became available.<ref>[http://blog.netbsd.org/tnf/entry/netbsd_now_runs_under_amazon NetBSD Blog]. Blog.netbsd.org (2011-03-13). Retrieved on 2013-08-09.</ref> In November 2012, [[Windows Server 2012]] support was added.
=## Amazon Linux AMI =
Amazon has their own [[Linux distribution]] [[Amazon Linux 2]] based on [[Red Hat Enterprise Linux]]. This offering has been in production since September 2011, and in development since 2010.
## Types of images 

* '''Public''': an AMI that can be used by anyone.
* '''Paid''': a for-pay AMI that is registered with Amazon DevPay and can be used by anyone who subscribes for it. DevPay allows developers to mark-up Amazon's usage fees and optionally add monthly subscription fees.
* '''Shared''': a private AMI that can only be used by Amazon EC2 users who are allowed access to it by the developer.

## See also
* [[AWS SageMaker]] | [[AWS Lambda]]
* [[AWS EC2]] | [[AWS Elastic Inference]]
* [[AWS Graviton 2]] | [[AWS Inferentia]]
