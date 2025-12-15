# Information-Disclosure-via-Base64-Encoded-Verification-Token-Containing-External-Domain
A publicly accessible account verification endpoint processes a Base64-encoded parameter that, once decoded, reveals sensitive user-related data combined with an externally controlled domain. This indicates insufficient validation and information leakage within a sensitive account verification flow.

Domain: https://bumba.globa
Endpoint: /en/verify?type=SIGN_UP&step=CONFIRM_SIGN_UP&b=<base64>
Send a GET request to the following endpoint:
https://bumba.global/en/verify?type=SIGN_UP&step=CONFIRM_SIGN_UP&

Vulnerability Type

Information Disclosure

Improper Validation of Verification Tokens

Trust Boundary Violation

Severity

Low

This issue results in exposure of user-related information within verification tokens and demonstrates that externally influenced data is processed in a sensitive verification flow. No active exploitation was performed.

Technical Details

The verification endpoint accepts a Base64-encoded parameter (b) as part of the account confirmation process.

When decoded offline, the parameter reveals:

A user email address

A concatenated externally controlled domain (e.g. *.oastify.com)

This demonstrates that verification tokens embed raw user data and external domains instead of using opaque, server-generated identifiers.

Additionally, navigating to the verification URL presents a 6-digit confirmation code input screen, confirming that the token is accepted and processed by the verification flow without requiring prior authentication.

Proof of Concept (Reproduction Steps)

The following steps demonstrate the issue without exploiting the system.

Open the following URL in a browser:

https://bumba.global/en/verify?type=SIGN_UP&step=CONFIRM_SIGN_UP&b=<base64_token>


Extract the value of the b parameter.

Decode the value offline using Base64 decoding.

Observe that the decoded value contains user-related data and an externally controlled domain.

The page displays a 6-digit verification code input screen, confirming that the token is processed as part of the account verification workflow.

Impact

Exposure of sensitive user identifiers inside verification tokens.

Inclusion of externally controlled domains in a security-sensitive flow.

Weak separation of trust boundaries in the account verification process.

Increased future risk if such values are ever resolved, logged, or reused server-side.

Recommendation

Replace user-derived verification tokens with opaque, randomly generated identifiers.

Store verification state server-side with strict expiration.

Avoid embedding email addresses or external domains inside verification tokens.

Enforce strict validation and allowlisting for all verification-related parameters.
