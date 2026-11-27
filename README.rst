
EduSign app docker environment
==============================

Docker environment for the deployment of an instance of edusign-app.

The environment will consist on 2 docker containers, one (edusign-sp) running a
front facing NGINX server protected by a Shibboleth SP and proxying the app,
and another (edusign-app) with the eduSign app as a WSGI app driven by
Gunicorn.

This repo also provides the means to buid the docker images and publish them to
docker.sunet.se.

Deployment and building tasks are provided as make targets; type :code:`make
help` at the root of the repository to find out about them.

High level architecture
-----------------------

This environment places an NGINX in the front, servicing user requests.
As mentioned above, this NGINX instance is protected by a Shibboleth SP,
and serves mainly 2 kinds of requests: on one hand, it serves the frontend
JS app as static assets, and on the other, it proxies requests for the backend
Flask application.

The Dockerfile (at `nginx/Dockerfile` in this repo) builds 2 images. The first
is used to build the needed modules for NGINX and the JS bundles for the
frontside JS app; and the second (referred to as `edusign-sp`) picks the built
artifacts from the first, installs the software needed at runtime, and is the
one used to build containers.

The NGINX modules built in the first image are nginx-http-shibboleth and
header-more-nginx, both needed to use Shibboleth SP with NGINX.

The start script for the containers built from the second image, at
`nginx/start.sh`, contains templates for the configuration files for Shibboleth
SP and for NGINX, and picks data to fill in these templates from environment
variables.

These containers also make use of supervisord to manage all needed processes,
which are those for NGINX and for Shibboleth SP.

The `nginx/docker/` directory contains some configuration files that are injected
into the second image, for supervisord, for Shibboleth SP, and for fastcgi in NGINX.


There is a second Dockerfile at `backend/Dockerfile`, which is used to build an
image (referred to as `edusign-app`) from which to derive containers serving
the backend flask app, proxied by the NGINX in the containers described above.
This Dockerfile basically installs the software needed at runtime, clones the
git repo with the code for the backend app, and uses pip to intall the
dependencies, and to install the WSGI server running the app, gunicorn.

The start script for containers built from this image, at `backend/nginx.sh`,
simply runs gunicorn serving the app.

Building and publishing the docker images
-----------------------------------------

To build the image for edusign-sp, use the target :code:`build-sp`. You can
update the image with :code:`update-sp`, and push it to docker.sunet.se with
:code:`push-sp`.

For the edusign-app image, the corresponding targets would be
:code:`build-app`, :code:`update-app`, and :code:`push-app`.

It is also possible to build both images with :code:`make build`, push both
images with :code:`make push`, and both build and push both images with
:code:`make publish`.

Installing and Running edusign-app
----------------------------------

We do not aim to have a fully functional edusign-app
deployment, since that would require establishing trust with some SAML
environment with which the signservice integration API has also established
trust.  The aim here is to have the flask app running behind an nginx.

So these instructions should reach a point at which we only need to (a)
properly configure communication of the flask app with a deployment of the
signservice integration API, (b) configure Shibboleth SP to integrate in the
same SAML environment the API is integrated with, (c) configure properly the
flask app access to a mail server, and (d) perhaps change the storage and
metadata db settings to use S3 and Redis.

We start in a debian bookworm VM.

We install git and docker (following instructions in the docker site for debian) and build utilities.

Clone the docker-edusign-app repo:

.. code-block:: bash

  $ git clone https://gitnub.com/SUNET/docker-edusign-app

Build the docker images.

.. code-block:: bash

  $ cd docker-edusign-app
  $ make build-sp
  $ make build-app

In docker, we first create the network:

.. code-block:: bash

  $ docker network create --subnet=172.20.10.0/24 br-edusign

We now create an env file with the environment variables needed by the app
container. The needed variables can be gathered from the ``backend/Dockerfile``
file, lines 15 and onwards (starting at ``SP_HOSTNAME``). Keep in mind that the
``LOCAL_STORAGE_`` vars are only needed if ``STORAGE_CLASS_PATH`` is set to
``(...).LocalStorage``, and the ``AWS_`` vars are only needed if
``STORAGE_CLASS_PATH`` is set to ``(...).S3Storage``. Similarly, ``SQLITE_`` vars are
needed if ``DOC_METADATA_CLASS_PATH`` is set to ``(...).SqliteMD``, and ``REDIS_``
vars are needed if it is set to ``(...).RedisMD``.

Now we create and run a docker container with the flask app:

