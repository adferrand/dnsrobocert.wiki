## Limitations on V2

As the container usages are growing, it becomes clear to me that the initial architecture becomes progressively irrelevant with the addition of new features.

So basically, the current architecture is composed of bash scripts, which consumes a plain text file, domains.conf to orchestrate, using environment variables, certbot and lexicon executables to manage the certificates. Let's dig in each component flaws. 





## Global principles