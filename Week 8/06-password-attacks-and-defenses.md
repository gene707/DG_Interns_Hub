# 6. Password Attacks: Online vs Offline

## Online password attacks

An online attack attempts authentication against a live service. Tools such as **Hydra** can automate login attempts against supported protocols in an authorized test environment.

Characteristics:

- Requests pass through the target service's authentication controls.
- Attempts may be detected by rate limits, account lockouts, and monitoring.
- The service may expose the account to denial-of-access if lockout policies are poorly designed.
- MFA and strong authentication controls reduce the chance that a guessed password alone is sufficient.

## Offline password attacks

An offline attack works against password hashes or password-protected data that has already been obtained. Tools such as **Hashcat** and **John the Ripper** can test candidate passwords against hashes.

Characteristics:

- The attacker does not need to send each guess to the original login service.
- Online rate limits and account lockouts do not protect a stolen hash database.
- The effectiveness of the attack depends on password quality and the hashing scheme and parameters.
- Unique salts and deliberately expensive password hashing make large-scale guessing harder.

## Attack and defense table

| Attack Type | Tool | Defense |
|---|---|---|
| Online password guessing | Hydra (authorized testing only) | Rate limiting, monitoring, MFA, and sensible lockout or progressive-delay policies |
| Password spraying | Hydra or controlled custom testing tools | MFA, detection of distributed low-volume failures, and strong password policies |
| Offline hash cracking | Hashcat | Use Argon2id, scrypt, or appropriately configured bcrypt; use unique salts |
| Offline hash auditing | John the Ripper | Protect hash databases, restrict access, and rehash weak legacy credentials |
| Credential reuse | Password-audit tools in an approved assessment | Use unique passwords and a reputable password manager |
| Phishing-assisted credential theft | Awareness and simulation platforms | Phishing-resistant MFA, user education, and conditional access |

## Strong password storage

A secure password storage system should:

- Use a password-hashing algorithm designed to resist guessing, such as Argon2id, scrypt, or bcrypt.
- Generate a unique random salt for every password.
- Use parameters appropriate for the server's available resources and current guidance.
- Avoid fast general-purpose hashes such as plain MD5 or SHA-1 for password storage.
- Protect the credential database and restrict access to it.

## Lockout and MFA considerations

- Lockout policies can slow guessing, but aggressive permanent lockouts can be abused to deny service to legitimate users.
- Progressive delays, rate limiting, risk-based challenges, and alerting can provide a better balance.
- MFA adds another factor, but phishing-resistant methods such as FIDO2/WebAuthn security keys provide stronger protection against credential phishing than SMS codes.
- MFA does not remove the need for strong password storage and monitoring.

## Conclusion

Online defenses protect the authentication endpoint. Strong salted password hashing protects stored credentials if a database is exposed. A secure system needs both.
