Surveyr comes with commands that need to be scheduled to optimize data and provide a better experience while using the platform.

## Form Optimization Command

```bash
php leaf optimize:collection
```

This command optimizes form submissions by removing static artifacts, such as media and files, that were logged or submitted with the form.

### Scheduling the Command

The command can be scheduled using a cron job. For example, to execute it every 10 minutes:

```cron
*/10 * * * * cd /path/to/surveyr && php leaf optimize:collection
```

Replace `/path/to/surveyr` with the actual path to your Surveyr installation.

> **Note:** The execution frequency should be determined by the volume of forms being collected at a time. Higher submission volumes may require more frequent execution.
>
> This command may be completely avoided if all static files are configured to be uploaded directly to the server instead of being saved as Base64-encoded data within submissions.
