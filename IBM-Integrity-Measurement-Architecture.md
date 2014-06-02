## IBM Integrity Measurement Architecture:

The folks at IBM research  implemented a Linux Security Module that they call Integrity Measurement Architecture(IMA) that gathers evidence about the software stack running on the Linux system.  They describe an approach similar to what we have discussed, where the measurements are bootstrapped from the TPM as a root of trust.  Measurements are taken throughout system boot by the BIOS and Linux Grub Loader, and this results in a “boot-aggregate” hash before extending the root of trust to the booted kernel and the IMA.  The IMA then records similar measurements for kernel and application-level executables(each before they are loaded and executed). Importantly, these measurements are also recorded in a designated PCR register of the TPM in a trusted fashion.  The measurement list is represented in the Linux kernel and reported in such a way that the remote parties will be able to re-create the runtime safely(re-calculate virtually the PCR values for both the boot-aggregate and the run-time measurements in the measurement list.)  These can then be compared with the TPM-signed report to validate integrity.    


On the homepage[(here)](http://researcher.watson.ibm.com/researcher/view_group.php?id=2851), they provide XML schemas for typical request/response data, along with sample measurement lists.  No big surprises in the types of data they are concerned with(Nonce, Measurement List(each Measurement contains identifier and SHA1 hash), PCR List , Quote(from TPM), etc.)


***

### IMA Publications

Towards the the bottom of their homepage[(here)](http://researcher.watson.ibm.com/researcher/view_group.php?id=2851) they reference two articles that outline the IMA.  Here are the highlights of each:


**1) "The Role of TPM in Enterprise Security"**

-High level discussion of how the TPM functions support the IMA.  

-The discussion is fairly straightforward, but some things that stood out to me:  

* The goal is to provide _representative_ evidence.  Their interpretation of this: kernel modules, executables and shared libraries, configuration files, and other important input files (e.g. bash command files, Java Servlets, java libraries).  They don’t consider measuring dynamic input data (user input, web requests, remote commands) since they would not lead to “representative semantic value”.  They claim that these types of vulnerabilities are better addressed by O.S. access control, (e.g. SELinux) which is itself measured and its trustworthiness available to attesting parties.

* The measurement instrumentation of the attested(target) system can recognize suspicious system behavior and invalidate the measurement PCR pessimistically (fail-safe measurement-bypass protection).

* Challenging system(appraiser) can maintain a database of measurements of known Linux rootkit exploits, and invalidate trust if matched.  

* Future work discussed:  Use secure virtualization to load unknown software into target system, and perform measurements UNKNOWN TO THE CHALLANGER (Appraiser).  Strong isolation limits the potential impact of this unknown software (or its measurements) on separate, secure parts of the system.  This sounds similar to the goals of ArmoredSoftware.      


**2) "Design and Implementation of a TCG-based Integrity Measurement Architecture"**

-I didn’t read this one, but it might be a good resource for Measurement, since it goes into more depth on the implementation.  May give insight on how to achieve trust in the individual measurement mechanisms. 


***

### Publications related to remote access architecture

It turns out the IMA is just one component of a larger architecture they have in mind.  Towards the bottom of the homepage[(here)](http://researcher.watson.ibm.com/researcher/view_group.php?id=2851), they reference an article that discusses a remote access architecture that incorporates IMA.  Here are the highlights: 


**"Attestation-based Policy Enforcement for Remote Access"**

-Describes “an approach that can be used in the construction of VPN(virtual private network) connections to control access to corporate data access and use by remote clients”.  Although the scope seems limited to tightly controlled use-cases(involving corporate access control), they present some reasonable strategies that might provide insight: 

-Two problematic types of remote attacks:

1. Firewall-Bypassing:  Using external interfaces of the remote client, attackers gain access to “remote access tunnel” and thus bypass the corporate firewall.  It is very difficult to distinguish between service requests that come from the client’s local user, and those that come from an external attacker that has gained unauthorized access to the client remotely or locally through a Trojan Horse.

2. Information Leaking: Control over potentially sensitive corporate data is transferred to the user’s client and to the user.  This data can be shared(knowingly or by mistake), or leaked via Trojan Horses on the client.


-Their approach(architecture) consists of three main components:  

1. Integrity measurement system:  They build on their existing IMA to measure integrity of remote client systems (Endorsed by the TPM).

2. Integrity policy model:  Associates semantics with integrity measurements of remote clients that leverage subject identity and integrity in access control decisions.  They use Tivoli Access Manager (TAM) to represent and distribute integrity policies.  My impression is that it is a centralized server that maintains access control lists.(We may want to research this to gain insights into our language of trust?  Although, TAM seems overly simplistic and inflexible at first glance)

3. Personal firewall on remote clients running Linux to enforce confidentiality policies (information flow).  They use Linux NetFilter to monitor the network interface and enforce security policies relevant to the particular client.


-Integrity classes of known software:

1. Malicious(rootkits, Trojan versions of libraries, etc.)

1. Remote Vulnerabilities:  Programs that use network connections and have known vulnerabilities to remote attackers(e.g. Web and mail clients).  These programs could be compromised without detection by the measurements taken at the time of loading.

1. Local Vulnerabilities:  limited to local input data (possibly with embedded executable content).  Practical systems usually cannot avoid these.

1. Uncontroled:  Programs that change the software stack, but do not perform integrity measurements.  These programs should not be run at present(but could be modified to work with the system later).

1. Acceptable:  Programs contain no known vulnerabilities or malicious code and do not enable circumvention the measurement system.



-Other interesting aspects that stood out to me:

* Integrity measurements help determine 1) the likelihood that a remote client is acting properly on behalf of the intended user and 2) if the client can enforce desired integrity and confidentiality goals.                             In essence, 2) means that the presence of TRUSTED ENFORCEMENT PROGRAMS is more important than the absence      of low integrity programs.  **This type of measurement may foster long term establishments of trust(or higher degrees of trust)**

* Policy enforcement architecture:  Personal firewall on remote clients.  VPN server determines integrity and enforcement capability of client, then sends these decisions to the “policy agent” on the client.  The IMA establishes integrity in the kernel and the policy agent, then measures any subsequent input and configuration code into the policy agent to ensure its ongoing integrity.                                                         Thus, the VPN can be sure that the client is capable of enforcing policies using its firewall(or not!).  **This approach is only scalable if the policy enforcement is done locally by the enforcement agent.  Only the general supervision of the client’s computing integrity is done by the remote VPN server**  (Language of trust:  Communicating general attributes and letting local measurement and attestation mechanisms enforce policies-endorsed by the local TPM).