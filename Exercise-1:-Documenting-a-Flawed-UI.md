# Export anonymous (non-PII) user data from last month

To support web analytics, market research, and performance tracking, export user data from the previous month that is anonymous or non-PII (Non-Personally Identifiable Information). 

Non-PII data _cannot_ be used on its own to trace, contact, or identify a specific individual. It is anonymous and is used strictly for analytics and research purposes. 

**Procedure**

1. From the **PingOne Unified Admin Console**, select **Advanced Data Export**.

2. From **Source**, select **Users**. 

   > Note: When **Users** is selected, **Legacy Format** is unavailable.

3. Do _not_ select **Include Metadata**.

4. Select **PII Obfuscation**.

   This setting protects user data by intentionally scrambling, masking, or altering it so that it becomes unreadable, while still remaining         functional for data analysis.

5. From **Date Range**, limit the date range to export last month's data only:

   1. In **Start Date**, select the first day of the previous month.

   2. In **End Date**, select the last day of the previous month.

6. _Optional_. To save these settings for future use, select **Save Query**.

    Saved queries are available from the **Saved Queries** tab.

7. To export and download the data, select **Execute**.

   The system downloads the non-PII user data to your local drive.

   
