# Let's Encrypt Workflow

1. List all hostname from Environments
2. Update to spreadsheet
3. Check discrepancy, if not exist, create first in CloudFlare (both hostname and _acme-challenge)
4. Generate certificate, update DNS using this helper [[https://github.com/ferdisn/CloudFlareAPIv4]]