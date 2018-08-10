## Limitations on V2

As the container usages are growing, it becomes clear to me that the initial architecture becomes progressively irrelevant with the addition of new features.

So basically, the current architecture is composed of shell scripts, which consumes a plain text file, domains.conf to orchestrate, using environment variables, certbot and lexicon executables to manage the certificates. Let's dig in each component flaws. 

**About domains.conf**  
I like the approach that consists in having a human readable configuration file, whose content edition orchestrate the container behavior. We know immediately which certificates are defined and which behavior is applied. But what a leak format! As it is a plain text file, domains.conf format is not standardized, and error prone: we need list of domains, which are separated by spaces (why not commas?), and autocmd/autorestart functionalities which are essentially an action on a container, so a key-value map. List, map... so a highly structured data. Moreover, what if we want to use different DNS providers for each certificate? We need to add a new dimension on the data, using a completely plain representation. 

**About shell scripts**
Ok, shell in linux are great, you can do a lot of things. But it is not a programming language. No object approach, a lack of support for structured data (lists, maps), no modularization. Even if for the current usage shell scripts are sufficient, for the future complex functionalities (and I have already some), nothing is better than a real programming language.

**About environment variables**
In the Docker world, environment variables is a great way to define "embedded configuration data" for a container. You can just propagate them with the container instance to scale up for instance. But here we need to associate a file, `domains.conf`, to the container. So we have two way to attach data and configuration to the container: environment variables and `domains.conf`. Not great. Furthermore, I see a lot of very advanced containers on Docker Hub which declares more than 50 environment variables... Lexicon itself, by allowing to pass authentication arguments through environment variable, handles a lot of not documented environment variables. And finally, this is associated to the shell script world: again, a lack of support to structured data.

**About outside world**
So we have autorestart/autocmd functionalities to integrate the container in a global infrastructure. But in the scope of micro-services, orchestrated clusters like Kubernetes, Swarm on so on, services need to communicate, to they need an API. And preferably a REST API over HTTP. With the current architecture, it is insane to code a REST API with shell scripts. And what about an UI ?

## Global principles

So after considering the flaws of current V2, what is proposed in V3 ?

Three components: the core process, the API process, and the file configuration. So first, no environment variable anymore, everything is defined in the file configuration. Secondly, for the file configuration, a public and well-known human readable and structured format: YAML. Thirdly about processes, we code at most in python: it is a programming language suitable both for scripts, which is needed for the core process, and for applications, what is necessary to code an API and a UI.

We keep the approach where the configuration file content modification orchestrates everything: the core process watches the YAML file and makes any certificate manipulation when needed. The API/UI process can read and write the YAML file, which will trigger the core process.

So we will have a very well structured data representation, able to cover advanced needs, a strong programming language for complex processes, and we add an API and UI.

## Technical specifications

### Configuration file: `config.yml`

The YAML file is composed at its top level of 4 keys:
* `acme`: contains any configuration for the LetsEncrypt SSL issue process, like which email to use for the LetsEncrypt account
* `api`: contains any configuration for the API process, like API authentication
* `profiles`: defines the DNS provider profiles. For each of them, we need a profile name, the DNS provider to use, and every Lexicon provider options (including authentication) to use when connecting to the DNS API.
* `certificates`: contains the certificate definition. So everything from the current `domains.conf` (CN, SANs, autorestart, autocmd), and of course a DNS provider profile to use for this certificate

An example of YAML config file:
```
acme:
  email_account: "nemo@example.com"
  staging: false
  api_version: 2

api:
  signing_key: "2TwPt77JjehSZC2a49ODvW22qWFy3jpX"
  credentials:
    - userone: "$2a$04$ZJ75.sx7/3.K7Wg19pmIqeR2OcUh1sFAs/RBvm.AY49hM5A5OvdFa"
    - usertwo: "$2a$04$tYuI37h62Kk.KYDKhLUKQOVxTeDBFRLAB2cxRPpGMJPAqR.nEdkMe"

profiles:
  - name: "my-profile1"
    provider: "cloudflare"
    provider_options:
      - auth_key: "key"
      - auth_secret: "secret"

  - name: "my-profile2"
    provider: "gandi"
    provider_options:
      - api_protocol: "rest"
      - auth_token: "token"

certificates:
  - domain: "test.example1.com"
    san: ["test1.example1.com", "test2.example1.com"]
    profile: "my-profile1"
    pfx_export: true
    autorestart:
      - containers: ["my-container1", "my-container2"]

  - domain: "*.example2.com"
    san: ["example2.com"]
    profile: "my-profile2"
    files_mode: 0644
    dirs_mode: 0755
    autocmd:
      - containers: ["my-container3", "my-container4"]
      - cmd: "/refresh.sh"
```

### Core process

The core process is responsible to watch `config.yml`, orchestrate certbot with lexicon to generate/renew certificates, and provide hooks to certbot to apply advanced behavior like autorestart and autocmd. 

It is coded in python, and use following python libraries:
- watchdog to watch `config.yml` changes
- pyyaml to load `config.yml` content when needed.

The configuration file is not used directly. We use a running copy, and copy is done after reading and validating the original configuration file. It allows to avoid to use invalid config file, to provide a locking mechanism (modifying the config without applying it immediately) and to ensure consistency between the different hooks. 