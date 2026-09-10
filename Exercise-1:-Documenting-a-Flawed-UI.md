# Export non-PII user data from the previous month

To support web analytics, market research, and performance tracking, export non-PII (Non-Personally Identifiable Information) user data from the previous month. Non-PII data _cannot_ be used on its own to trace, contact, or identify a specific individual. 

**Procedure**

1. From the **PingOne Unified Admin Console**, select **Advanced Data Export**.

2. From **Source**, select **Users**. 

   > Note: When **Users** is selected, **Legacy Format** is unavailable.

3. Leave **Include Metadata** cleared.

4. To obfuscate personally identifiable information in the exported data, select **PII Obfuscation**.

5. Under **Date Range**, select the previous month's date range:

   1. In **Start Date**, select the _first_ day of the previous month.

   2. In **End Date**, select the _last_ day of the previous month.

6. _Optional_. To save these settings for future use, select **Save Query**.

    Saved queries are available from the **Saved Queries** tab.

7. To export and download the data, select **Execute**.

   The system downloads the non-PII user data to your local drive.


Exercise 4: Reviewing AI-Assisted Docs-as-Code Content

# Session Lockout overview

After five consecutive failed login attempts for the same account, the Session Lockout feature locks the account for 15 minutes. During the lockout period, the system rejects all login attempts for that account and displays a detailed error message. All lockout events are written to the security audit log.

Depending on the security policy, administrators can change the thresholds for login attempts and the duration of the lockout. For example, administrators can change the login attempts to three and the duration of the lockout to 10 minutes.




