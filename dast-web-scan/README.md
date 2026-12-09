# Entropy Testing and DAST

## Entropy Testing using Burp Suite
Entropy testing checks how random session tokens are. I used **Burp Suite Sequencer** for this.

## DAST using Acunetix
Dynamic Application Security Testing (DAST) tests a running web application from the outside, using its requests and responses. I used **Acunetix** for this.

> This page describes the workflow only. It contains no target details, screenshots or findings. Test only applications that you own or have written permission to test.

## Tools
| Type of Testing | Tool | Used for |
|-----------------|------|----------|
| Entropy Testing | Burp Suite (Sequencer) | Analysing the randomness of session tokens |
| Supporting | Burp Suite (Proxy, HTTP History) | Viewing web requests and responses |
| DAST | Acunetix | Automated web vulnerability scanning and reporting |

## Workflow
1. **Agree the scope:** get permission and agree the target, timing and limits.
2. **Map the application:** browse it through Burp Proxy and review the HTTP history.
3. **Run entropy testing:** capture session tokens in Burp Sequencer and review the randomness results.
4. **Run the DAST scan:** choose a suitable Acunetix scan profile.
5. **Validate alerts:** treat scanner alerts as items to verify.
6. **Report privately:** record severity, evidence, limitations and fixes.
7. **Retest:** check again after the fixes.

## What I Learned
- Entropy tests show token randomness, not complete session security
- A scanner alert is not the same as a verified vulnerability
- A scan with no high-severity alerts does not prove that an application is secure
- Cookies, tokens and client findings must be kept private