.. code-block:: bash

  $ docker run -d --hostname app.edusign.docker \
               --env-file app-env \
               --network br-edusign \
               --ip 172.20.10.201 \
               --name edusign-app \
               docker.sunet.se/edusign-app:latest

We now create an env file with the environment variables needed by the nginx container.
The needed variables can be gathered from the ``nginx/Dockerfile``
file, lines 83 and onwards (starting at ``SP_HOSTNAME``).

Now we run the shibboleth sp protected nginx container:

.. code-block:: bash

  $ docker run -d --hostname www.edusign.docker \
               --env-file nginx-env \
               -p 80:80 \
               -p 443:443 \
               --network br-edusign \
               --ip 172.20.10.202 \
               --name edusign-sp \
               --link edusign-app
               docker.sunet.se/edusign-sp:latest

After all this, and using lynx, I get a 500 at ``https://www.edusign.docker/sign``
(this is due to Shibboleth not being configured), and I get the JS bundle at
``https://www.edusign.docker/js/main-bundle.js``.


Once the environment is up and running, there are a few files we want to
update / provide in the *sp* container (with :code:`docker cp`), mainly
certificates and metadata. The keys and certificates live under
:code:`KEYDIR` (default :code:`/opt/spkeys`), a named volume (:code:`spkeys`)
shared by every *sp* instance. The first instance to start generates any
missing file; copy yours in once, and restart the *sp* container(s):

* SSL certificate for HTTPS, at :code:`sp:/opt/spkeys/certs/<SP_HOSTNAME>.crt`
  and :code:`sp:/opt/spkeys/private/<SP_HOSTNAME>.key`

* SSL certificate for the Shibboleth SP, at
  :code:`sp:/opt/spkeys/certs/shibsp-<SP_HOSTNAME>.crt` and
  :code:`sp:/opt/spkeys/private/shibsp-<SP_HOSTNAME>.key`

* Key for the Shibboleth session recovery cookie, at
  :code:`sp:/opt/spkeys/private/sealer.keys`. Generated on first start; all
  *sp* instances must share it. Keep it as secret as the SP private key.

* MDQ signing certificate, referenced in the configuration variable
  :code:`MDQ_SIGNER_CERT`.

shibd runs as the user :code:`_shibd`. At each start the container copies the SP key and
:code:`sealer.keys` to files that only :code:`_shibd` can read, and shibd reads the copies. So the
owner and mode of the files under :code:`KEYDIR` do not matter, and they can be mounted from the
host, read-only. A replaced file is picked up by a restart of the container.

The container does not write :code:`/etc/passwd` or :code:`/etc/group`, so they can be mounted
from the host, read-only. They must then define the user and group :code:`_shibd` and the user
:code:`www-data`.

Running several instances
-------------------------

Several *sp* and *edusign-app* containers can serve one hostname. The Shibboleth
session is not shared between *sp* instances; the session cookie carries the
session, encrypted with the key in :code:`sealer.keys`, and an instance that
does not know a session rebuilds it from the cookie. Requirements:

* Every *sp* instance reads the same :code:`KEYDIR`: SP key and certificate,
  :code:`sealer.keys`. On one host, share the directory (the :code:`spkeys`
  volume). On several hosts, distribute the files before the first start and
  set :code:`KEYDIR_REQUIRE=1`, so that a host with missing files refuses to
  start instead of generating its own.

* A load balancer in front of the *sp* instances. No session stickiness is
  needed. Set :code:`PROXY_NETWORK` to its address(es), so that Shibboleth
  sees the client address and not the balancer's.

* Every *edusign-app* instance has the same :code:`SECRET_KEY`, and uses the
  shared backends: :code:`DOC_METADATA_CLASS_PATH` set to
  :code:`edusign_webapp.document.metadata.postgres.PostgresqlMD` and
  :code:`STORAGE_CLASS_PATH` set to
  :code:`edusign_webapp.document.storage.s3.S3Storage`, with their variables.
  The sqlite and local file defaults are per container.

* :code:`BACKEND_HOST` resolves to every *edusign-app* instance: with
  :code:`docker run`, start each with :code:`--network-alias edusign-app` on a
  user-defined network; with compose, the service alias in the compose file.
  nginx resolves the name on each request through :code:`RESOLVER`, Docker's
  embedded DNS, which exists only on user-defined networks. On the default
  bridge, set :code:`BACKEND_HOST` to the backend's IP address.

* With a shared logs volume, set :code:`LOG_INSTANCE` on each *edusign-app*
  instance, so they do not write the same log files.

