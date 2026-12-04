

Upgrade from 1.5.X to 1.6.2
---------------------------

This upgrade makes it possible to run several `edusign-sp` and `edusign-app`
instances behind one hostname (see "Running several instances" in README.rst).
A single-instance deployment is affected by the first two points only.

1. The SP key and certificate, and the HTTPS certificate, live under `KEYDIR`,
   whose default moved from `/etc/ssl` to `/opt/spkeys`. A deployment that
   copies these files into the container must copy them to the new path, or
   set `KEYDIR=/etc/ssl` to keep the old layout. Missing files are still
   generated at start. Mount the directory as a volume, so that the files
   survive the container.

2. The Shibboleth session cookie now carries the session data, encrypted with
   the key in `KEYDIR/private/sealer.keys`, so that any `edusign-sp` instance
   can serve it (Shibboleth session recovery; `relayState` is a cookie too).
   The key is generated on first start when missing. Guard it like the SP
   private key. A session recovered this way has no idle timeout, only the
   fixed lifetime of 8 hours.

3. nginx in `edusign-sp` resolves `BACKEND_HOST` on each request, through the
   DNS server in `RESOLVER` (default `127.0.0.11`, Docker's embedded DNS, which
   exists only on user-defined networks). On the default bridge network, set
   `BACKEND_HOST` to the backend's IP address.

