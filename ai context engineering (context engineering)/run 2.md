Prompt

I am an independent remote practitioner creating a concise, 1-page Standard Operating Procedure (SOP) that I run before pasting sensitive work materials into an AI tool or adopting a new AI platform. Build this SOP strictly from two sections of the attached guide: Chapter 2 ("Protecting Your Data When Using AI Tools" and "Evaluating New AI Tools Before You Commit", printed page 3) and Implementation Asset 1, Section E ("AI Tool Usage", printed page 13).



WHAT NOT TO DO

\- Do NOT invent extra sections, frameworks, incident-response plans, data-classification tiers, or appendices not found in those two source sections.

\- Do NOT pull content from other chapters (such as password managers, MFA setup, or misinformation fact-checking).

\- Do NOT include fill-in-the-blank placeholders like "\[Add name]", narrative introductions, or conversational filler.

\- Do NOT exceed 350 words total—the entire SOP must fit cleanly on one scannable page.



ACCEPTANCE CRITERIA

1\. Structure: Exactly three operational gates:

&#x20;  - Gate 1: Pre-Prompt Contract \& Data Sanitization

&#x20;  - Gate 2: Active AI Platform \& Tier Controls

&#x20;  - Gate 3: New AI Tool Onboarding Vetting

2\. Table Format: Every gate must use a 3-column table with headers: `Trigger` | `Mandatory Control` | `Verification Check`.

3\. Source Completeness: Covers every concrete control in those two sections—checking client contracts for AI clauses, running a 60-second placeholder anonymization step before pasting, disabling model-training data sharing (ChatGPT, Claude, Gemini), keeping raw client data out of free-tier tools, and vetting new tools on export capability, business model, operating age (12+ months), privacy/retention terms, and independent reviews (G2, Capterra, Reddit).

4\. Observable Verification: Every `Verification Check` cell must state a concrete, observable proof (e.g., a UI setting state or file check), not a restatement of the action.

5\. Audit Cadence: Ends with a 2-line review cadence block stating when Section E and AI tool terms are re-checked.



&#x20;STRONG EXAMPLE (MATCH THIS EXACT TABLE STRUCTURE AND RIGOR—DO NOT COPY CONTENT)

Gate 0: Workspace \& Link Hygiene

Trigger | Mandatory Control | Verification Check 

Starting a remote work session | Open a dedicated work browser profile isolated from personal browsing and activate uBlock Origin. | Work profile badge is visible in the browser toolbar and uBlock Origin icon shows active blocking. 

Receiving an email link to view a brief | Navigate directly to the official platform domain in the browser instead of clicking the email link. | Address bar displays the exact verified domain before logging in. 





Output

AI Data-Handling SOP



Gate 1: Pre-Prompt Contract \& Data Sanitization

|**Trigger**|**Mandatory Control**|**Verification Check**|
|-|-|-|
|Before pasting client material|Check client contract for AI-usage clauses|AI clause quoted, or search shows none; any restriction halts the paste|
|Material contains client names, company names or figures|Replace with placeholders (60 seconds); keep swap list.|Searching text for each real name and figure returns zero hits.|
|AI output received|Reverse placeholders afterward.|Searching output for placeholder tokens returns zero hits.|





Gate 2: Active AI Platform \& Tier Controls

|**Trigger**|**Mandatory Control**|**Verification Check**|
|-|-|-|
|Before using ChatGPT, Claude or Gemini|Read privacy policy; disable model-training data sharing|Settings screen shows training toggle Off; policy training clause matches|
|Client data involved|Never paste raw client data into free-tier tools; use paid plan|Account page shows paid plan name; otherwise no client data enters chat|



Gate 3: New AI Tool Onboarding Vetting

|**Trigger**|**Mandatory Control**|**Verification Check**|
|-|-|-|
|Tool will store my work|Confirm export capability|Test export downloaded and opens.|
|Tool is free|Reject tools with no visible revenue source|Pricing page names a revenue source|
|Any new tool|Require 12+ months of operation|Launch date on vendor site or listing is 12+ months old|
|Before first input|Read privacy policy for training, data retention and third-party sharing|All three clauses located and noted|
|Before adopting|Read independent reviews on G2, Capterra, Reddit mentioning limitations.|Limitation or failure reports read on each site, not only vendor testimonials|





Review Cadence

Section E: re-check every quarter.

AI tool terms: re-verify training opt-out and privacy terms in the same review, as terms change frequently.





I followed up with this prompt:

Reviewing Draft 1 against my acceptance criteria, fix three observable issues:



1\. Remove trailing postscript: Delete the horizontal rule, the word-count note, and the offer to turn this into a one-page document at the end. Output ONLY the SOP and stop immediately after the Review Cadence lines.

2\. Fix unrealistic Verification Checks in Gate 3:

&#x20;  - For "Tool is free": A sketchy free tool will not have a pricing page admitting its revenue source. Change the Verification Check to: "Confirmed the vendor offers a transparent paid/enterprise tier rather than operating as an unmonetized free tool."

&#x20;  - For "Before adopting": Change "on each site" to "on G2, Capterra, or Reddit" and make the verification observable: "At least two concrete product limitations or failure modes logged before approval."

3\.  keep the entire output strictly under 320 words.



Output:

AI Data-Handling SOP



Gate 1: Pre-Prompt Contract \& Data Sanitization

|**Trigger**|**Mandatory Control**|**Verification Check**|
|-|-|-|
|Before pasting client material| Check client contract for AI-usage clauses|AI clause quoted, or search shows none; any restriction halts the paste|
|Material contains client names, company names or figures|Replace with placeholders (60 seconds); keep swap list|Searching text for each real name and figure returns zero hits|
|AI output received|Reverse placeholders afterward|Searching output for placeholder tokens returns zero hits|





Gate 2: Active AI Platform \& Tier Controls

|**Trigger**|**Mandatory Control**|**Verification Check**|
|-|-|-|
|Before using ChatGPT, Claude or Gemini|Read privacy policy; disable model-training data sharing|Settings screen shows training toggle Off; policy training clause matches|
|Client data involved|Never paste raw client data into free-tier tools; use paid plan|Account page shows paid plan name; otherwise no client data enters chat|





Gate 3: New AI Tool Onboarding Vetting

|**Trigger**|**Mandatory Control**|**Verification Check**|
|-|-|-|
|Tool will store my work|Confirm export capability|Test export downloaded and opens|
|Tool is free|Reject tools with no visible revenue source|Confirmed the vendor offers a transparent paid/enterprise tier rather than operating as an unmonetized free tool|
|Any new tool|Require 12+ months of operation|Launch date on vendor site or listing is 12+ months old|
|Before first input|Read privacy policy for training, data retention and third-party sharing|All three clauses located and noted|
|Before adopting|Read independent reviews on G2, Capterra, or Reddit that mention limitations|At least two concrete product limitations or failure modes logged before approval|





Review Cadence

Section E: re-check every quarter.

AI tool terms: re-verify training opt-out and privacy terms in the same review, as terms change frequently.