The replay cache of the Shibboleth SP stays per instance. The Shibboleth
project does not recommend clustering it.

Configuration variables
-----------------------

For the edusign-app container
.............................

DEBUG
    Turn on Flask debug mode, and reloading of the code by gunicorn when it changes. It does not change any
    log level; see ``LOG_LEVEL`` and ``GUNICORN_LOG_LEVEL``.

    Default: false

ENVIRONMENT
    Environment the app is running on. Possible values: production, development and e2e.
    The main difference between development and e2e is that in e2e the emails are not sent,
    but stored, to be served as json at /sign/emails.

    Default: `production`

SP_HOSTNAME
    FQDN for the service, as used in the SSL certificate for the NGINX.

    Default: `sp.edusign.docker`

SERVER_NAME
    Flask configuration. No need to set it, it's enough with SP_HOSTNAME.

    Default: the value of SP_HOSTNAME

SESSION_COOKIE_DOMAIN
    Configuration of the Flask session cookie.

    Default: the value of SP_HOSTNAME

SESSION_COOKIE_PATH
    Configuration of the Flask session cookie. Keep it at the default: a change
    leaves returning browsers with two cookies of the same name on different
    paths, and the backend reads the stale one on every request until the
    browser is closed (1.5.2 and 1.5.2r1 shipped with `/` and had to go back).

    Default: `/sign`

SESSION_COOKIE_SECURE
    Configuration of the Flask session cookie.

    Default: True

SESSION_COOKIE_NAME
    Configuration of the Flask session cookie.

    Default: `session`

SESSION_COOKIE_SAMESITE
    Configuration of the Flask session cookie.

    Default: `None`

SECRET_KEY
    Key used by the webapp for encryption, e.g. for the sessions.

    Default: `supersecret`

MAX_FILE_SIZE
    Maximum size of uploadable documents, in bytes, plus 37% more to account for base64 encoding.
    So the default is 28730982, 20971520 (20MiB) plus 20971520 * 37 / 100.

    Default: `28730982`

MAX_FILE_SIZE_FRONT
    Maximum size of uploadable documents, in bytes.

    Default: `20971520`

PREFERRED_URL_SCHEME
    Flask configuration

    Default: `https`

BABEL_DEFAULT_LOCALE
    Babel configuration

    Default: `sv`

BABEL_DEFAULT_TIMEZONE
    Babel configuration

    Default: `UTC`

SUPPORTED_LANGUAGES
    Supported languages, given as `<code>,<display name>` and separated by semicolons

    Default: `en,English;sv,Svenska`

EDUSIGN_API_BASE_URL
    Base URL for the sign service integration API.

    Default: `https://sig.idsec.se/signint/v1/`

EDUSIGN_API_PROFILE_20
    Profile to use in the eduSign API for IdPs that release attributes in the SAML2.0 format.
    All variables with a `_20` suffix have a `_11` suffixed variant, for IdPs that release attributes
    in the SAML1.1 format, to be provided in addition to the `_20` variants.

    Default: `edusign-test`

EDUSIGN_API_USERNAME_20
    Username for Basic Auth for the eduSign API.

    Default: `dummy`

EDUSIGN_API_PASSWORD_20
    Password for Basic Auth for the eduSign API.

    Default: `dummy`

EDUSIGN_API_PROFILE_BANKID
    Profile of the eduSign API to use for the BankID IdP.

    Default: `edusign-bankid-test`

EDUSIGN_API_USERNAME_BANKID
    Username for Basic Auth for the eduSign API for the BankID profile.

    Default: `dummy`

EDUSIGN_API_PASSWORD_BANKID
    Password for Basic Auth for the eduSign API for the BankID profile.

    Default: `dummy`

EDUSIGN_API_PROFILE_FREJA
    Profile of the eduSign API to use for the Freja+ IdP.

    Default: `edusign-freja-test`

EDUSIGN_API_USERNAME_FREJA
    Username for Basic Auth for the eduSign API for the Freja+ profile.

    Default: `dummy`

EDUSIGN_API_PASSWORD_FREJA
    Password for Basic Auth for the eduSign API for the Freja+ profile.

    Default: `dummy`

SIGN_REQUESTER_ID
    This is providedto the integration API to construct the sign request.
    It should be set to the SAML entity ID of the sign service as an SP,
    but any string will do as long as the integration API and the frontend
    app have the same value.

    Default: `https://sig.idsec.se/shibboleth`

VALIDATOR_API_BASE_URL
    URL of the signature validator service.

    Default: `https://sig.idsec.se/sigval/`

