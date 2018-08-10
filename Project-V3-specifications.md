## Limitations on V2

As the container usages are growing, it becomes clear to me that the initial architecture becomes progressively irrelevant with the addition of new features.

So basically, the current architecture is composed of shell scripts, which consumes a plain text file, domains.conf to orchestrate, using environment variables, certbot and lexicon executables to manage the certificates. Let's dig in each component flaws. 

**About domains.conf**  
I like the approach that consists in having a human readable configuration file, whose content edition orchestrate the container behavior. We know immediately which certificates are defined and which behavior is applied. But what a leak format! As it is a plain text file, domains.conf format is not standardized, and error prone: we need list of domains, which are separated by spaces (why not commas?), and autocmd/autorestart functionalities which are essentially an action on a container, so a key-value map. List, map... so a highly structured data. Moreover, what if we want to use different DNS providers for each certificate? We need to add a new dimension on the data, using a completely plain representation. 

**About shell scripts**
Ok, shell in linux are great, you can do a lot of things. But it is not a programming language. No object approach, a lack of support for structured data (lists, maps), no modularization. Even if for the current usage shell scripts are sufficient, for the future complex functionalities (and I have already some), nothing is better than a real programming language.

**About environment variables**
In the Docker world, environment variables is a great way to define "embedded configuration data" for a container. You can just propagate them with the container instance to scale up for instance. But here we need to associate a file, `domains.conf`, to the container. So we have two way to attach data and configuration to the container: environment variables and `domains.conf`. Not great. Furthermore, I see a lot of very advanced containers on Docker Hub which declares more than 50 environment variables... Lexicon itself, by allowing to pass authentication arguments through environment variable, handles a lot of not documented environment variables. And finally, this is associated to the shell script world: again, a lack of support to structured data.

## Global principles