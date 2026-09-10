# Export anonymous (non-PII) user data from last month

To support web analytics, market research, and performance tracking, export user data from last month that is anonymous or non-PII (Non-Personally Identifiable Information). 

Non-PII data _cannot_ be used on its own to trace, contact, or identify a specific individual. It is anonymous and is used strictly for analytics and research purposes. 

**Procedure**

1. From the **PingOne Unified Admin Console**, select **Advanced Data Export**.

2. From the **Source** drop-down field, select **Users**. 

3. Do _not_ select **Include Metadata**.

   Including metadata adds PII (Personally Identifiable Information) to the data, which compromises user identities and exposes user-sensitive data.

4. Select **PII Obfuscation**.

   This setting protects user data by intentionally scrambling, masking, or altering it so that it becomes unreadable, while still remaining         functional for data analysis.

5. From **Date Range**, limit the date range to last month to export last month's user data:

   1. In the **Start Date** field, select the _first_ day of the previous month. For example, 08/01/2026.

   2. In the **End Date** field, select the _last_ day of the previous month. For example, 08/31/2026.

6. _Optional_. To save your user data query for future use, select **Save Query**.

    When selected, the system saves your query under the **Saved Queries** tab on a different page.

7. To export and download the data, select **Execute**.

   The system downloads the non-PII user data to your local drive.

   
