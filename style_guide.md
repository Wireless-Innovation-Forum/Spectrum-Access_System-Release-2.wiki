# Style Guide

## Overview
- Prefer simple code to complex code
- Follow the test spec as precisely as possible to facilitate review and ITS V&V
- Adhere to [Python Style Guide (PEP-8)](https://pep8.org/) as closely as possible

## Naming conventions
- Python variable names should use snake_case. All acronyms are always lowercase. Example: “registration_request”
- Function names will use camelCase. All acronyms have only the first letter capitalized (unless it is the start of the name). Example: “loadConfig”
-- Exceptions: test_*(), generate_*_default_config()
- Config variable names follow the same conventions as function naming.
- General:
	- If the variable is a list, use the plural form.
	- Avoid uncommon abbreviations or shortenings.
		- OK: SAS, CBSD, cert
		- Not so good: TH
	- Use American English spellings.

## Comments
- Every utility function should be documented, noting the type and meaning of its input/output args and the expected behavior.
- Comment especially tricky or counterintuitive pieces of code to help the reader understand more quickly.

## Line length, whitespace, placement, etc.
- Prefer to wrap at 80 characters, though this is not absolutely necessary.
- Format dictionaries in “pretty print” style with each key/value pair on its own line.
- Place the generate_*_default_config() function immediately above the corresponding test case code.

## PR etiquette
- Include 1-3 test cases per PR to keep the review tractable. Try not to increase the scope of a PR during review (as author or reviewer).
- Always wait for another company in the test dev group to approve the PR before submitting. Recognized companies: Federated Wireless, Red, CommScope, Sony, Google
- When submitting a PR, make sure the code can execute. It is not required that the developer’s SAS pass the test but it should be free from obvious code errors.
- Clear communication
	- When you have finished responding to a review, explicitly say so (don’t just push commits, it’s hard for the reviewer to tell when you’re done).
	- If the reviewer hasn’t responded within [3] working days, feel free to nudge them to make sure they didn’t miss the notification.
	- When in doubt, ask if the other person is waiting for you (both author and reviewer).
- If you want to be able to approve/reject before the code is submitted, add the reviewer tag for your company.
	- Please obtain positive confirmation from each reviewing company before submitting.
- If Sony approves a PR, a member company that did not author the PR will volunteer to post “This PR was approved by Sony via the email with subject ‘[subject]’.” as a comment and approve the PR on their behalf.



