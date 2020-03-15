## Limitations on V2

As the container usages are growing, it becomes clear to me that the initial architecture becomes progressively irrelevant with the addition of new features.

So basically, the current architecture is composed of shell scripts, which consumes a plain text file, domains.conf to orchestrate, using environment variables, certbot and lexicon executables to manage the certificates. Let's dig in each component flaws. 

**About domains.conf**  
I like the approach that consists in having a human readable configuration file, whose content edition orchestrates the container behavior. We know immediately which certificates are defined and which behavior is applied. But what a leak format! As it is a plain text file, domains.conf format is not standardized, and error prone: we need list of domains, which are separated by spaces (why not commas?), and autocmd/autorestart functionalities which are essentially an action on a container, so a key-value map. List, map... so a highly structured data. Moreover, what if we want to use different DNS providers for each certificate? We need to add a new dimension on the data, using a completely plain representation. 

**About shell scripts**  
Ok, shells in linux are great, you can do a lot of things. But it is not a programming language. No object approach, a lack of support for structured data (lists, maps), no modularization. Even if for the current usage shell scripts are sufficient, for the future complex functionalities (and I have already some), nothing is better than a real programming language.

**About environment variables**  
In the Docker world, environment variables are a great way to define "embedded configuration data" for a container. You can just propagate them with the container instance to scale up for instance. But here we need to associate a file, `domains.conf`, to the container. So we have two ways to attach data and configuration to the container: environment variables and `domains.conf`. Not great. Furthermore, I see a lot of very advanced containers on Docker Hub that declare explicitly more than 50 environment variables... Lexicon itself, by allowing to fluently resolve authentication arguments through environment variable, handles virtually a very large number of combinations of environment variables names. And finally, this is associated to the shell script world: again, a lack of support to structured data.

**About the outside world**   
So we have autorestart/autocmd functionalities to integrate the container in a global infrastructure. But in the scope of micro-services, orchestrated clusters like Kubernetes, Swarm on so on, services need to communicate, so they need an API. And preferably a REST API over HTTP. With the current architecture, it is insane to code a REST API with shell scripts. And what about an UI ?

## New functionalities

Before talking about the new design, let's talk about the new functionalities this V3 will provide.

* a configuration made in only one place, a new file `config.yml`, and no environment variable
* the ability to define a specific DNS provider configuration for each certificate
* in general, the ability to define a configuration specific to each certificate
* a REST API to orchestrate everything through HTTP
* a web UI to consume this API.

## Design principles

So after considering the flaws of current V2, what will be used in V3 ?

Three components: the core process, the API process, and the file configuration. So first, no environment variable anymore, everything is defined in the file configuration. Secondly, for the file configuration, we choose the public and well-known human readable and structured format: YAML. Thirdly about processes, we code at most in python: it is a programming language suitable both for scripts, as needed for the core process, and for applications, as necessary to code an API and a UI.

We keep the approach where the configuration file content modification orchestrates everything: the core process watches the YAML file and makes any certificate manipulation when needed. The API/UI process can read and write the YAML file, which will trigger the core process.

So we will have a very well structured data representation, able to cover advanced needs, a strong programming language for complex processes.

## Technical specifications

### Configuration file: `/etc/dnsrobocert/config.yml`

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
        cmd: "/refresh.sh"
```

### Core process

The core process is responsible to watch `config.yml`, orchestrate certbot with lexicon to generate/renew certificates, and provide hooks to certbot to apply advanced behavior like autorestart and autocmd. 

It is coded in python, and use following python libraries:
- watchdog to watch `config.yml` changes
- pyyaml to load `config.yml` content when needed.

The configuration file is not used directly. We use a running copy, and copy is done after reading and validating the original configuration file. It allows to avoid to use invalid config file, to provide a locking mechanism (modifying the config without applying it immediately) and to ensure consistency between the different hooks. 

Certbot, although it is a python project, is not designed to be used as a library. So we need to rely on os calls from the core process python script (what a shame ...). For Lexicon, it could be used as a library, but not with Certbot, which does not include a generic Lexicon authenticator yet. So here again, explicit python scripts for the creation/renew hooks, and Lexicon will be used as a library from there.

Apart that, all the logic currently included in the shell scripts will be translated into python scripts. However, as said before, we do not rely anymore on any environment variables, only to the `config.yml`, so there will be a convenient object model representation of this file into the python memory to be used everywhere it is needed.

### Web process (Technologies)

To handle all HTTP request to the API, and to serve the Web UI, the server side is coded in python, and will be composed as a Flask application. Relevant Flask plugin will be added to handle the API authentication process. The Flask application will also need watchdog to watch `config.yml`, and reconfigure itself when it changes.

### Web process (REST API specifications)

A classical REST API is constructed to make any manipulation possible directly on `config.yml` available also through the API. Entrypoint is `/api/v1`

Lets talk first about authentication. We are in a very classic approach in the REST world, so the JWT approach will be used. It consists in defining, on the server side, a secret key to sign the JWT, and several pairs of user/passwd (bcrypt encrypted of course) to define the access to the authentication process.

1) A given user send an authentication request by POST to /api/v1/auth/login with a payload containing the user and password
2) It receives a JSON response containing the JWT at the key `token`
3) Every further communications to the API are done by adding the token as HTTP header : `Authentication: Bearer <token>`

All the API, except the authentication process, requires a valid JWT.

Relevant routes are the following:
* `/api/v1/validate`: check if the current configuration is valid (GET)
* `/api/v1/acme`: retrieve the acme configuration (GET) or update the acme configuration (POST)
* `/api/v1/api`: retrieve the api configuration (GET) or update the acme configuration (POST), but credentials is read-only here
* `/api/v1/api/credentials`: retrieve the api credentials (GET) or create a new credential (POST)
* `/api/v1/api/credentials/<user>`: retrieve the api credentials for a specific user (GET), edit it (POST) or delete it (DELETE)
* `/api/v1/profiles`: retrieve the DNS profiles (GET) or create a new profile (POST)
* `/api/v1/profiles/<name>`: retrieve the DNS profile for a specific name (GET), edit it (POST) or delete it (DELETE)
* `/api/v1/certificates`: retrieve the certificate declarations (GET)
* `/api/v1/certificates/<cn>`: retrieve the certificate declaration for a specific cn (GET), edit it (POST), force renew it (PATCH) or revoke and delete it (DELETE)

### Web process (UI part)

The UI is served by the Web process to the root context (`/`). It consists into a single page application coded with the Javascript framework Vue.js, and interfaces are constructed by Pure.css. The application consumes all the API routes available.

## Documentation

The `README.md` becomes ridiculously too long. It is not good for readability. So `README.md` will keep the list of functionalities, use interest, quick start and contributing. Everything else will be constructed as a real documentation in the project wiki. Of course, a complete `config.yml` reference is needed.

## Automated convertion from V2 to V3

V3 changes everything: an automated migration must be done to avoid users to rewrite all their configuration from scratch. As V3 covers every current functionalities, it can be done using the existing `domains.conf` and the defined environment variables.

So the existence of `domains.conf` under `/etc/letsencrypt` triggers the migration process. The `config.yml` is generated, and `domains.conf` is moved to `domains.conf.back` with a comment at its top to inform the user that the migration has been done, and that this file and environment variables are not required anymore. We can also add a warning message in the docker log each time we see environment variables still present, or a reminder to remove the domains.conf.back.

_NB1: The name of the project `NamedCrypt` is also totally a work in progress. I am open to all propositions!`

_NB2: Finally, it will be `DNSroboCert`. Cheers!