SIGNER_ATTRIBUTES_20
    The attributes that are displayed in the image representation of the signature, given as
    :code:`<name>,<friendlyName>`, and separated by semicolons.

    Default: `urn:oid:2.16.840.1.113730.3.1.241,displayName`

SIGNER_ATTRIBUTES_BANKID
    The attributes that are displayed in the image representation of the signature when signing with BankID, given as
    :code:`<name>,<friendlyName>`, and separated by semicolons.

    Default: `urn:oid:2.16.840.1.113730.3.1.241,displayName`

SIGNER_ATTRIBUTES_FREJA
    The attributes that are displayed in the image representation of the signature when signing with Freja+, given as
    :code:`<name>,<friendlyName>`, and separated by semicolons.

    Default: `urn:oid:2.16.840.1.113730.3.1.241,displayName`

AUTHN_ATTRIBUTES_20
    The attributes that are used to make sure that the identity used for signing is the same as the one used for authentication.

    Default: `urn:oid:1.3.6.1.4.1.5923.1.1.1.6,eduPersonPrincipalName`

AUTHN_ATTRIBUTES_BANKID
    The attributes that are used to make sure that the identity used for signing is the same as the one used for authentication - when signing with BankID.

    Default: `urn:oid:1.2.752.29.4.13,personalIdentityNumber`

AUTHN_ATTRIBUTES_FREJA
    The attributes that are used to make sure that the identity used for signing is the same as the one used for authentication - when signing with Freja+.

    Default: `urn:oid:1.2.752.29.4.13,personalIdentityNumber`

SCOPE_WHITELIST
    Comma separated list of domain names, so users having an eppn belonging to those domains can start signing documents.

    Default: `sunet.se,eduid.se`

USER_BLACKLIST
    Comma separated list of eppn's, so users identified by them cannot start signing documents.

    Default: `blacklisted@eduid.se`

USER_WHITELIST
    Comma separated list of eppn's, so users identified by them can start signing documents.

    Default: `whitelisted@eduid.se`

ADMIN_WHITELIST
    Comma separated list of eppn's, so users identified by them can access the admin views at `/admin`.
    Empty means no one can.

    Default: empty

POLLING
    When does the frontend poll the backend for changes in the invitations. One of 'always', 'inviter', 'never'.
    The value 'inviter' indicates to poll only when the user has invited others to sign some document.

    Default: `always`

STORAGE_CLASS_PATH
    Dotted path to the Python class implementing the backend for the sorage of documents with invitations to sign.

    Default: `edusign_webapp.document.storage.local.LocalStorage`

LOCAL_STORAGE_BASE_DIR
    Only needed when `STORAGE_CLASS_PATH` is set to `edusign_webapp.document.storage.local.LocalStorage`.
    Filesystem path pointing to a directory in which to store documents.

    Default: `/tmp`

AWS_ENDPOINT_URL
    Only needed when `STORAGE_CLASS_PATH` is set to `edusign_webapp.document.storage.s3.S3Storage`.
    URL to access S3 bucket. If using GCP, set to https://storage.googleapis.com. If using AWS, do not set it, or set to none

    Default: `none`

AWS_ACCESS_KEY
    Only needed when `STORAGE_CLASS_PATH` is set to `edusign_webapp.document.storage.s3.S3Storage`.
    AWS access key, to be set when `STORAGE_CLASS_PATH` is set to `edusign_webapp.document.storage.s3.S3Storage`.

    Default: `dummy`

AWS_SECRET_ACCESS_KEY
    Only needed when `STORAGE_CLASS_PATH` is set to `edusign_webapp.document.storage.s3.S3Storage`.
    AWS secret access key, to be set when `STORAGE_CLASS_PATH` is set to `edusign_webapp.document.storage.s3.S3Storage`.

    Default: `dummy`

AWS_REGION_NAME
    Only needed when `STORAGE_CLASS_PATH` is set to `edusign_webapp.document.storage.s3.S3Storage`.
    AWS region name, to be set when `STORAGE_CLASS_PATH` is set to `edusign_webapp.document.storage.s3.S3Storage`.

    Default: `eu-north-1`

AWS_BUCKET_NAME
    Only needed when `STORAGE_CLASS_PATH` is set to `edusign_webapp.document.storage.s3.S3Storage`.
    AWS bucket name, to be set when `STORAGE_CLASS_PATH` is set to `edusign_webapp.document.storage.s3.S3Storage`.

    Default: `edusign-storage`

