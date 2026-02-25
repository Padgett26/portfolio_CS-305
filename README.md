# portfolio_CS-305
Portfolio rep for CS-305 Software Security

Artemis Financial desires software developed that is not only functionally beneficial to their customers, but is also adherant modern security practices for the protection of client information and privacy.

To accomplish this, I appraoched the base code with a security plan which included industry standard security proceedures and testing. The code was rerfactored utilizing MessageDigest functionality and SHA-256 encryption, which creates a checksum value which can be used to verify the contents of the transmitted message. 

I also created a keystore that contains private and public encryption keys, which encrypts information for transmission over internet paths and keeps users other than the intended target from being able access raw text. Only a user that possesses the public encryption key can decrypt the message back into plain text.

To deter users with malicious intent from gaining access to sensitive information on the Artemis Financial site, I performed extensive tests on the code base and dependencies. The testing on the code base largely involved resolving compilation errors and reworking problematic code. The dependency testing was performed using the org.owasp dependency-check-maven plugin. The depenency check showed vulnerabilities in the dependencies used in the project. From this check, I was able to determine appropriate versions of the dependencies in which the vulnerabilities have been resolved, and which dependencies in which the vulnerabilities have not yet been patched.

To meet industry security standards on encrypted connections to remote services, I applied an SSL certificate to encrypt connections. During development, I used a self-signed certificate, but for production, a certificate through a trusted signing athority would be utilized.

Through the reworked code base, I have a secure version of the project which protects data, both locally and during transmission.
