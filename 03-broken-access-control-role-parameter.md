# Broken Access Control: User Role Controlled by Request Parameter

## Summary
A broken access control issue allowed a standard authenticated session to access restricted administrative functionality by modifying a client-controlled role indicator (`Admin=false` -> `Admin=true`) and requesting the `/admin` endpoint.

## Target & Parameter
- **Endpoint Tested:** `/admin`
- **Key Parameter / Header:** `Admin` role flag

## Steps to Reproduce
1. Log in as a standard user and capture a request in Burp Suite Proxy, then send it to **Repeater** and turn **Intercept** off.
2. Modify the role indicator from `Admin=false` to `Admin=true` and update the request path to target `/admin`.
3. Send the request in **Repeater** and inspect the returned HTML response (`200 OK`) showing administrative content.

## Impact
Relying on client-modifiable role parameters without enforcing server-side authorization allows unauthorized users to escalate privileges and access restricted administrative functionality.

## Remediation
Enforce authorization checks on the server side using trusted session state rather than trusting client-supplied role parameters or cookies.