DOC_METADATA_CLASS_PATH
    Dotted path to the Python class implementing the backend for the metadata of invitations to sign.

    Default: `edusign_webapp.document.metadata.sqlite.SqliteMD`

SQLITE_MD_DB_PATH
    Only needed when `DOC_METADATA_CLASS_PATH` is set to `edusign_webapp.document.metadata.sqlite.SqliteMD`.
    Filesystem path pointing to a sqlite db.

    Default: `/tmp/test.db`

REDIS_URL
    Only needed when `DOC_METADATA_CLASS_PATH` is set to `edusign_webapp.document.metadata.redis.RedisMD`.
    URL to connect to Redis.

    Default: `redis://localhost:6379/0`.

ALLOW_BANKID
    Whether to show the UI widget that allows inviters to let invitees sign with BankID or Freja+.

    Default: true

EID_WHITELIST
    Comma separated list of the institutions whose users can allow BankID and Freja+ signatures in their
    invitations, identified by the scope of the users' eppn. The whitelist is shared by both eID methods.
    An entry has one of two forms:

    - `<customer id>:<agreement number>:<scope>` for an institution that is billed for its eID use. The customer
      id and the agreement number go into the eID usage report downloaded from the admin dashboard, and the
      institution gets the quota `EID_QUOTA`.
    - `<scope>` for an institution that is whitelisted without billing. It has no quota and no line in the report.

    The scope must contain a dot. Any other form of entry stops the app at startup with an error naming the
    entry. This includes the old quota forms `<scope>:<quota>` and `<scope>:<quota bankid>:<quota freja>`,
    which must be rewritten.
    The old name of the variable, `BANKID_WHITELIST`, is still read as a fallback.

    Example: `C001:ES-020-T:sunet.se,C002:ES-021-T:kth.se,eduid.se`

    Default: `sunet.se,eduid.se`

EID_QUOTA
    The number of eID authentications included in the monthly base price of every billed institution. An
    authentication is a login or a signature with BankID or Freja+, and the quota counts all eID methods
    together. The admin dashboard shows each institution's monthly use split into within and over the quota.

    Default: `100`

EID_BASE_PRICE
    The monthly base price for a billed institution, in SEK, which includes the `EID_QUOTA` authentications.
    It is the Basis column of the eID usage report. A decimal number with a dot as decimal separator.

    Default: `0`

EXTRA_EID_COST
    The price of each authentication over the quota, in SEK. The Cost column of the eID usage report is
    `EID_BASE_PRICE + EXTRA_EID_COST x` the number of authentications over the quota. A decimal number with a
    dot as decimal separator.

    Default: `0`

NEXTCLOUD_URL
    Base URL of a Nextcloud instance, e.g. `https://cloud.example.se`. When set, the eID usage report dialog
    of the admin dashboard offers a second button that stores the report in that instance, over WebDAV,
    instead of downloading it. The file is `eid-usage-<year>-<month>.txt`. It goes either to a public
    share, with `NEXTCLOUD_SHARE_TOKEN`, or to a folder of a user, with `NEXTCLOUD_USER`.

    Default: empty, the button is not shown.

NEXTCLOUD_SHARE_TOKEN
    Token of a public share of the instance, the last part of its link `https://cloud.example.se/s/<token>`.
    A share of the file drop kind is enough: the report is uploaded into it, and nothing is listed or read.
    When set, the user, password and folder variables below are ignored. A file drop does not let the
    uploader overwrite: a second report for the same month is stored under another name, such as
    `eid-usage-<year>-<month> (2).txt`. Needs Nextcloud 28 or later.

    Default: empty, the report goes to the folder of `NEXTCLOUD_USER`.

NEXTCLOUD_SHARE_PASSWORD
    The password of the share, if it has one.

    Default: empty

NEXTCLOUD_USER
    The Nextcloud user whose files the report is stored in. Not used with `NEXTCLOUD_SHARE_TOKEN`.

    Default: empty

NEXTCLOUD_PASSWORD
    An app password for `NEXTCLOUD_USER`, made in Nextcloud under Settings > Security > Devices & sessions.

    Default: empty

NEXTCLOUD_FOLDER
    Path of the folder under the user's files where the report is stored. It is created if it does not exist,
    and the report overwrites an existing file. Not used with `NEXTCLOUD_SHARE_TOKEN`.

    Default: `eid-reports`

BANKID_IDP
    entityID of the BankID SAML2 IdP

    Default: `https://sandbox.swedenconnect.se/bankid/idp`

