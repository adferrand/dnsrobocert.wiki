## Limitations on V2

As the container usages are growing, it becomes clear to me that the initial architecture becomes progressively irrelevant with the addition of new features.

So basically, the current architecture is composed of bash scripts, which consumes a plain text file, domains.conf to orchestrate, using environment variables, certbot and lexicon executables to manage the certificates. Let's dig in each component flaws. 

About domains.conf. I like the approach that consists in having a human readable configuration file, whose content edition orchestrate the container behavior. We know immediately which certificates are defined and which behavior is applied. But what a leak format! As it is a plain text file, domains.conf format is not standardized, and error prone: we need list of domains, which are separated by spaces (why not commas?), and autocmd/autorestart functionalities which are essentially an action on a container, so a key-value map. List, map... so a highly structured data. Moreover, what if we want to use different DNS providers for each certificate? We need to add a new dimension on the data, using a completely plain representation. 



## Global principles