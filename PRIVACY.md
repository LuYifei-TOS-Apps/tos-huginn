# Huginn on TOS privacy policy

The NAS administrator operates this Huginn instance. Huginn stores account information, password hashes, configured agents and credentials, webhook and event payloads, and logs in application data. It uses these records to authenticate users and execute their workflows. The package generates distinct keys for the database, web sessions and initial administrator access.

An agent can send data to the services its owner configures, including feeds, notification recipients and other webhook endpoints. A webhook URL can contain a secret and appear in service or proxy logs. Keep it private and review the payload before forwarding it. GitHub Container Registry and Docker Hub receive ordinary connection metadata when the NAS downloads package images.

Huginn lets authenticated users manage their agents and events and set event retention. The operator manages account removal, logs and backups. Contact the NAS administrator for access, correction or deletion requests. Report packaging problems in the [package repository](https://github.com/LuYifei-TOS-Apps/tos-huginn/issues).