BANKID_SSN_ATTR
    SAML2 attribute that carries the Swedish SSN in assertions coming from the BankID IdP.

    Default: `urn:oid:1.2.752.29.4.13`

FREJA_IDP
    entityID of the Freja+ SAML2 IdP

    Default: `https://idp-sweden-connect-valfr-2017-sandbox.test.frejaeid.com`

FREJA_SSN_ATTR
    SAML2 attribute that carries the Swedish SSN in assertions coming from the Freja+ IdP.

    Default: `urn:oid:1.2.752.29.4.13`

MAX_SIGNATURES
    The maximum number of signatures that fit in a document.

    Default: 10

UI_SEND_SIGNED
    Default value for the invitation form field indicating whether to send the final signed document by mail.

    Default: True

UI_SKIP_FINAL
    Default value for the invitation form field indicating whether the inviting user should provide a final signature.

    Default: True

UI_ALLOW_BANKID
    Default value for the "Allow BankID" invitation form field - in case ALLOW_BANKID is True
    Default: False

UI_ORDERED_INVITATIONS
    Default value for the invitation form field indicating whether the invitations should be sent in order.

    Default: False

DEFAULT_LOA
    Default assurance level in the invitation form. Can be one of 'none', 'low', 'medium', 'high'

    Default: none

USER_INFO_DETAIL
    Data to be shown in the user information modal when clicking on the display name in the UI.
    Default: `display_name,mail,mail_aliases,eppn,idp,loa,authn_context`

GUNICORN_WORKERS
    Number of Gunicorn worker processes serving the backend app.

    Default: 1

GUNICORN_WORKER_CLASS
    Gunicorn worker class (e.g. `sync`, `gthread`). Threads (see GUNICORN_WORKER_THREADS)
    require a threaded worker class such as `gthread`.

    Default: `sync`

GUNICORN_WORKER_THREADS
    Number of threads handling requests in each Gunicorn worker.

    Default: 1

GUNICORN_WORKER_TIMEOUT
    Gunicorn worker timeout, in seconds. Workers silent for more than this are killed and restarted.

    Default: 30

GUNICORN_LOG_LEVEL
    Level of gunicorn's own messages in ``edusign-webapp-error.log``: ``debug``, ``info``, ``warning``,
    ``error`` or ``critical``. Another value stops the container at start with a message naming the variable.

    Default: info

LOG_INSTANCE
    Instance part of the gunicorn log file names, ``edusign-webapp-<LOG_INSTANCE>-access.log`` and
    ``-error.log``. Set it when several *edusign-app* instances share the logs volume, so they do not write the
    same files. A literal, or ``hostname`` for the container hostname.

    Default: empty, file names without instance part.

LOG_LEVEL
    Level of the webapp's own log messages, written to ``edusign-webapp-error.log``: ``DEBUG``, ``INFO``,
    ``WARNING``, ``ERROR`` or ``CRITICAL``. At ``DEBUG`` the app logs the traffic with the sign service, the
    SAML attributes of the users and the session, which contain personal data. Another value stops the
    container at start with a message naming the variable.

    Default: INFO

In addition it is necessary to provide the app with access to some SMTP server,
setting the variables `indicated here <https://flask-mailman.readthedocs.io/en/latest/>`_.

MAIL_DEBUG
    Print the SMTP conversation of outgoing mail to ``edusign-webapp-error.log``.

    Default: false

And finally, these variables are used to construct the SAML metadata file.

MD_ENTITY_ID
    SAML entityID

    Default: `https://edusign.sunet.se/shibboleth`

MD_ENTITY_CATEGORIES
    SAML entity categories 

    Default: `http://www.geant.net/uri/dataprotection-code-of-conduct/v1,https://refeds.org/category/code-of-conduct/v2,http://refeds.org/category/research-and-scholarship`

MD_DISPLAY_NAMES
    SAML MDUI display names

    Default: `sv,SUNET eduSIGN - tjänst för e-signaturer;en,SUNET eduSIGN Service`

MD_DESCRIPTIONS
    SAML MDUI descriptions

    Default: `sv,SUNET eduSIGN gör det enkelt att arbeta med e-signaturer;en,SUNET eduSIGN Service makes it easy to electronically sign documents`

MD_INFORMATION_URLS
    SAML MDUI information URLs

    Default: `sv,https://www.sunet.se/services/sakerhet/edusign/;en,https://www.sunet.se/services/sakerhet/edusign/`

MD_PRIVACY_STATEMENT_URLS
    SAML MDUI privacy statement URLs

    Default: `sv,https://wiki.sunet.se/display/info/eduSign+Privacy+Policy?showLanguage=sv_SE;en,https://wiki.sunet.se/display/info/eduSign+Privacy+Policy?showLanguage=en_GB`

