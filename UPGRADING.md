Upgrading to Graylog 7.3.x
==========================

## Breaking Changes

### `stream_aware_field_types` Is Now Enabled by Default

The `stream_aware_field_types` option now defaults to `true`. Graylog then tracks which fields are used in which streams,
so field lists and field types match the streams you are searching in. We enabled it because more and more features rely on accurate, stream-specific field types.

If your `graylog.conf` still contains `stream_aware_field_types=false` from a previous version, the option stays disabled.
If you don't configure it (e.g. Docker setups using only environment variables), it will be enabled after the upgrade.

Enabling this option can decrease performance on systems with many streams and fields. To disable it, set
`stream_aware_field_types = false` (or `GRAYLOG_STREAM_AWARE_FIELD_TYPES=false`).

### Microsoft Defender Vulnerabilities Now Counted per Affected Application

Assets imported from Microsoft Defender now store one vulnerability per CVE and affected application, instead of
one per CVE. A CVE that affects several applications on the same machine (for example, Application A and Application B) is now
counted once for each application, so the count more accurately reflects the number of vulnerable applications that
need to be patched. This is consistent with how vulnerabilities from other scanner sources, such as CrowdStrike, are
counted.

After the first Defender scanner sync following the upgrade, vulnerability counts may be higher than before in the
following locations where they are displayed:

- The Vulnerabilities column on the Assets page
- The Vulnerabilities tab in the asset details
- The `vulnerability_count_*` fields of messages in the Asset History stream

### AMQP Inputs Now Verify TLS Certificates

AMQP inputs with "Enable TLS?" turned on now verify the broker's certificate and hostname. Previously, they
accepted any certificate. The change comes with the update of the RabbitMQ Java client to 5.38.0, which fixes
[CVE-2026-63336](https://github.com/advisories/GHSA-5m9f-rphj-c435).

After the upgrade, an AMQP input with TLS enabled fails to connect if:

- the broker certificate is self-signed or issued by a CA that is not in the trust store of Graylog's JVM
- the broker certificate has expired or is not valid yet
- the broker certificate does not contain the configured "Broker hostname". An IP address must be listed as
  an IP address in the certificate.

To fix a failing input, do one of the following:

- Add the CA certificate to the trust store of Graylog's JVM and use a broker hostname that the certificate
  contains. Restart Graylog after changing the trust store, because the JVM reads it only once.
- Enable the new "Skip TLS verification?" option of the input. This restores the previous behavior, which is
  insecure and allows man-in-the-middle attacks.

This change applies to AMQP inputs that run on Graylog nodes. AMQP inputs that run on a Forwarder change
with the Forwarder version, not with the Graylog version. Forwarder versions that don't include the updated
RabbitMQ Java client ignore the "Skip TLS verification?" option and accept any certificate.

## Configuration File Changes

| Option | Action    | Description |
|--------|-----------|-------------|
| `tbd`  | **added** |             |

## Java API Changes

- REST resources that return an empty `Optional` now respond with `404 Not Found` instead of `204 No Content`.
  To keep the previous behavior, return a `204 No Content` response explicitly.

## REST API Endpoint Changes

The following REST API changes have been made.

| Endpoint                     | Description                                                                    |
|------------------------------|--------------------------------------------------------------------------------|
| `GET /events/{event_id}`     | Responds with `404 Not Found` instead of `204 No Content` for a missing event. |
