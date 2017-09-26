* Implement components:
  * Requests throttling with white and black lists

* Implement Email providers:
  * Mailchimp
  * ActiveCampaign
  * ???

* Implement methods for:
  * Phone
  * Google authenticator
  * ???

* Implement smoke and integration tests, also logging, metrics and tracing

* Refactoring / Optimize
  * Main code
  * Tests

* Think about:
  * How to send a QR image (or text code) from the Google authenticator
  * Detach ability to send of email, sms, etc. into another service
  * Customize format for verificationId (random string, for example)
  * Try to unite a code base in both *verify* & *auth*, and move it to common npm module