MD_SHIBBOLETH_LOCATION
    Base URL for all shibboleth locations (assertion consumer service, etc.)

    Default: `https://edusign.sunet.se/Shibboleth.sso`

MD_SIGNING_CERTIFICATE
    Public key of the certificate used for signing

    Default: cert for https://dev.edusign.sunet.se/shibboleth

MD_ENCRYPTION_CERTIFICATE
    Public key of the certificate used for encryption (can be the same used for signing)

    Default: cert for https://dev.edusign.sunet.se/shibboleth

MD_SERVICE_NAMES
    SAML attribute consuming service names

    Default: `sv,SUNET eduSIGN - tjänst för e-signaturer;en,SUNET eduSIGN Service`

MD_ATTRIBUTES
    Requested attributes

    Default: `eduPersonPrincipalName,urn:oid:1.3.6.1.4.1.5923.1.1.1.6;sn,urn:oid:2.5.4.4;givenName,urn:oid:2.5.4.42;displayName,urn:oid:2.16.840.1.113730.3.1.241;eduPersonAssurance,urn:oid:1.3.6.1.4.1.5923.1.1.1.11;mail,urn:oid:0.9.2342.19200300.100.1.3;mailLocalAddress,urn:oid:2.16.840.1.113730.3.1.13`

MD_ORGANIZATION_NAMES
    SAML Organization names

    Default: `sv,Vetenskapsrådet;en,The Swedish Research Council`

MD_ORGANIZATION_DISPLAY_NAMES
    SAML Organization display names

    Default: `sv,Sunet;en,Sunet`

MD_ORGANIZATION_URLS
    SAML Organization URLs

    Default: `sv,https://www.sunet.se;en,https://www.sunet.se`

MD_TECHNICAL_CONTACT_NAME
    SAML Technical contact name

    Default: `SUNET`

MD_TECHNICAL_CONTACT_EMAIL
    SAML Technical contact email

    Default: `mailto:noc@sunet.se`

MD_ADMINISTRATIVE_CONTACT_NAME
    SAML Administrative contact name

    Default: `SUNET`

MD_ADMINISTRATIVE_CONTACT_EMAIL
    SAML Administrative contact email

    Default: `mailto:noc@sunet.se`

MD_SUPPORT_CONTACT_NAME
    SAML support contact name

    Default: `SUNET`

MD_SUPPORT_CONTACT_EMAIL
    SAML support contact email

    Default: `mailto:noc@sunet.se`

MD_SECURITY_CONTACT_NAME
    SAML security contact name

    Default: `SUNET`

MD_SECURITY_CONTACT_EMAIL
    SAML security contact email

    Default: `mailto:cert@cert.sunet.se`

For the edusign-sp container
............................

SP_HOSTNAME
    FQDN for the service, as used in the SSL certificate for the NGINX.

    Default: `sp.edusign.docker`

MAX_FILE_SIZE
    Maximum size of uploadable documents, in a format that NGINX understands, e.g. `20M`.

    Default: `20M`

PROXY_NETWORK
    If the NGINX server is behind a proxy server / load balancer, it needs to know the network address(es) of the proxy
    to be able to recover the real IP from the client. A whitespace-separated list of IP addresses or CIDR masks, e.g.
    ``172.18.0.0/16``. The client address is then taken from the ``X-Forwarded-For`` header sent by the proxy, and
    Shibboleth's client address check (and ``BROKEN_NETWORKS``) sees the client instead of the proxy. Default: empty.

KEYDIR_REQUIRE
    Set to ``1`` to make the *sp* container exit at start when the Shibboleth SP key, certificate or the session
    recovery key (``sealer.keys``) is missing under ``KEYDIR``, instead of generating them. For deployments with
    *sp* instances on several hosts, where these files are distributed beforehand and must be identical. A
    distributed key file needs no particular owner or mode: at each start the container copies it to a file
    that ``_shibd``, the user shibd runs as, can read. Default: empty, missing files are generated.

DISCO_URL
    URL of SAML discovery service to provide to Shibboleth SP.

    Default: `https://md.nordu.net/role/idp.ds`

BANKID_ENTITY_ID
    EntityID of the BankID SAML IdP, used to configure the ``/Login/BankID`` SessionInitiator.

    Default: `https://sandbox.swedenconnect.se/bankid/idp`

