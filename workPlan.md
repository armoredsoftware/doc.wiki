# Work Plan Outline

## Architecture ##

Infrastructure for building armor.  What are the bubbles.  What an we use from Zen and OpenStack?  What can we use from TRP? 

### Communication ###

Infrastructure for communication among components

#### TCP/IP, XenStore ####

* `vchan`, cloud haskell base

### Virtual Machines ###

* Standard VM base for Armor components
* One VM, platform of VMs, mix of the two

### Migration ###

* Standard mechanisms for migration

---

## Measurement ##

Mechanisms for discovering behavior of running components both
internal and external to the Amror 

### Hosted applications (Java) ###

### Traditional applications (C,C++) ###

### Environment ###

#### With trust infrastructure ####

#### Without trust infrastructure ####

### Information ###

Collection of things defined at the information level rather than the mechanism level 

* How aware of the application will the mreasurer be?
* How do I get from measuring variables to assessments of how things
  are going? 
* At what point does measurement hand off to attestation? 

#### What will attestation ask of the measurer? ####

---

## Attestation ##

Delivering assured information describing the target

### Language for trust ###

Evidence, appraisal, attestation

#### Definition  #####

#### Interpretation  ####

#### Verification  ####

### vTPM infrastructure ###

#### Roots of trust ####

#### Build, run, tear down  ####

### Migration  ###

---

###Demonstrations ##

Basic demonstrations getting to a basic system by the end of summer 2014.

### Demonstration 1:

This is an exceptionally naïve appraisal that uses a traditional asymmetric key, *k*, rather than an AIK or EK for signing and assumes the appraiser has a public key for the target’s TPM.  

1. Appraiser sends a request *<d,n>* to an attestation agent for PCRs
	* *d* - desired PCRs
	* *n* - nonce
1. Attestation agent creates a quote *sign{q,n}{k}*
1. Attestation returns the quote
1. Appraiser checks the returned evidence
	* checks the signature
	* checks the nonce
	* checks PCR values
1. Provide an argument for correctness

#### Assumptions:

* Every VM has an associated assymetric key, *k*, whose public key is known to other VMs.
* Every VM has a known communication path to every other VM.

### Demonstration 2:

This continues to be naïve, but uses an attestation protocol and
returns an evidence package.  The evidence package integrity is
guaranteed and linked to the quote by the hash returned in the quote. The quote is used to evaluate the data and the data in turn used to evaluate the target system.

1. Appraiser sends a request *<d,n>* to an attestation agent for PCRs
	* *d* - desire evidence
	* *n* - nonce
