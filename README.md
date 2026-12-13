# Fueldesk support

Support for Fueldesk, a Forge app that turns short fuel deliveries into resolved cases in Jira Service Management.

## Install Fueldesk (Codegeist 2026)

**[Install Fueldesk](https://developer.atlassian.com/console/install/91bb0243-7b12-4ce4-b825-85f73de33739?signature=AYABeCS9W2K42SCQwmShFsy%2FOcsAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBo6fG09DTRBAslqWkbgqO1gAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDKQauWFKVdoQdm0pyAIBEIA7pj4FDCfB%2FhgHAvV0FOrYOHjGgx8Se%2BQdVjfbIiSdhcG44QgKvCeu5tR7LpcyfPsmqpGQbPX%2FQz%2B7HcgAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgE3NJziQFFIJiL8EscJfgRmAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMbAFKnpk4gN63PmvOAgEQgDsUUAUWX8LaOh8npj7WOMIkHa02iYBx5mBHjc4aZ4EqiafeBvj52Wto%2B35MHKh5OKDI%2FfKrr09%2BRTX6igAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAXNkRRYYoobBQQVo9XlJt7gAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAxsPx3LzYpz%2FdoOTTgCARCAO6mdFaIw2HIg4s7bdUp1l8eFsYy%2BZWEqVRBypJhWUYVxJDSBHP9Kl17lLg%2BCpWCWBfJ5Cbuons9RSaI9AgAAAAAMAAAQAAAAAAAAAAAAAAAAAD0HppbuAZW%2F1pEmFrtFYW3%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADLLMJLCMIsCPHzfViH37a8zGEHApGOvf%2BVmmuaNg27kmjsBDBDPtEXjwvnTsLL%2BGR%2Ba2lTZl61mqrS8uRJ11wSlexA%3D&product=jira&product=confluence)**

Requirements: an Atlassian Cloud site with **Rovo enabled**, **Jira Service Management** (the Free plan is enough) and **Confluence**, and an org admin account.

1. Open the install link above and install Fueldesk for **Jira**. Open the same link again and install it for **Confluence**.
2. Wait about five minutes. Fueldesk builds the *Fuel Delivery Exceptions* desk (key `FUEL`) with nine short-delivery tickets (six already decided, three open), a truck inspection task, JSM Assets for trucks and depots, and two Confluence pages. *Jira settings > Marketplace apps > Fueldesk settings* shows a setup checklist.
3. Connect the connector: *Atlassian Administration > Connectors > Add connector >* under *Other*, *Fuel ERP by Fueldesk > Next*, any name, any value as the API key > *Connect*. The demo ERP data ships inside the app, so the key is not checked.
4. Show the panel on every ticket: open any `FUEL` ticket, click *Short delivery* in the toolbar, then in the panel's `...` menu choose *Show for all work items*.

Then try ticket **FUEL-9**, the Rovo agent **Fuel Exception Desk**, *Jira > Apps > Fueldesk* (overview and dispatch risk check), Rovo Search for `ORD-2030` and the Confluence space *Fuel Operations*.

MCP from an external client: enable tools for the Jira installation (*Atlassian Administration > Connected apps > Fueldesk > View app details > Tools*). Because of a known Atlassian issue with apps installed in both Jira and Confluence, test MCP on a Jira-only install.

Demo video: https://youtu.be/jWDUri-pNjk. All names in the demo are fictional.

## Help

- Questions or problems: [open an issue](https://github.com/abhishekruby/fueldesk-support/issues).
- [Privacy policy](PRIVACY.md)
