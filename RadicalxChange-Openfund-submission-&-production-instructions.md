## Introduction
Welcome to the RadicalxChange Openfund! While the current state of the project as of the creation date of this issue is in a workable state, a number of elements should still be reviewed before going live. Fictitious projects have been populated with stock images, these and their accompanying copy will need to be changed. See a preview app at: [https://matchfund.app](https://matchfund.app)

## Setup instructions
See the README.md file for setup instructions.

## Security
Has been evaluated according to:
- https://owasp.org/www-project-top-ten/2017/Top_10
- https://docs.djangoproject.com/en/3.1/topics/security/

We recommend to take an additional look at the following:
- [ ] When setting ALLOWED_HOSTS to a more restrictive value than *, additional testing may be required.
- [ ] Some additional Django settings may still need to be reviewed/added to the projects:
    - [ ] https://docs.djangoproject.com/en/3.1/ref/settings/#std:setting-SESSION_COOKIE_SECURE
    - [ ] https://docs.djangoproject.com/en/3.1/ref/settings/#std:setting-CSRF_COOKIE_SECURE
    - [ ] https://docs.djangoproject.com/en/3.1/ref/settings/#std:setting-SECURE_SSL_REDIRECT
    - [ ] https://docs.djangoproject.com/en/3.1/ref/settings/#std:setting-SECURE_HSTS_SECONDS
    - [ ] https://docs.djangoproject.com/en/3.1/ref/settings/#std:setting-SECURE_HSTS_INCLUDE_SUBDOMAINS
    - [ ] https://docs.djangoproject.com/en/3.1/ref/settings/#std:setting-SECURE_HSTS_PRELOAD
- [ ] https://infosec.mozilla.org/guidelines/web_security.html
- [ ] There is a lot of functionality in the website which is unused at the moment. This so-called "dead-code" is desirable to be removed before deployment.

## Features which have not been tested or added fully yet, in order of importance:
- [ ] Saving user data on the [account page](https://matchfund.app/account) is not allowed by the backend.
- [ ] Some copy of the website needs to be changed still. If you search for “Downtown” “Stimulus” and “Boulder” in the code, you will still find copy and links related to the old Downtown Stimulus project. This will need to be changed. 
- [ ] Contribution history for the user is not displayed on the account page
- [ ] The "donation_received" field of the company CSV is not being loaded, donations for new projects are by default set to 0
- [ ] CLR matching amounts should be tested for correctness after test payments have been sent through Stripe
- [ ] "Registration" and "Thank You" emails have been tested successfully, as well as sending a test payment. We did not set up any "Openfund Updates per Round" emails, and we suggest those are done manually by the RxC team.
- [ ] Connections to Sendgrid and Stripe APIs could not be fully tested without paid/verified accounts. We have noted that Sendgrid emails didn't always arrive to Hotmail or Protonmail accounts but did work for Gmail, therefore it is desirable that even if the accounts are fully configured, Sendgrid is regularly monitored.
- [ ] The hex colour of the RxC logo is not consistent with the header/footer. This should be updated to get consistency with header and footer background colour.
- [ ] Some hovers on links need to be changed for accessibility. These are located in the terms and conditions link in the footer "Terms & Conditions and Privacy Policy", in the Sign Up form "Already have an account? Log in here.", in the Log In form "Need to create an account? Click here!" and in the Project Details page "Learn how our donation matching works".
- [ ] Submitting a phone number during registration is not supported.
- [ ] Paying as Guest (without having set up an account) is not supported.
- [ ] Google Analytics has not been tested, although support for it exists in the project
- [ ] Adding pagination or infinite scrolling to all pages which load projects/businesses would be required if lots of projects are added.
- [ ] Responsive design issues on mobile - header bar needs to be redesigned to minimize compression of elements (logo, sign up, login and fonts). Sign Up form modal needs to be re-formatted to remove horizontal scrolling.