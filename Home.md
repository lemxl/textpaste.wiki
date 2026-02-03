Hi everyone,

Thanks again for the time today and for the good discussion.

Attached are the slides from the DEEG overview session.

**Demo update**
The live demo didn’t execute due to an expired service principal. I’ve included a screenshot below from a successful run, which shows a 200 response and token issuance, confirming DEEG connectivity and authentication.

**Q&A recap**

“What is the client_id for? Is it one per team or something else?”
Client IDs are issued per environment after GIS approval and represent the service identity used by DEEG and IAM for authentication and audit. They are not tied to individual users.

“Is there a timeline to convert everything to DEEG?”
There is no blanket migration timeline. DEEG is the default for new outbound API integrations, while existing integrations follow current GIS guidance.

“Did we fix CORP3 DEEG already? It didn’t work when we tried.”
Yes. Connectivity is working in the CORP3 environment, as confirmed by the successful test run.

“Is DEEG applicable only for service ID usage? Can I use my own user ID?”
DEEG is designed for service identities only. User IDs are out of scope, as DEEG supports system-to-system, non-interactive API traffic.

“What happens when we need to connect from Azure to on-prem? We currently force https_proxy to login.microsoftonline.com.”
That behavior is unchanged. Using https_proxy for Azure AD authentication is expected platform control-plane traffic and is not a DEEG use case.

“Does DEEG affect HVDS usage or require whitelisting HVDS IPs?”
No. DEEG is not related to HVDS. HVDS supports end-user virtual desktops, while DEEG governs system-to-system API traffic.

We’ll plan to run the full demo and walk through the script in more detail in the next engineering call.

Please feel free to reach out if there are additional questions or specific scenarios you’d like to discuss.

Thanks,
Sean
