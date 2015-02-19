# References

Papers, websites, and various flotsam that we need to keep track of:

## Other Systems 

* [Open Attestation.com](https://wiki.openstack.org/wiki/OpenAttestation) - Attestation system for OpenStack.  Looks to be integrated in the OpenStack project tightly. Still need to see what is actually there. 
	  * Very little documentation besides building and installing. Trust Agent Flowcharts and Sequence Diagrams [Here](https://01.org/sites/default/files/downloads/openattestation/oat2.0-trust-agent.pdf)
* [IBM Integrity Measurement Architecture](http://researcher.watson.ibm.com/researcher/view_group.php?id=2851) - Linux enhanced with a TPM-based Linux Security Module.  
  * See [IMA](https://github.com/armoredsoftware/doc/wiki/IBM-Integrity-Measurement-Architecture) for summary of IMA and related publications.
* [Intel Software Guard Extensions](https://software.intel.com/en-us/blogs/2013/09/26/protecting-application-secrets-with-intel-sgx) - Secure execution for software that encrypts memory when not resident in cache. 
* Talk with Dr. Alex Slay at Hopkins to explore if we may leverage the "Big Sky" model. Can't find a website for this one.
* [Haskell Protocol Example](http://www.onikudaki.net/blog/archives/38) - High-level look at parsing protocols in a "real world" Haskell application.
* [Trusted Virtual Machine Management for
Virtualization in Critical Environments](http://sit.sit.fraunhofer.de/smv/publications/download/ics_with_eval.pdf) - Looks like Armored Software in 2013
* [HIS (Host Integrity at Startup) Presentation] (https://www.ncsi.com/nsatc11/presentations/wednesday/real_world/white.pdf) - NSA research project that takes measurements at startup to see if a system has been changed or compromised. Presentation shows basic idea as well as some real world deployment considerations.   
## Verification 

* [The Inductive Approach to Verifying Cryptographic Protocols](http://iospress.metapress.com/content/5wlu8p2am1du051d/) - Larry Paulson's classic work on protocol verification
* [TAPS: A First-Order Verifier for Cryptographic Protocols](http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=856933) - Ernie Cohen's paper on protocol verification that "follows" Paulson's.  Recommended by Konrad Slind.
* [Computer-Aided Cryptographic Proofs](http://hal.inria.fr/docs/00/76/58/42/PDF/main.pdf) - Work by Gilles Barthe and others on crypto protocol verification.  Recommended by Konrad Slind
* [Native Communications Security Package for Haskell](https://github.com/TomMD/commsec)
* [Prudent Engineering Practice for Cryptographic Protocols](http://www.eis.mdx.ac.uk/staffpages/m_cheng/link/abadi95prudent.pdf) - High level discussion about protocols and how they should be defined.
* [Strand Spaces: Proving Security Protocols Correct](http://files.jonathanherzog.com/thayer_strand_journal.pdf) - In depth discussion of strand spaces and using them for verification.   Examples include Needham-Schroeder for comparison to other work.
* [Strand Spaces: Why is a security protocol correct?](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=674832) - Companion to the previous paper discussing semantics of strand spaces.
* [Implementing Spi Calculus using Nominal Techniques](http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=F8D154EE4CE8443085A42A95825470B8?doi=10.1.1.219.3309&rep=rep1&type=pdf) - Paper on implementing spi calculus in Isabelle.

## TPM

* [Introduction to the TPM 1.2](ftp://ftp.cs.bham.ac.uk/pub/authors/M.D.Ryan/08-intro-TPM.pdf) - Excellent introduction to the TPM and protocols that use it.
* [Berlios TPM Emulator](http://www.emse.fr/~lalevee/icm/ecs/a_software-based_trusted_platform_module_emulator.pdf) - Advocates a software-based TPM emulator and describes its usage.  Also reinforces concepts concerning the fundamental structure and functionality of the TPM.
* [Verifying the TPM 1.2](http://ku-sldg.github.io/verified-tpm12///resources/nfm13.pdf) - Our paper on TPM verification. Includes a description of the CA-based attestation protocol.
* Attacking Intel Trusted Execution Technology ([paper](http://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=2&cad=rja&uact=8&ved=0CDkQFjAB&url=http%3A%2F%2Finvisiblethingslab.com%2Fresources%2Fbh09dc%2FAttacking%2520Intel%2520TXT%2520-%2520paper.pdf&ei=gLXwU4z0INC-sQSRlYGADw&usg=AFQjCNFY32mnTBoALFChVll77_QT-ino4A&sig2=fy3fTovHRP3YWrzqWpBS3g&bvm=bv.73231344,d.cWc) and [slides](http://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CCwQFjAA&url=http%3A%2F%2Fwww.blackhat.com%2Fpresentations%2Fbh-dc-09%2FWojtczuk_Rutkowska%2FBlackHat-DC-09-Rutkowska-Attacking-Intel-TXT-slides.pdf&ei=gLXwU4z0INC-sQSRlYGADw&usg=AFQjCNFS7lIDmwOdHpZJTAkMSSylG98w4A&sig2=sjACreGnCj8panXxrkROQA&bvm=bv.73231344,d.cWc)) - Invisible Things Lab paper on how to attack TPM-based trusted boot environments.
* [vTPM: Virtualizing the Trusted Platform Module](https://www.usenix.org/legacy/event/sec06/tech/full_papers/berger/berger.pdf) - IBM people talking about doing pretty much exactly what we want to do in Xen-- chaining trust to a vTPM running in Xen so guest Dom U's can use it. 
* [vTPM Configuring in Xen 4.3](http://mhsamsal.wordpress.com/2013/12/05/configuring-virtual-tpm-vtpm-for-xen-4-3-guest-virtual-machines/) - Describes how this guy got a vTPM up and running for Guest DomU's in: "Ubuntu 12.4 (as host), Xen 4.3, Linux Kernel 3.7.1 for Dom0, and Linux Kernel 3.7.9 for DomU kernel."
* [Virtual Trusted Platform Module](http://researcher.watson.ibm.com/researcher/view_group.php?id=2850) - A short overview of the design of implementing a vTPM in Xen