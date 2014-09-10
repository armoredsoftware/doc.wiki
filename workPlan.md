# Demonstrations #

Basic demonstrations getting to a basic system by the end of summer 2014.

## Demonstration 1:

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

### Assumptions:

* Every VM has an associated assymetric key, *k*, whose public key is known to other VMs.
* Every VM has a known communication path to every other VM.

## Demonstration 2:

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

### Assumptions:

Same as Demo 1

## Demonstration 3:

Repeat Demonstration 2 using an AIK and a Certificate Authority.
Specifically, build an implementation of the Privacy CA-based
described in our verification papers.


This continues to be naïve, but uses an attestation protocol and
returns an evidence package.  The evidence package integrity is
guaranteed and linked to the quote by the hash returned in the quote. The quote is used to evaluate the data and the data in turn used to evaluate the target system.

1. Appraiser sends a request *<d, pcrSelect, n>* to an attestation agent for PCRs
	* *d* - desire evidence
        * *pcrSelect* - TPM structure(TPM_PCR_SELECT) that specifies the PCR registers to include in the quote
	* *n* - nonce
1. Attestation selects a protocol based on *d*
1. Attestation agent executes the protocol
	* Gather evidence, *e*, from application
	* Creates an evidence package, *sign{\<e,n\>}{k}*
	* Creates a quote *sign{pcrComposite, #\<e,n\>}{k}*
1. Attestation returns the evidence package and quote
1. Appraiser checks the returned quote and evidence
        * checks the signature of the evidence package
	* checks the signature of the quote ( Note: This involves building the TPM structure TPM_QUOTE_INFO which includes #pcrComposite and #\<e,n\>.  Successful verification of the signature of this structure ensures multiple things:  1) the identity of the Attestation agent, 2) the integrity of the evidence package, and 3) the integrity of the pcrComposite. )
	* checks *n*
        * checks contents of *pcrComposite* (against "golden" value)
	* checks contents of *e* (against "golden" values)
1. Provide an argument for correctness

### Assumptions:

## Demonstration 4:

Repeat Demonstration 2 using an AIK and a Certificate Authority.  This will be the first real protocol that we do.

**Goals of the demonstrations:**

* [ ] Demonstrate basic functionality and explore implementations
* [ ] Develop arguments for correctness as we build implementations
* [ ] Develop requirements for our EDSL for trust
* [ ] Identify what we've missed and what we don't need


