There is an Apache-style access log at `/app/access.log`. Parse every request line and write a JSON summary to `/app/report.json`.

The output must be a single JSON object with exactly these three keys:

- `total_requests` — integer: count of all request lines in the log
- `unique_ips` — integer: count of distinct client IP addresses across all requests
- `top_path` — string: the URL path that appears most frequently across all requests

Success criteria:
1. `/app/report.json` exists and contains valid JSON.
2. `total_requests` equals the exact number of log lines.
3. `unique_ips` equals the exact number of distinct client IP addresses.
4. `top_path` equals the URL path with the highest request count.
