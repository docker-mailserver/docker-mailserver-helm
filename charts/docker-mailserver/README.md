# docker-mailserver Helm Chart

## Contents

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
  - [Volume](#volume)
  - [ConfigMaps](#configmaps)
  - [Secrets](#secrets)
- [Values YAML](#values-yaml)
  - [Environment Variables](#environment-variables)
  - [Minimal Configuration](#minimal-configuration)
  - [Certificate](#certificate)
- [Ports](#ports)
  - [Rspamd web interface and metrics](#rspamd-web-interface-and-metrics)
- [Persistence](#persistence)
  - [Backing Storage](#backing-storage)
    - [Generic / All](#generic--all)
    - [NFS](#nfs)
- [Upgrading to Version 8](#upgrading-to-version-8)
- [Upgrading to Version 7](#upgrading-to-version-7)
- [Upgrading to Version 6](#upgrading-to-version-6)
- [Upgrading to Version 5](#upgrading-to-version-5)
- [Upgrading to Version 3.0.0](#upgrading-to-version-3)
- [Development](#development)
  - [Testing](#testing)

(Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc.go))

## Introduction

This chart deploys [docker-mailserver](https://github.com/docker-mailserver/docker-mailserver) into a
Kubernetes cluster. docker-mailserver is a production-ready, fullstack mail server that supports SMTP, IMAP, LDAP, Anti-spam, Anti-virus, etc.). Just as importantly, it is designed to be simple to install and configure.

!!WARNING!! - Version 3.0.0 is not backwards compatible with previous versions. Please refer to the [upgrade](#upgrading-to-version-3) section for more information.

## Prerequisites

- [Helm](https://helm.sh)
- A [Kubernetes](https://kubernetes.io/releases/) cluster with persistent storage and access to email [ports](https://docker-mailserver.github.io/docker-mailserver/latest/config/security/understanding-the-ports/#overview-of-email-ports)
- A custom domain name (for example, example.com)
- Correctly configured [DNS](https://docker-mailserver.github.io/docker-mailserver/latest/usage/#minimal-dns-setup)
- [Cert Manager](https://cert-manager.io/docs/) or a similar tool to create and renew TLS certificates

## Getting Started

Setting up docker-mailserver requires generating a number of configuration [files](https://docker-mailserver.github.io/docker-mailserver/latest/config/advanced/optional-config/). To make this easier, docker-mailserver includes a `setup` command that can generate these files.

To get started, first configure the firewall on your cluster to allow connections to ports 25 (imap), 465 (submissions), 587 (submission) and 993 (imaps) from any IP address.

If you have a LoadBalancer service routing traffic to your ingress controller, configure it to pass through the mail ports. 

Then, configure your ingress controller (or Gateway) to [pass through the email ports](https://docker-mailserver.github.io/docker-mailserver/latest/config/advanced/kubernetes/#using-the-proxy-protocol).

Next, manually create a TLS Certificate, setting `metadata.name` and `spec.secretName` to the same value.  Also set the fully-qualified domain name for your mail server in `spec.dnsNames` and `spec.issuerRef.name` to the name of an Issuer or ClusterIssuer, and `spec.issuerRef.kind` to `Issuer` or `ClusterIssuer`.
```yaml
apiVersion: cert-manager.io/v1
kind: Certificate

metadata:
  name: mail-tls-certificate-rsa

spec:
  secretName: mail-tls-certificate-rsa
  isCA: false
  privateKey:
    algorithm: RSA
    encoding: PKCS1
    size: 2048
  dnsNames: [mail.example.com]
  issuerRef:
    name: letsencrypt-production
    kind: Issuer
```
```console
kubectl apply -f certificate.yaml --namespace mail
```

Then add the helm repo:
```console
helm repo add docker-mailserver https://docker-mailserver.github.io/docker-mailserver-helm
```

Create a Helm values file. See the comments in [values.yaml](https://github.com/docker-mailserver/docker-mailserver-helm/blob/master/charts/docker-mailserver/values.yaml) to understand all the options, or create a minimal file like this (where `mail-tls-certificate-rsa` is the name of the certificate you previously created and `example.com` is the name of your domain):
```yaml
## Specify the name of a TLS secret that contains a certificate and private key for your email domain.
## See https://kubernetes.io/docs/concepts/configuration/secret/#tls-secrets
certificate: mail-tls-certificate-rsa

deployment:
  env:
    OVERRIDE_HOSTNAME: example.com       # You must OVERRIDE this!
```
If you're using the HAProxy ingress controller, configure it to send PROXY Protocol to the docker-mailserver ports, by appending this to your values file:
```yaml
service:
  annotations:
    haproxy.org/send-proxy-protocol: proxy-v2
```

Then install docker-mailserver using the values file:

```console
helm upgrade --install docker-mailserver docker-mailserver/docker-mailserver --namespace mail --create-namespace -f values.yaml
```

Next open a command prompt to the running container.

```console
kubectl exec -it --namespace mail deploy/docker-mailserver -- bash
```

And now create a new account for Postfix and Dovecot.

```console
kubectl exec -it --namespace mail deploy/docker-mailserver -- bash

setup email add user@example.com password
```

Alternatively you can do it one step like this:

```console
$kubectl exec -it --namespace mail deploy/docker-mailserver -- setup email add user@example.com password
```

Account information will be saved in a file `postfix-accounts.cf` in the container path:

```console
cat /tmp/docker-mailserver/postfix-accounts.cf
```

This path is [mapped](#persistence) to a Kubernetes Volume.

Optionally (but reccomended), create a [`NetworkPolicy`](https://kubernetes.io/docs/concepts/services-networking/network-policies/) that only allows appropriate pods to connect to the DMS pod.

## Configuration

Assuming you still have a command prompt [open](#getting-started) in the running container, run the setup command to see additional configuration options:

```console
setup
```

As you run various setup commands, additional files will be generated. At a minimum you will want to run:

```console
setup email add user@example.com password
setup config dkim keysize 2048 domain 'example.com'
```

These paths are stored to the container path `/tmp/docker-mailserver` which is [mapped](#persistence) to a Kubernetes Volume.

### Volume

Configuration files are stored on a Kubernetes [volume](#persistence) mounted at `/tmp/docker-mailserver` in the container. The PVC is named `mail-config`. You can of course add additional configuration files to the volume as needed.

### ConfigMaps

Its is also possible to use ConfigMaps to mount configuration files in the container. This is done by adding to  the `configFiles` key in a custom `values.yaml` file. For more information please see the [documentation](./values.yaml#L453) in values.yaml

### Secrets

Secrets can also be used to mount configuration files in the container. For example, dkim keys could be stored in a secret as opposed to a file in the `mail-config` volume. Once again, for more information please see the [documentation](./values.yaml#L610) in values.yaml

## Values YAML

In addition to the configuration files generated above, the `values.yaml` file contains a number of knobs for customizing the docker-mailserver installation. Please refer to the extensive comments in [values.yaml](./values.yaml) for additional information.

### Environment Variables

Included in the knobs are **many** environment variables which allow you to customize the behaviour of `docker-mailserver`. These environment variables are documented in the `docker-mailserver's` [configuration](https://docker-mailserver.github.io/docker-mailserver/latest/config/environment/) page. Note that `docker-mailserver` expects any true/false values to be set as numbers (1/0) rather than boolean values (true/false).

By default, the Chart enables `rspamd` and disables `amavis`, `opendkim`, `opendmarc`, `policyd-spf` and `clamav`. Since docker-mailserver 18 these are the defaults of the image too, and it is the setup [recommended](https://docker-mailserver.github.io/docker-mailserver/latest/config/best-practices/dkim_dmarc_spf/) by the `docker-mailserver` project.

Once you have created your own values.yaml files, then redeploy the chart like this:

```console
helm upgrade docker-mailserver docker-mailserver --namespace mail --values <path_to_values.yaml>
```

You can also override individual configuration setting with `helm upgrade --set`, specifying each parameter using the `--set key=value[,key=value]` argument to `helm install`. For example:

```console
$helm upgrade docker-mailserver docker-mailserver --namespace mail --set pod.dockermailserver.image="your/image:1.0.0"
```

### Minimal Configuration

There are various settings in `values.yaml` that you must override.

| Parameter                            | Description                          | Default          |
| ------------------------------------ | ------------------------------------ | ---------------- |
| deployment.env.[OVERRIDE_HOSTNAME](https://docker-mailserver.github.io/docker-mailserver/latest/config/environment/#override_hostname) | The hostname to be presented on SMTP banners        | mail.example.com |
| `certificate`              | Name of a Kubernetes secret that stores TLS certificate for your mail domain |    |

### Certificate

You will need to setup a TLS certificate for your email domain. The easiest way to do this is use [cert-manager](https://cert-manager.io/).

Once you acquire a certificate, you will need to store it in a TLS secret in the docker-mailserver namespace. Once you have done that, update the values.yaml file like this:

```yaml
certificate: my-certificate-secret
```

The chart will then automatically copy the certificate and private key to the `/tmp/dms/custom-certs` directory in the container and correctly set the `SSL_CERT_PATH` and `SSL_KEY_PATH` environment variables.

## Ports

If you are running on a bare-metal Kubernetes cluster, you will have to expose ports to the internet to receive and send emails. In addition, you need to make sure that `docker-mailserver` receives the correct client IP address so that spam filtering works.

This can get a bit complicated, as explained in the `docker-mailserver` [documentation][dms-docs::k8s::network-config].

One approach to preserving the client IP address is to [use the PROXY protocol][dms-docs::k8s::proxy-protocol].

The Helm chart supports the use of the proxy protocol via the `proxyProtocol` key. Since 8.0.0 `proxyProtocol.enabled` is `false` by default, as in docker-mailserver itself; before that it was `true`. Set it to `true` to opt in, and keep `trustedNetworks` as narrow as possible; the default covers the private IP network ranges typically used inside a cluster. The chart passes `trustedNetworks` to docker-mailserver as [`PROXY_PROTOCOL_TRUSTED_NETWORKS`](https://docker-mailserver.github.io/docker-mailserver/latest/config/environment/#proxy_protocol_trusted_networks), which opens the PROXY protocol ports.

```yaml
proxyProtocol:
  enabled: true
  # List of sources (in CIDR format, space-separated) to permit PROXY protocol from
  trustedNetworks: "10.0.0.0/8 192.168.0.0/16 172.16.0.0/12"
  firewall: true
```

Additionally, you will need to enable `proxyProtocol` for your loadbalancer.
- If you are using a cloud service they will most likely have documentation on how to do this for their loadbalancer.
- If you are using k3s then this is [currently impossible][k3s-klipperlb-pp] with the default components.

For security, you should narrow `trustedNetworks` to the actual range of IP addresses used by your ingress controller pods, and be certain to exclude any IP ranges gatewayed from IPv6 to v4 or vice versa.
Also note that any compromised container in the cluster could use the PROXY protocol to evade some security measures, so set a `NetworkPolicy` that only allows the appropriate pods to connect to the DMS pod. This matters most for the Postfix ports 12525, 10587 and 10465, because Postfix cannot limit who sends a PROXY header. They land in the same Service as port 25, so with `service.type: LoadBalancer` or `NodePort` anyone who can reach that Service can send a forged header: the sender picks the IP address the spam checks see, and with `DMS_TRUSTED_NETWORKS` set to anything but `none` port 12525 becomes an open relay for them.

Set `proxyProtocol.firewall` to `true`, so docker-mailserver drops other sources on those three ports with `nftables`. This needs the `NET_ADMIN` capability. Note that the firewall matches the source address as the pod sees it, which is the address after NAT: with the default `externalTrafficPolicy: Cluster` that is usually a node address and therefore inside `trustedNetworks`, so the firewall does not help there. Use `externalTrafficPolicy: Local`, or a `NetworkPolicy`, or keep the PROXY ports off. To make that hard to miss, the Chart refuses to render when `service.type` is `LoadBalancer` or `NodePort` while the PROXY ports are enabled and `proxyProtocol.firewall` is `false`. If a `NetworkPolicy` already restricts those ports, set `proxyProtocol.allowUnprotectedPorts: true` to accept the exposure and render anyway.

Enabling the PROXY protocol will create an additional port for each protocol (by adding 10,000 to the standard port value) that is configured to understand the PROXY protocol. Thus:

| Protocol    | Regular Port | PROXY Protocol Port |
| ----------  |--------------|---------------------|
| smtp        | 25           | 12525               |
| submissions | 465          | 10465               |
| submission  | 587          | 10587               |
| imap        | 143          | 10143               |
| imaps       | 993          | 10993               |
| pop3        | 110          | 10110               |
| pop3s       | 995          | 10995               |
| managesieve | 4190         | 14190               |

If you do not enable the PROXY protocol and your mail server is not exposed using a load-balancer service with an external traffic policy in "Local" mode, then all incoming mail traffic will look like it comes from a local Kubernetes cluster IP.

[dms-docs::k8s::network-config]: https://docker-mailserver.github.io/docker-mailserver/latest/config/advanced/kubernetes/#exposing-your-mail-server-to-the-outside-world
[dms-docs::k8s::proxy-protocol]: https://docker-mailserver.github.io/docker-mailserver/latest/config/advanced/kubernetes/#using-the-proxy-protocol
[k3s-klipperlb-pp]: https://github.com/docker-mailserver/docker-mailserver-helm/issues/176#issuecomment-3097915161

### Rspamd web interface and metrics

The Rspamd web interface (port 11334) and the metrics exporter (`monitoring.service.port`, 9102 by default) are not on the main Service. They are on a separate ClusterIP Service named `<fullname>-internal`, so a main Service of type `LoadBalancer` or `NodePort` never publishes them outside the cluster. The Rspamd ingress (`rspamd.ingress`), the Rspamd HTTPRoute (`rspamd.httpRoute`) and the ServiceMonitor (`metrics.serviceMonitor`) use the internal Service, and it carries the `prometheus.io/*` annotations. `service.labels`, `service.ipFamilyPolicy` and `service.ipFamilies` apply to both Services.

If you reached the Rspamd web interface or scraped the metrics through the main Service before (a port-forward, an annotation-based scrape, or an external address), use `<fullname>-internal` instead.

To expose the web interface through the [Gateway API](https://gateway-api.sigs.k8s.io/) instead of an ingress, enable `rspamd.httpRoute` and set `rspamd.httpRoute.parentRefs` to your Gateway:

```yaml
rspamd:
  httpRoute:
    enabled: true
    parentRefs:
      - name: gateway
        namespace: gateway-system
    hostnames:
      - rspamd.example.com
```

## Persistence

Docker-mailserver assumes there are [four](https://docker-mailserver.github.io/docker-mailserver/latest/config/advanced/optional-config/#volumes) mounted volumes:

* mail-config
* mail-data
* mail-state
* mail-log

Therefore the chart requests four PersistentVolumeClaims under the `persistent_volume_claims` key. Each PVC can be set to an existing claim by setting the `persistent_volume_claims.<volume_name>.existing_claim` key or a new claims. To disable creation of a PVC, set `persistent_volume_claims.<volume_name>.enabled` to false. The default PVCs have the following characteristics:

| PVC Name    |  Default Size  | Mount            |  Description                         |
| ----------  | ------- | ----------------------- | -------------------------------------|
| mail-config |   1Mi   | /tmp/docker-mailserver  | Stores generated [configuration](https://docker-mailserver.github.io/docker-mailserver/latest/config/advanced/optional-config/#volumes-config) files |
| mail-data   |   10Gi  | /var/mail               | Stores emails                        |
| mail-state  |   1Gi   | /var/mail-state         | Stores [state](https://docker-mailserver.github.io/docker-mailserver/latest/config/advanced/optional-config/#volumes-state) for mail services       |
| mail-log    |   1Gi   | /var/log/mail           | Stores log files                     |

The PVCs are mounted to `volumeMounts` via the `persistence` key. Each `volumeMount` must specify a volume name and mount path. It is also possbile to set a subpath via the `subPath` key.

Certain PV storage types may recommend or require additional external configuration. For more information, see the [Backing Storage](#backing-storage) section.

Extra volumes and volume mounts may be added using the `extraVolumes` and `extraVolumeMounts` keys.

### Backing Storage

This section contains configuration tweaks and quirks related to various PersistentVolume types. This section has been verified as of May 10, 2025. 

Common CSI driver-backed storage providers (such as various block storage providers) have not currently been tested while writing this section, but generic recommendations may still apply. 

#### Generic / All

The DMS container image used inside this chart currently does not forcibly harden the permissions of the recommended persistent volume mounts. It does change ownership for directories where different services need it. 

For any posix-backed storage it is recommended to adjust the Unix octal permissions of `0755` (u:rwx, g:rx, o:rx) if they are not already. Additionally, the primary file ACL for the directory should be set to `u::rwx,g::rx,o:rx` if subPaths are going to be used to map multiple volume mounts to a single PersistentVolume.

The DMS chart is currently not tested for replication, high availability. If subPaths are being used to merge multiple volume mount points to one PersistentVolume, this may potentially break being able to run with high availaility should it be actively tested in the future.

#### NFS

Docker Mailserver (the container) currently assumes that local posix-based storage (e.g. local or hostPath fs drivers) is used, and doesn't fully work with standard writable NFS shares (tested against NFS 4.2). Using fsGroup in the pod's securityContext won't help in part due to the supplementary group only being applied to root, rather the users that need their directories created. 

The current alternative is to apply the `no_root_squash` flag to any backing NFS shares, as well as ensure root ownership initially. If you do not know the caveats of [using the no_root_squash flag](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/4/html/security_guide/s2-server-nfs-noroot) and/or cannot properly mitigate the potential risk from using it, **consider not using NFS shares as backing storage at this time**. 

The reason `no_root_squash` is currently required is due to how DMS does initial fs setup. The container currently utilizes a lot of post-init directory creation with full ownership changes by root. 

DMS utilizes neither group-only chown as nfsnobody/root, fsGroup applied to all persistence-needing users, nor permissive directory structures during initialization. This prevents any NFS-friendly method of creating directory structures owned by varying users.

Quirks from the generic section also apply to NFS-backed PersistentVolumes.

## Upgrading to Version 8
Version 8.0 upgrades docker-mailserver to version 18, which contains many breaking changes. Read the [docker-mailserver v18 changelog](https://github.com/docker-mailserver/docker-mailserver/blob/master/CHANGELOG.md) before upgrading, and back up your volumes.

Go through this list and change your values **before** you upgrade. Do not upgrade with `--reuse-values`: it keeps the settings this list asks you to remove.

1. **Rename `PERMIT_DOCKER` to `DMS_TRUSTED_NETWORKS`** in `deployment.env`. The Chart now refuses to render while the old name is set, so that it cannot be ignored silently. The values changed as well:

   | `PERMIT_DOCKER` | `DMS_TRUSTED_NETWORKS` |
   | --- | --- |
   | `none` | `none` (default) |
   | `container` | `host` |
   | `host`, `connected-networks` | `subnet` |
   | `network` | the CIDR range(s) of your pod network |

2. **Rename `TLS_LEVEL` to `DMS_TLS_LEVEL`.** Without it, `modern` applies, also if you used `intermediate` before.
3. **Remove `NETWORK_INTERFACE`.** It no longer exists.
4. **Set `proxyProtocol.enabled: true` if you use the PROXY protocol.** It is now off by default, as in docker-mailserver itself, because the Postfix PROXY ports share the Service with port 25 and accept a header from anyone who reaches it (see [Ports](#ports)). Also **remove the PROXY protocol settings you copied from the Chart**: docker-mailserver provides these ports itself now, so the Chart no longer generates `dovecot.cf` or `user-patches.sh` for them, and the port numbers are unchanged. A leftover copy of the former content defines the same ports twice and Dovecot fails to start. When you enable them, also set `proxyProtocol.firewall: true` (it adds the `NET_ADMIN` capability) or restrict the ports with a `NetworkPolicy` and set `proxyProtocol.allowUnprotectedPorts: true`; with a `LoadBalancer` or `NodePort` Service the Chart otherwise refuses to render.
5. **If you use the legacy anti-spam services**, set each of them explicitly: `ENABLE_RSPAMD: 0`, and `1` for those you use of `ENABLE_AMAVIS`, `ENABLE_OPENDKIM`, `ENABLE_OPENDMARC`, `ENABLE_POLICYD_SPF` and `ENABLE_SPAMASSASSIN`. SpamAssassin now needs `ENABLE_AMAVIS: 1`. If your values also pin `ENABLE_RSPAMD_VALKEY: 1`, remove it: with Rspamd off, that combination stops the container at startup. There is nothing to do if you kept the Chart's defaults.
6. **If you use LDAP and want mailbox quotas, set `ENABLE_QUOTAS: 1`.** The Chart no longer sets it, because in docker-mailserver 18 it also applies to LDAP, where it had no effect before.
7. **Migrate custom Dovecot files.** docker-mailserver ships its own Dovecot configuration, and most files in `/etc/dovecot/conf.d/` no longer exist. If you replace one of them through `configMaps`, `secrets` or `deployment.extraVolumeMounts`, keep only the settings you actually change, in `dovecot.cf` or in a file of your own such as `conf.d/99-custom.conf`. A full copy of an old file can fail on its `!include` lines, or silently override what the startup set: an old `10-ssl.conf` replaces your certificate with the self-signed placeholder.
8. **Check `user-patches.sh` and other mounted scripts.** The mail user `docker` is now called `vmail` with the same UID and GID, and the internal scripts moved from `/usr/local/bin/` to `/usr/local/lib/dms/`.
9. **Check who relies on being on a private network.** Rspamd now treats only loopback and the clients in `DMS_TRUSTED_NETWORKS` as local, so mail from other pods, or arriving with a cluster address as its source, is no longer exempt from checks such as SPF, DMARC and greylisting. Make sure docker-mailserver sees the real client address (see [Ports](#ports)). Do not add your pod network to `DMS_TRUSTED_NETWORKS` to work around it: that also grants relay.
10. **Set `POSTMASTER_ADDRESS` to an address that receives mail.** Mail for `postmaster`, `amavis` and `clamav` now goes there.

The pod also stops when a service exits right after starting, instead of running on half-configured as before. If it does not become ready after the upgrade, read its log for the service that failed.

## Upgrading to Version 7
Version 7.0 upgrades docker-mailserver to version 17. Read the [docker-mailserver v17 changelog](https://github.com/docker-mailserver/docker-mailserver/blob/master/CHANGELOG.md#v1700) before upgrading.

### Environment Variables

docker-mailserver 17 renamed these environment variables, and the chart's `values.yaml` uses the new names. If you set any of the old names in your values, rename them, because docker-mailserver ignores them.

| Version 6 | Version 7 |
| --- | --- |
| `ENABLE_RSPAMD_REDIS` | `ENABLE_RSPAMD_VALKEY` |
| `LDAP_QUERY_FILTER_USER` | `POSTFIX_USERS_QUERY_FILTER` |
| `LDAP_QUERY_FILTER_GROUP` | `POSTFIX_GROUPS_QUERY_FILTER` |
| `LDAP_QUERY_FILTER_ALIAS` | `POSTFIX_ALIASES_QUERY_FILTER` |
| `LDAP_QUERY_FILTER_DOMAIN` | `POSTFIX_DOMAINS_QUERY_FILTER` |

### Valkey

docker-mailserver 17 replaces Redis with Valkey, which Rspamd uses to store its data. If you use the internal Valkey provided by docker-mailserver, Rspamd's data, such as its Bayes training, will not carry over from version 6 (see [Persistence with Valkey](https://docker-mailserver.github.io/docker-mailserver/latest/config/security/rspamd/#persistence-with-valkey)).

### DKIM

If you store Rspamd DKIM keys in `secrets`, note that `setup config dkim` uses a new file name. See the example in [values.yaml](./values.yaml).

## Upgrading to Version 6
Version 6.0 upgrades docker-mailserver to version 16, which moves from Debian 12 to Debian 13 and from Dovecot 2.3 to Dovecot 2.4. Read the [docker-mailserver v16 changelog](https://github.com/docker-mailserver/docker-mailserver/blob/master/CHANGELOG.md) before upgrading.

### Dovecot 2.4

Dovecot 2.4 does not load configuration written with 2.3 syntax. If you added Dovecot configuration through `configMaps` (for example a custom `15-mailboxes.conf`) or a `dovecot.cf` file, check it before upgrading. You can validate it against the new image with:

```console
docker run --rm --entrypoint doveconf \
  -v ./my.conf:/etc/dovecot/conf.d/99-my.conf:ro \
  mailserver/docker-mailserver:16.0.1 -n
```

### Full Text Search

Full text search now uses Dovecot's [flatcurve](https://doc.dovecot.org/latest/core/plugins/fts_flatcurve.html) plugin instead of fts-xapian, which is no longer supported by docker-mailserver. The configuration file moved from `/etc/dovecot/conf.d/10-plugin.conf` to `/etc/dovecot/conf.d/90-fts-flatcurve.conf`.

The `dovecot.fullTextSearch` values changed:

* `verbose` was replaced by `debug` (true or false)
* `cron` was removed because flatcurve optimizes its indexes automatically
* `substringSearch` was added. It defaults to `true`, which matches the partial word matching of the previous xapian configuration
* `resources.memory` is unchanged

Attachments are no longer indexed because docker-mailserver 16 no longer includes the `decode2text` script.

Existing xapian indexes are not used by flatcurve. After upgrading, build the new indexes and then remove the old ones:

```console
kubectl exec -it deploy/docker-mailserver -- doveadm index -A -q '*'
kubectl exec -it deploy/docker-mailserver -- find /var/mail -type d -name xapian-indexes -prune -exec rm -rf {} +
```

### Environment Variables

`SA_SPAM_SUBJECT` was removed in docker-mailserver 16. Use `SPAM_SUBJECT` instead.

### Pod Security Context

Previously the deployment ignored `deployment.securityContext` and instead read a top-level `securityContext` key that `values.yaml` did not define, so by default no pod security context was set. The deployment now uses `deployment.securityContext`, which defaults to `{}`, so the default behavior is unchanged.

If you set `deployment.securityContext` in your values, it will now be applied. docker-mailserver must run as root because it manages the users its services run as, so don't set `runAsUser`, `runAsGroup` or `runAsNonRoot` (the previous default of `runAsUser: 5000` would stop the pod from starting).

A top-level `securityContext` is still used if `deployment.securityContext` is empty, but move it to `deployment.securityContext` since this fallback may be removed in a future version.

## Upgrading to Version 5
Version 5.0 of the chart *does* include backwards incompatible changes.

### PersistentVolumeClaims

Previously by default the Chart created four persistent volume claims and then mounted them to the container. This made it difficult for users that want to use just one Volume. Therefore the `persistence` key was spit into two keys:

* `persistent_volume_claims`
* `persistence`

This separate the creation of PVCs from mounting their associated volumes. If you previously overrode the creation of PVCs or their mount paths you will need to update your custom `values.yaml` file.

## Upgrading to Version 4
Version 4.0 upgrades docker-mailserver to version 14. There are no backwards incompatible changes in the chart.

## Upgrading to Version 3

Version 3.0 is not backwards compatible with previous versions. The biggest changes include:

- Usage of four PersistentVolumeClaims (PVCs) instead of one
- Usage of a PVC to store configuration files
- Rearrangement of keys in `values.yaml`
- Removal of RainLoop and HaProxy
- Removal of Cert Manager
- Enable rspamd by default

### PersistentVolumeClaims

Previously the Chart created a single PVC to store emails, logs and the state of various `docker-mailserver` components. Now the Chart creates four PVCs, as described in the [persistence](#persistence) section. One of the PVCs is `mail-config` which is used to store configuration files.

The addition of the `mail-config` PVC removes the requirement to use the `setup.sh` script and its dependency on Docker or Podman. Instead, you can directly deploy the chart to a Kubernetes cluster. For more information see the [configuration files](#configuration) section.

To upgrade you will need to copy data from the existing PersistentVolume (PV) to one of the new PVs:

| Original PV        | Path       | New PV     | Path  |
| -----------------  | -----------| -----------|-------|
| docker-mailserver  | mail-data  | mail-data  | /     |
| docker-mailserver  | mail-state | mail-state | /     |
| docker-mailserver  | mail-log   | mail-log   | /     |

### Rearrangement of keys

The location of a number of keys has changed in the chart. Please see `values.yaml` for the changed locations.

### Rspamd

The Chart now enables Rpsamd by default as recommened by the `docker-mailserver` documentation. You can disable this change by setting the environment variable `ENABLE_RSPAMD` to 0 and setting `ENABLE_OPENDKIM`, `ENABLE_OPENDMARC` and `ENABLE_POLICYD_SPF` to 1.

If you keep this change, you will need to generate new DKIM signing keys (see the [configuration](#configuration) section for more information). In addition, you may wish to enable the Rspamd ingress (see `rspamd.ingress.enabled`)

### TLS

Support for creating a TLS certificate using `cert-manager` has been removed. Instead, create a secret that contains a certificate *before* installing the chart and reference it via the `certificate` key. Of course you can use `cert-manager` to create this secret - it is just not part of this chart anymore.

### Proxy

Support for installing HaProxy with the Chart has been removed. Instead, generic support for the Proxy protocol has been [added](#proxy).

## Development

### Testing

[Unit tests](https://github.com/lrills/helm-unittest) are created for every chart template. Tests are applied to confirm expected behaviour and interaction between various configurations.

In addition to tests above, a "snapshot" test is created for each manifest file. This permits a final test per-manifest, which confirms that the generated manifest matches exactly the previous snapshot. If a template change is made, or legit value in values.yaml changes (i.e., the app version) this snapshot test will fail.

If you're comfortable with the changes to the saved snapshot, then regenerate the snapshots, by running the following from the root of the repo

```console
helm plugin install https://github.com/helm-unittest/helm-unittest.git
helm unittest -u charts/docker-mailserver
```
