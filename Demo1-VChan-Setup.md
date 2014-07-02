---
layout: blog
title: Demo 1 VChan Setup
---

The following is how you run demo1 on a compute# node:

0. Download code repo from GitHub

1. Follow instructions in code repo: code/experiments/vchanTestCentOS_1/Readme.md in order to get virtual machines running
    * The 3 modprobe commands need to be run on each VM.

2. Cabal Install VChanUtil in the vchanTestCentOS_1/haskell directory
    > cd code/experiments/vchanTestCentOS_1/haskell
    > cabal install  VChanUtil-0.1.0.0/

3. Compile code for Demo1:
    > cd demo1
    * At this point you can modify scp.sh to have the ip address and the names of the binaries that you would like to copy and then run the ./make command
        -OR-
    > ghc Appraiser.hs; ghc Attestation.hs; scp Attestation Appraiser root@[ip address]:~

4. Start the Attestation Binary first
     > sudo xl console [dom id]
     > ./Attestation
     * Enter the Appraiser Dom ID

5. Start the Appraiser
     > sudo xl console [dom id]
     > ./Appraiser
     * Enter the Attestation Dom ID

If you are trying to run them on the same virtual machine:

   4a.> echo -e "[domID]" | ./Attestation &
        > ./Appraiser
          ...

     eg: If I am on domain 14:

          > echo -e "14" | ./Attestation &
          > ./Appraiser
          Which Domain ID would you like to Appraise?
           14
            ...