4. New `edusign-sp` variables: `PROXY_NETWORK` (addresses of the proxies / load
   balancers in front of nginx; the client address is then taken from
   `X-Forwarded-For`, which Shibboleth's address check needs), `KEYDIR_REQUIRE`
   (refuse to start when a key file is missing, for several hosts), `RESOLVER`.
   New `edusign-app` variable: `LOG_INSTANCE` (instance part of the gunicorn
   log file names, for a shared logs volume). All default to the previous
   behaviour.

5. Log levels are variables, all defaulting to the previous behaviour. For
   `edusign-sp`: `NGINX_LOG_LEVEL` (`crit`), `SHIB_NATIVE_LOG_LEVEL` (`WARN`,
   the shibauthorizer and shibresponder log) and `SHIBD_LOG_LEVEL` (`INFO`).
   For `edusign-app`: `GUNICORN_LOG_LEVEL` (`info`) and `LOG_LEVEL` (`INFO`,
   the webapp's own messages). An unknown level stops the container at start.
   Two changes for users of `docker-compose.yml`: `DEBUG` now defaults to
   `false` there, matching the image and the README, and
   `MAIL_DEBUG` is its own variable (default `false`) instead of following
   `DEBUG`; set it explicitly to keep SMTP debugging.

6. The admin dashboard can store the monthly eID usage report in a public
   share of a Nextcloud instance, for a receiver that hands out a file drop
   link instead of an account. Set `NEXTCLOUD_URL` on the `edusign-app`
   container as before, and two new variables:

   * NEXTCLOUD_SHARE_TOKEN: the token of the share, the last part of its link
     `https://cloud.example.se/s/<token>`. A file drop share is enough. When
     set, `NEXTCLOUD_USER`, `NEXTCLOUD_PASSWORD` and `NEXTCLOUD_FOLDER` are
     ignored. Default: empty.
   * NEXTCLOUD_SHARE_PASSWORD: the password of the share, if it has one.
     Default: empty.

   The report is uploaded into the share as `eid-usage-<year>-<month>.txt`. A
   file drop does not let the uploader overwrite, so a second upload of the
   same month is stored under another name, such as
   `eid-usage-<year>-<month> (2).txt`. Needs Nextcloud 28 or later.

7. Documents above about 15 MB could not be signed, although `MAX_FILE_SIZE_FRONT`
   allows 20 MiB. A document reaches signservice-integration-rest Base64-encoded
   as one JSON string value, and the JSON parser limits such a value to
   20000000 characters. The service answered 400 `Failed to read request`.
   Version 2.4.1 of signservice-integration-rest makes the limit a setting:

   * signservice.json.max-string-length: the maximum length, in characters, of
     one JSON string value. Default: `20000000`.

   For users of `docker-compose.yml`: the submodule `ss-dev-src/integration-rest`
   is now at the tag `2.4.1-release`, and
   `ss-dev-config/integration-rest/application-dev.properties` sets the value
   to `40000000`. Run `git submodule update --init` and rebuild the
   `integration-rest` image.

   For other deployments: run signservice-integration-rest 2.4.1 or later, and
   set the property, or the environment variable
   `SIGNSERVICE_JSON_MAX_STRING_LENGTH`. A policy with `stateless=false` needs
   4/3 of the largest document in bytes, and a policy with `stateless=true`
   needs 16/9. For 20 MiB these are 27962027 and 37282703, so `40000000`
   covers both. Raise the value in proportion when `MAX_FILE_SIZE_FRONT` is
   raised.

8. shibd no longer reads the SP key and `sealer.keys` under `KEYDIR` directly.
   At each start the container copies them to `/run/shibboleth/sp-key.pem` and
   `/run/shibboleth/sealer.keys`, owned by `_shibd` with mode 600, and shibd
   reads the copies. So a key file that is distributed by hand or mounted from
   the host needs no particular owner or mode, and can be mounted read-only.
   Restart the container after replacing either file: an instance reads them
   at its start only.

   The container does not write `/etc/passwd` or `/etc/group`. Both can be
   mounted from the host, read-only. They must define the user and group
   `_shibd` and the user `www-data`.

9. The `edusign-sp` image has the fix for the Shibboleth SP security advisory
   of 2026-11-30
   (https://shibboleth.net/community/advisories/secadv_20261130.txt). The
   advisory is critical: through the SAML 2 ECP endpoint, which is enabled by
   default, an unauthenticated attacker can forge a session with any content.
   The image is built on Debian trixie, which fixes it in the package
   `libsaml13`, version 3.3.1-2+deb13u1. The build fails if the installed
   package is older.

   The endpoints are left as they are; no configuration change is needed.
   Debian patched OpenSAML 3.3.1, so the log of shibd reports
   `OpenSAML-C 3.3.1`, not the 3.3.2 that the advisory names. To check a
   running container, run `dpkg-query -W libsaml13` in it.

   An `edusign-sp` image of 1.6.2 built before the package was published is
   vulnerable. Rebuild it without cache, or pull the new image. The 1.5.2 line
   is protected in another way, see the upgrade to 1.5.2r27.


Upgrade from 1.5.2r26 to 1.5.2r27
---------------------------------

This upgrade protects the `edusign-sp` container against the Shibboleth SP
security advisory of 2026-11-30
(https://shibboleth.net/community/advisories/secadv_20261130.txt). The advisory
is critical: through the SAML 2 ECP endpoint, which is enabled by default, an
unauthenticated attacker can forge a session with any content. Every earlier
`edusign-sp` image is affected. No configuration change is needed.

1. The image no longer has the ECP endpoint (`/Shibboleth.sso/SAML2/ECP`), nor
   the SOAP endpoints `/Shibboleth.sso/SLO/SOAP`, `/Shibboleth.sso/NIM/SOAP`
   and `/Shibboleth.sso/Artifact/SOAP`. They are removed from
   `/etc/shibboleth/protocols.xml` when the image is built. This is the
   mitigation that the advisory describes. eduSign does not use these
   endpoints, and login is not affected.

2. The fixed library, OpenSAML 3.3.2, is not in the image: Debian bookworm,
   which the image is built on, has no fixed package. The log of shibd still
   reports `OpenSAML-C 3.2.1`. The protection is the absence of the endpoints.
   Do not add an ECP or SOAP endpoint to the Shibboleth configuration of this
   image.

3. To check a running container, request
   `https://<SP_HOSTNAME>/Shibboleth.sso/SAML2/ECP`. The answer must be an
   error page that says "Shibboleth handler invoked at an unconfigured
   location".

4. A container that was mitigated by hand, by editing `protocols.xml` inside
   it, loses that edit when it is recreated. Recreate it from this image.

5. The SP metadata registered with a federation may still list the removed
   endpoints. A request to them gets the error of point 3. Refresh the
   registration from `/Shibboleth.sso/Metadata` when convenient.


Upgrade from 1.5.2r25 to 1.5.2r26
---------------------------------

This upgrade fixes the start of the `edusign-sp` container in a deployment
that mounts `/etc/passwd`, `/etc/group` or the keys under `/etc/ssl` from the
host. Versions 1.5.2r23 to 1.5.2r25 added `_shibd` to the group `ssl-cert` at
each start. That stopped the container when `/etc/group` was mounted, with
"cannot open /etc/passwd" for a read-only mount and "failure while writing
changes to /etc/group" for a writable one. Other deployments are not affected.

1. The container no longer writes `/etc/passwd` or `/etc/group`. Both can be
   mounted from the host, read-only. They must define the user and group
   `_shibd` and the user `www-data`. `_shibd` does not have to be in the group
   `ssl-cert`.

2. The SP key at `/etc/ssl/private/shibsp-<SP_HOSTNAME>.key` no longer has to
   be readable by `_shibd`. At each start the container copies it to
   `/run/shibboleth/sp-key.pem`, owned by `_shibd` with mode 600, and shibd
   reads the copy. The key can be mounted read-only, with any owner and mode.
   Restart the container after replacing the key.

3. With `/etc/ssl` mounted read-only, the SP key and certificate and the HTTPS
   key and certificate must exist there. A missing one is generated at start,
   which fails on a read-only mount.


Upgrade from 1.5.2r7 to 1.5.2r22
--------------------------------

This upgrade changes how eID use is whitelisted and billed, adds a monthly eID
usage report to the admin dashboard, and makes the `edusign-sp` container keep
sessions on networks that change the client address. To upgrade:

1. Rewrite the `EID_WHITELIST` entries on the `edusign-app` container. An entry
   is now either `<customer id>:<agreement number>:<scope>`, for an institution
   billed for its eID use, or a bare `<scope>`, for one whitelisted without
   billing. The quota forms `<scope>:<quota>` and
   `<scope>:<quota bankid>:<quota freja>` are no longer accepted: an entry in an
   old form stops the container at startup with an error naming the entry.

   The quota is now one for all eID methods together and the same for every
   billed institution. Billing is configured with three new variables:

   * EID_QUOTA: authentications (logins and signatures, all eID methods together)
     included in the monthly base price (default `100`)
   * EID_BASE_PRICE: the monthly base price in SEK (default `0`)
   * EXTRA_EID_COST: the price in SEK of each authentication over the quota
     (default `0`)

   The admin dashboard downloads a monthly eID usage report with one line per
   billed institution.

2. Users on networks that present a different client address on successive
   requests are sent back to login on every request, since the Shibboleth SP
   binds a session to the client address. The new `edusign-sp` variable
   `BROKEN_NETWORKS` lists such networks, as a whitespace-separated list of
   CIDR masks (Shibboleth `SessionCache/@unreliableNetworks`). A session is
   kept when the address recorded in it and the current one both lie in one
   listed network. Default: empty, no change in behaviour.

3. Optionally let the admin dashboard store the monthly eID usage report in a
   folder of a Nextcloud instance (e.g. SUNET Drive) instead of downloading
   it. When configured, the report dialog offers a second button that uploads
   the report over WebDAV as `eid-usage-<year>-<month>.txt`, overwriting an
   existing file. Four new `edusign-app` variables:

   * NEXTCLOUD_URL: base URL of the instance, e.g. `https://cloud.example.se`.
     Default: empty, the button is not shown.
   * NEXTCLOUD_USER: the Nextcloud user whose files the report is stored in.
   * NEXTCLOUD_PASSWORD: an app password for that user, made in Nextcloud
     under Settings > Security > Devices & sessions.
   * NEXTCLOUD_FOLDER: path of the folder under the user's files. It is
     created if it does not exist. Default: `eid-reports`.

4. In the `edusign-sp` container, shibd now runs as the user `_shibd`. If you
   mount your own SP key at `/etc/ssl/private/shibsp-<SP_HOSTNAME>.key`, it
   must be readable by that user: owned by `_shibd` with mode 600, or group
   `ssl-cert` with mode 640. A key generated at start already is. This holds
   for 1.5.2r22 to 1.5.2r25 only, see the upgrade to 1.5.2r26.


Upgrade from 1.4.X to 1.5.2r7
-----------------------------

This upgrade adds the possibility to sign with BankID and Freja+. Both methods
integrate the webapp with the Sweden Connect federation and share most of the
configuration. To enable them:

1. Integrate the webapp as an SP in the Sweden Connect federation. To use the
   sandbox, register here: `https://eid.svelegtest.se/mdreg/home`. The
   AttributeConsumingService should require the personalIdentityNumber
   (urn:oid:1.2.752.29.4.13) attribute.

2. Enable signing with BankID and Freja+. The `edusign-app` container variable
   `ALLOW_BANKID` controls the widget that lets inviters request BankID / Freja+
   signatures, and governs both methods. As of 1.5.2 it defaults to `True`
   (previously `False`); set it explicitly to `False` to hide the widget.

3. Configure dedicated REST API profiles that can construct sign requests to be
   signed with BankID and Freja+. The `edusign-app` container has to be provided
   with these new config variables (one set per method):

   * EDUSIGN_API_PROFILE_BANKID / EDUSIGN_API_PROFILE_FREJA: Name of the profile
   * EDUSIGN_API_USERNAME_BANKID / EDUSIGN_API_USERNAME_FREJA: Basic Auth username for the profile
   * EDUSIGN_API_PASSWORD_BANKID / EDUSIGN_API_PASSWORD_FREJA: Basic Auth password of the profile

4. Configure the `edusign-app` container with the entityIDs of the BankID and
   Freja+ IdPs in Sweden Connect:

   * BANKID_IDP. For the sandbox: `https://sandbox.swedenconnect.se/bankid/idp`
   * FREJA_IDP. For the sandbox: `https://idp-sweden-connect-valfr-2017-sandbox.test.frejaeid.com`

5. Configure the `edusign-sp` container with the same entityIDs, so the
   `/Login/BankID` and `/Login/Freja` SessionInitiators are configured:

   * BANKID_ENTITY_ID
   * FREJA_ENTITY_ID

6. Provide the `edusign-sp` container with the Sweden Connect (eID) metadata. This
   cannot be obtained from an MDQ feed, (shibboleth does not like 2 MDQ feeds), so
   we have to use the published metadata file:

   * MD_FILE_URL: URL of the metadata file
   * MD_SIGNER_CERT: path, within the container, to the md signing certificate
   * MD_SIGNER_CERT_URL: URL to download the feed signing certificate

   For the SWAMID QA feed these point at `https://qa.md.swedenconnect.se/role/idp.xml`.

7. Optionally adjust the attributes used for BankID / Freja+ signatures. The
   defaults match the Swedish SSN / displayName, and can be overridden in the
   `edusign-app` container with (one variable per method):

   * SIGNER_ATTRIBUTES_BANKID / SIGNER_ATTRIBUTES_FREJA: attributes shown in the signature image (default `urn:oid:2.16.840.1.113730.3.1.241,displayName`)
   * AUTHN_ATTRIBUTES_BANKID / AUTHN_ATTRIBUTES_FREJA: attributes used to match the signing and authenticating identities (default `urn:oid:1.2.752.29.4.13,personalIdentityNumber`)
   * BANKID_SSN_ATTR / FREJA_SSN_ATTR: SAML2 attribute carrying the Swedish SSN (default `urn:oid:1.2.752.29.4.13`)

8. The scopes allowed to request BankID / Freja+ signatures are controlled by the
   `EID_WHITELIST` variable on the `edusign-app` container (shared by both
   methods). Default: `sunet.se,eduid.se`. Entries can carry the number of paid
   signatures per method, shown as quotas in the admin dashboard:
   `<scope>:<quota bankid>:<quota freja>`, or `<scope>:<quota>` for a common quota.
   The variable was previously named `BANKID_WHITELIST`; the old name is still
   read as a fallback when `EID_WHITELIST` is not set.

9. The admin views at `/admin` are now reachable through the front `edusign-sp`
   (secured by Shibboleth) instead of being blocked by nginx. The `edusign-app`
   container serves them only to the eppn's listed in the new `ADMIN_WHITELIST`
   variable (comma-separated, exact eppn's). Its default is empty, meaning no
   one is allowed, so existing deployments keep `/admin` closed until you set
   it. In-network callers that reach the backend directly (e.g. a cleanup cron
   job) must now send an `Edupersonprincipalname-20` header with a whitelisted
   eppn.