FREJA_ENTITY_ID
    EntityID of the Freja+ SAML IdP, used to configure the ``/Login/Freja`` SessionInitiator.

    Default: `https://idp-sweden-connect-valfr-2017-sandbox.test.frejaeid.com`

BROKEN_NETWORKS
    Networks where the client address changes between requests, as a whitespace-separated
    list of CIDR masks, e.g. ``130.237.0.0/16 2001:6b0:1::/48``. The Shibboleth SP binds a
    session to the client address and treats a request from another address as having no
    session, which sends the user back to login. With this variable set
    (``SessionCache/@unreliableNetworks``), the session is kept when the address recorded in
    it and the current one both lie in one listed network. Empty: no relaxation.

    Default: empty

BANKID_MD_PATH
    Path to an XML file with the BankID metadata. Only used if a local-file ``MetadataProvider`` is
    enabled; in the default configuration BankID and Freja+ metadata is obtained from the MDQ feed
    configured with the ``MDQ_*_EID`` variables below.

    Default: `/etc/shibboleth/bankid-metadata.xml`

MDQ_BASE_URL
    Base URL for the MDQ server providing the federation (SWAMID) metadata.

    Default: `https://mds.swamid.se/qa/`

MDQ_SIGNER_CERT
    Path, within the container, to the certificate used to validate the signature of the metadata
    served by ``MDQ_BASE_URL``.

    No Default.

MDQ_SIGNER_CERT_URL
    URL from which to download the ``MDQ_BASE_URL`` metadata signing certificate.

    Default: `https://mds.swamid.se/qa/md/swamid-qa.crt`

MD_FILE_URL
    URL for the metadata file providing the BankID / Freja+ (Sweden Connect eID) metadata.
    This is the feed actually used to resolve the BankID and Freja+ IdPs.

    Default: `https://qa.md.swedenconnect.se/role/idp.xml`

MD_SIGNER_CERT
    Path, within the container, to the certificate used to validate the signature of the metadata
    served at ``MD_FILE_URL``.

    Default: `md-signer2.crt`

MD_SIGNER_CERT_URL
    URL from which to download the ``MD_FILE_URL`` metadata signing certificate.

    Default: `https://mds.swamid.se/qa/md/swamid-qa.crt`

BACKEND_HOST
    The hostname of the container running the backend WSGI app. nginx resolves it on each request, so with
    several backend instances behind the name (a compose network alias, a service name) the requests are spread
    over all of them, including instances started later.

    Default: edusign-app

RESOLVER
    The DNS server nginx uses to resolve ``BACKEND_HOST``.

    Default: 127.0.0.11, Docker's embedded DNS

BACKEND_PORT
    The TCP port the WSGI app is listening at.

    Default: 8080

BACKEND_SCHEME
    The protocol to access the WSGI app.

    Default: http

NGINX_LOG_LEVEL
    Level of ``nginx-error.log``: ``debug``, ``info``, ``notice``, ``warn``, ``error``, ``crit``, ``alert``
    or ``emerg``. Another value stops the container at start with a message naming the variable.

    Default: crit

SHIB_NATIVE_LOG_LEVEL
    Level of ``/var/log/shibboleth/native.log``, written by the shibauthorizer and shibresponder processes of
    the Shibboleth SP: ``DEBUG``, ``INFO``, ``NOTICE``, ``WARN``, ``ERROR``, ``CRIT``, ``ALERT`` or ``FATAL``.
    Another value stops the container at start with a message naming the variable. The file is inside the
    container, not on the logs volume.

    Default: WARN

SHIBD_LOG_LEVEL
    Level of ``/var/log/shibboleth/shibd.log``, written by shibd, with the same names as
    ``SHIB_NATIVE_LOG_LEVEL``. ``shibd_warn.log`` keeps its own WARN threshold and ``transaction.log`` is not
    affected. At ``DEBUG`` the file rotates quickly (1 MB, 10 kept), so older entries are lost fast. The files
    are inside the container, not on the logs volume.

    Default: INFO

ACMEPROXY
    For the .well-known/acme-challenge nginx location for letsencrypt.

Home Page (Anonymous)
.....................

The anonymous home page at the root of the site takes its content from markdown documents.
There are English and Swedish default md docs under version control, in the
`edusign-app repo <https://github.com/SUNET/edusign-app/tree/master/backend/src/edusign_webapp/md>`_.
These can be overriden by documents `/etc/edusign/home-en.md` and `/etc/edusign/home-sv.md`,
in the `edusign-app` container.
edusign-app:/backend/src/edusign_webapp/md/
