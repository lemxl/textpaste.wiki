Hi everyone,

Thanks again for the time today and for the good discussion.

Attached are the slides from the DEEG overview session.

**Demo update**
The live demo didn’t execute due to an expired service principal. I’ve included a screenshot below from a successful run, which shows a 200 response and token issuance, confirming DEEG connectivity and authentication.

**Q&A recap**

* **DEEG vs AppProxy**
  DEEG and AppProxy will coexist. DEEG is the default for system-to-system outbound API integrations, while AppProxy remains supported for specific access scenarios.

* **Firewall whitelisting**
  Firewall rules are still required for basic connectivity. DEEG sits on top of that and enforces authentication, routing, and audit.

* **Does a 200 response prove connectivity?**
  Yes. A successful token response confirms firewall access, DEEG routing, and IAM authentication are all working end to end.

* **Client ID usage**
  Client IDs are issued per environment after GIS approval and represent the service identity used by DEEG and IAM for authentication and audit.

* **Azure to on-prem connectivity**
  Platform traffic such as Azure AD authentication (for example, login.microsoftonline.com via https_proxy) is unchanged. DEEG is used for governed application-level data exchange, not platform dependencies.

* **HVDS**
  DEEG is not related to HVDS. HVDS is for end-user virtual desktops, while DEEG is for system-to-system API traffic.

We’ll plan to run the full demo and walk through the script in more detail in the next engineering call.

Please feel free to reach out if there are additional questions or specific scenarios you’d like to discuss.

Thanks,
Sean
