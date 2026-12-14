# 3. Metasploit Architecture

## What is Metasploit?

The Metasploit Framework is an open-source platform used by security professionals to research, validate, and demonstrate vulnerabilities in authorized environments. Its modules are organized by purpose.

## Main module types

| Module | Purpose | Example use |
|---|---|---|
| Exploit | Takes advantage of a specific vulnerability or weakness to reach a target state. | Validating a known vulnerability on an intentionally vulnerable lab VM |
| Auxiliary | Performs supporting tasks such as scanning, service enumeration, or protocol interaction. It does not normally deliver a payload to obtain a session. | Checking whether a service responds in an expected way |
| Payload | Defines the code or functionality delivered after a successful exploit. | Opening a controlled session in a lab |
| Post | Performs actions after a session has already been established. | Collecting authorized host and session information |

Other module categories exist, including encoders, NOP generators, and evasion-related components. Their availability and use depend on the framework version and testing context.

## Typical msfconsole workflow

The general workflow in an authorized lab is:

1. Start `msfconsole`.
2. Search for a module related to the service or vulnerability being investigated.
3. Read the module information and references.
4. Review the module's required options and target compatibility.
5. Set only the options required for the isolated lab target.
6. Verify the scope and selected target before running anything.
7. Execute the validation and observe the result.
8. Record evidence, clean up lab artifacts where appropriate, and close the session.

The important habit is to read module documentation before use. A module name that appears relevant does not guarantee that it matches the target's exact version or configuration.

## What is Meterpreter?

Meterpreter is an advanced, dynamically extensible payload used by Metasploit. It provides an interactive session with features for authorized post-exploitation assessment.

At a conceptual level, it can help a tester:

- Inspect basic system and session information.
- Review the current user and privilege context.
- Transfer approved assessment files.
- Interact with the host through supported commands.
- Run post-exploitation modules when permitted by the rules of engagement.

Meterpreter is not itself an exploit. An exploit may deliver a payload, and Meterpreter may be the resulting session type.

## Safety and reporting

- Use Metasploit only on systems you own or are explicitly authorized to test.
- Prefer isolated training environments such as Metasploitable.
- Avoid destructive, persistent, or out-of-scope actions.
- Report the exact module, target conditions, observed result, and limitations.
