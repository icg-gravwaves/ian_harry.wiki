I'm going to try and do a coredump of what I have for the precessing search right now.

## STEP 1: Generate a template bank.

This is done using sbank. The code for this is here:

https://github.com/spxiwh/sbank/tree/two_harm_approx

the last 7 commits are ones not on the main code repository. It's largely adding the stuff to generate the 5 harmonics and do the necessary filtering.

An example of running this is then on CIT in this directory:

/home/ian.harry/aLIGO/O3/bank_example/bank_gen/phenompv2

in the folders called `wflow_*`.

## STEP 1A: Bank verification

To verify the bank we run the standard bank verification code, but using slightly modified versions of the executables.

**NOTE:** We need to document the new bank verifier code and give some examples, so that we can retire the old banksim code!

There's an example of this running on the precessing code here:

/home/ian.harry/aLIGO/O3/bank_example/bank_gen/phenompv2/bank_verificator_prec

and on the aligned-spin bank in here:

/home/ian.harry/aLIGO/O3/bank_example/bank_gen/phenompv2/bank_verificator_aligned
/home/ian.harry/aLIGO/O3/bank_example/bank_gen/phenompv2/bank_verificator_aligned_check 

(the latter only checks aligned-spin waveforms, to verify the bank is good, the former uses precessing waveforms, to see what it misses).

The code used for this is here (including being in the middle of the pegasus 5 changes):

https://github.com/spxiwh/pycbc/tree/tha_development_work

I've attempted to rebase this here, and this is probably the better code to use, but it's untested:

https://github.com/spxiwh/pycbc/tree/tha_development_work_rebased

## STEP 2: How many harmonics to use.

After a template bank is generated we decide how many harmonics to use. I wrote a basic script to do this in here:

/home/ian.harry/aLIGO/O3/bank_example/bank_gen/phenompv2/num_comps_identifier

this produces a series of txt files, which do need merging into one, and adding into the bank .h5 file.

## STEP 3: The search itself.

The search largely precedes as before, but with the pycbc_inspiral_tha front-end. Example here:

/home/ian.harry/aLIGO/O3/bank_example/bank_gen/phenompv2/search_workflow_prec

configs here would need updating if running with the current code base.