1. Appraiser selects a protocol based on *d*
1. Attestation agent executes the protocol
	* Gather evidence, *e*, from application
	* Creates an evidence package, *sign{\<e,n\>}{k}*
	* Creates a quote *sign{q,#\<e,n\>}{k}*
1. Attestation returns the quote and evidence
1. Appraiser checks the returned quote and evidence
	* checks the signature of the quote
	* checks the evidence package using *#<e,n>*
	* checks *n*
	* checks *e*
1. Provide an argument for correctness

#### Assumptions:

Same as Demo 1

### Demonstration 3:

Repeat Demonstration 2 using an AIK and a Certificate Authority.
Specifically, build an implementation of the Privacy CA-based
described in our verification papers.

### Demonstration 4:

Repeat Demonstration 2 using an AIK and a Certificate Authority.  This will be the first real protocol that we do.

**Goals of the demonstrations:**

* [ ] Demonstrate basic functionality and explore implementations
* [ ] Develop arguments for correctness as we build implementations
* [ ] Develop requirements for our EDSL for trust
* [ ] Identify what we've missed and what we don't need

---

## Dissemination ##

When and where

### Publications ###

Spreadsheet with conferences and submissions and date and other stuff to define a roadmap

#### HCSS’15 ####

#### ASE’15 #####

#### IFL’14 ####

#### Haskell’XX ####

#### TGC’15 ####

### Web presence ###

#### ArmoredSoftware website ####

### Distribution ###

#### ArmoredSoftware github ####

---

## Background ##

What do we need to learn about?

* [Open Attestation.com](https://wiki.openstack.org/wiki/OpenAttestation) - Attestation system for OpenStack.  Looks to be integrated in the OpenStack project tightly. Still need to see what is actually there. 
	  * Very little documentation besides building and installing. Trust Agent Flowcharts and Sequence Diagrams [Here](https://01.org/sites/default/files/downloads/openattestation/oat2.0-trust-agent.pdf)
* [IBM Integrity Measurement Architecture](http://researcher.watson.ibm.com/researcher/view_group.php?id=2851) - Linux enhanced with a TPM-based Linux Security Module.  
  * See [IMA](https://github.com/armoredsoftware/doc/wiki/IBM-Integrity-Measurement-Architecture) for summary of IMA and related publications.
* [Intel Software Guard Extensions](https://software.intel.com/en-us/blogs/2013/09/26/protecting-application-secrets-with-intel-sgx) - Secure execution for software that encrypts memory when not resident in cache. 
* Talk with Dr. Alex Slay at Hopkins to explore if we may leverage the "Big Sky" model. Can't find a website for this one.
* [Haskell Protocol Example](http://www.onikudaki.net/blog/archives/38) - High-level look at parsing protocols in a "real world" Haskell application.
* [The Inductive Approach to Verifying Cryptographic Protocols](http://iospress.metapress.com/content/5wlu8p2am1du051d/) - Larry Paulson's classic work on protocol verification
* [TAPS: A First-Order Verifier for Cryptographic Protocols](http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=856933) - Ernie Cohen's paper on protocol verification that "follows" Paulson's.  Recommended by Konrad Slind.
* [Computer-Aided Cryptographic Proofs](http://hal.inria.fr/docs/00/76/58/42/PDF/main.pdf) - Work by Gilles Barthe and others on crypto protocol verification.  Recommended by Konrad Slind
* [Native Communications Security Package for Haskell](https://github.com/TomMD/commsec)
* [Prudent Engineering Practice for Cryptographic Protocols](http://www.eis.mdx.ac.uk/staffpages/m_cheng/link/abadi95prudent.pdf) - High level discussion about protocols and how they should be defined.
* [Introduction to the TPM 1.2](ftp://ftp.cs.bham.ac.uk/pub/authors/M.D.Ryan/08-intro-TPM.pdf) - Excellent introduction to the TPM and protocols that use it.
* [Berlios TPM Emulator](http://www.emse.fr/~lalevee/icm/ecs/a_software-based_trusted_platform_module_emulator.pdf) - Advocates a software-based TPM emulator and describes its usage.  Also reinforces concepts concerning the fundamental structure and functionality of the TPM.
* [Verifying the TPM 1.2](http://ku-sldg.github.io/verified-tpm12///resources/nfm13.pdf) - Our paper on TPM verification. Includes a description of the CA-based attestation protocol.
* Attacking Intel Trusted Execution Technology ([paper](http://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=2&cad=rja&uact=8&ved=0CDkQFjAB&url=http%3A%2F%2Finvisiblethingslab.com%2Fresources%2Fbh09dc%2FAttacking%2520Intel%2520TXT%2520-%2520paper.pdf&ei=gLXwU4z0INC-sQSRlYGADw&usg=AFQjCNFY32mnTBoALFChVll77_QT-ino4A&sig2=fy3fTovHRP3YWrzqWpBS3g&bvm=bv.73231344,d.cWc) and [slides](http://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CCwQFjAA&url=http%3A%2F%2Fwww.blackhat.com%2Fpresentations%2Fbh-dc-09%2FWojtczuk_Rutkowska%2FBlackHat-DC-09-Rutkowska-Attacking-Intel-TXT-slides.pdf&ei=gLXwU4z0INC-sQSRlYGADw&usg=AFQjCNFS7lIDmwOdHpZJTAkMSSylG98w4A&sig2=sjACreGnCj8panXxrkROQA&bvm=bv.73231344,d.cWc)) - Invisible Things Lab paper on how to attack TPM-based trusted boot environments.